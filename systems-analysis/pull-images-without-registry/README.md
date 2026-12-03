# Pull Images Without Registry

## Overview

When an OCI registry is unreachable or returns 5xx, a node without a local copy cannot pull an image even if seed peers and other nodes in the Dragonfly cluster already hold every manifest and blob. Tag resolution (`HEAD /v2/<repo>/manifests/<tag>`) hits the registry directly, cold peers stat the origin before registering with the scheduler, objects up to 16 MiB (manifests, configs, small layers) bypass scheduling under `schedulingPolicy: auto`, and scheduler restarts or peer expirations drop peer records even when seed peers still keep the data on disk.

This design handles those paths inside the Dragonfly cluster: the scheduler caches tag-to-digest mappings, clients look up immutable digest metadata from existing peers when origin fails, seed peers stay reachable after restarts or peer eviction, and HTTP connects time out at 5s.

## Architecture

![Overview](./overview.png)

`containerd` routes both `pull` and `resolve` to the local `dfdaemon`. Once an image is cached in the cluster, tag lookups hit the scheduler cache and digest requests fall back to seed peers or finished peers when origin is down.

![Sequence Diagram](./sequence-diagram.png)

## Design

### Scheduler

#### Manifest tag cache

Scheduler serves `StatManifestTag` and `AnnounceManifestTag` over a two-level `go-redis/cache`: Redis plus an in-process TinyLFU cache (or TinyLFU alone when Redis is disabled). Scheduler never talks to the registry.

- Key: `scheduler:scheduler-clusters:<schedulerClusterID>:manifest-tags:<reference>`
- Value: `digest`, `media_type`, `content_length`
- Defaults: Redis TTL `720h`, local TinyLFU `100000` entries (~47 MiB full) with TTL `168h`, configurable under `cache` in `scheduler.yaml`.

#### Read-only peer lookup

`ListPeers` takes an optional `task_id`, `page_size`, and `page_token`. It only reads scheduler state, without registering a peer or triggering a seed peer download. With `task_id`, it returns finished peers deduplicated to one per host, seed peers first, paginated with a `page_size + 1` max-heap.

#### Seed peer recovery

Two rules keep seed peer disks usable after a scheduler restart or peer expiration (`peerTTL`, default `24h`):

1. When `ListPeers(task_id)` finds no finished peer, Scheduler returns the seed peer chosen by the consistent hash ring (`SeedPeer().Select(task_id)`), or `NotFound` if none is available. The client probes that host with `StatLocalTask`.
2. When `peerManager.Delete` removes a task's last peer, it emits `TaskEventLeave` so the task enters `TaskStateLeave`. The next `RegisterPeer` triggers the seed peer again, and it serves from local disk without hitting origin.

### Client

#### Content-addressed task IDs

With `proxy.registryMirror.enableTaskIDBasedBlobDigest: true` (default), both `/v2/<repo>/blobs/sha256:<digest>` and `/v2/<repo>/manifests/sha256:<digest>` use `<digest>` as `task_id`, so `HEAD`, `GET`, cross-repo pulls, and preheat share the same task.

#### Tag resolution

With `proxy.manifestTagCache.enable: true` (default `false`), `dfdaemon` handles `HEAD /v2/<repo>/manifests/<tag>` cache-first: it queries `Scheduler.StatManifestTag` and returns `200` with `Docker-Content-Digest`, `Content-Type`, and `Content-Length` on hit. On `NotFound` or RPC error, it proxies to the registry and calls `AnnounceManifestTag` asynchronously on 2xx.

#### Digest HEAD and GET fallback

All matched `HEAD` requests go to a dedicated handler so they never start a download. Fallback applies only to immutable blob and manifest digest URLs; other URLs proxy straight to origin.

Both the proxy connector (`DEFAULT_PROXY_TIMEOUT`) and HTTP backend (`DEFAULT_CONNECT_TIMEOUT`) use a `5s` connect timeout, avoiding ~127s kernel SYN retries that exceed containerd's 30s timeout. On 2xx or 4xx, the origin response passes through unchanged. On connect failure or 5xx:

- Digest `HEAD` checks local storage, then calls `stat_from_parents` (`ListPeers(task_id, page_size=3)` and `StatLocalTask` on each parent in order) to build a `200` response from `content_length` and `response_header`.
- `GET` serves a finished local task directly; on a local miss, `download_started` calls `stat_from_parents` to get `content_length`, `piece_length`, and `response_header`, then registers and downloads pieces over P2P.

#### Small objects

Under `schedulingPolicy: auto`, tasks with `content_length <= 16 MiB` bypass the scheduler and download from origin directly, so seed peers never cache manifests, image configs, or small layers. Rules for cached registries need `schedulingPolicy: always`.

## Configuration

`containerd` (`/etc/containerd/certs.d/<registry>/hosts.toml`):

```toml
server = "https://harbor.example.com"

[host."http://127.0.0.1:4001"]
  capabilities = ["pull", "resolve"]
  override_path = false
```

`dfdaemon` (worker nodes and seed peers):

```yaml
proxy:
  manifestTagCache:
    enable: true
  registryMirror:
    addr: https://harbor.example.com
    enableTaskIDBasedBlobDigest: true
  rules:
    - regex: 'harbor\.example\.com/v2/.*/(manifests|blobs)/.*'
      schedulingPolicy: always

storage:
  keep: true
```

`scheduler`:

```yaml
cache:
  redis:
    ttl: 720h
  local:
    size: 100000
    ttl: 168h
```

Before going offline, warm the cache either by running image preheat (which uses `SchedulingPolicy_ALWAYS`) followed by one `HEAD /v2/<repo>/manifests/<tag>` through an edge `dfdaemon` (preheat does not call `AnnounceManifestTag`), or by pulling the image once on any edge node. Workloads pinned by `image@sha256:...` only need preheat.

## Limitations

- Cold nodes still probe origin on digest `HEAD` and `GET` before falling back. In isolated edge clusters, reject origin traffic with firewall `REJECT` (immediate TCP RST) rather than `DROP` (5s wait per uncached object).
- `containerd` only requests a token after a `401`. Returning `200` from `manifestTagCache` or parent fallback skips origin auth, so private images need cluster-level tenant isolation.
- Overwritten tags on origin are not picked up until the cache TTL expires. Use immutable tags or digests, or delete `scheduler:scheduler-clusters:<id>:manifest-tags:<ref>` from Redis to force a refresh.
- Seed peers evict old tasks when disk GC triggers. Keep `storage.keep: true` and size seed peer disks above twice the working image set.
