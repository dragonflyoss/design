# Client Plugin

## Overview

`dfdaemon` accepts download and upload traffic through two parallel entrypoints: the HTTP/HTTPS `Proxy` (default `:4001`) for container runtimes and HTTP clients, and the gRPC servers (`dfdaemon.sock` and `:4000`) for `dfget`, `dfcache`, `dfstore`, and `dragonfly-sdk`. Piece uploads to remote peers run through the `Storage` TCP (`:4005`) and QUIC (`:4006`) servers. Today, inbound authentication (`BasicAuth`), request admission limits (`leaky_bucket::RateLimiter`, `tower::RateLimitLayer`, and `BBR`), and piece bandwidth limiters are scattered across `dragonfly-client`, `dragonfly-client-util`, and `dragonfly-client-storage`, while only `dragonfly-client-backend` supports runtime shared-library plugins.

This design introduces a unified, protocol-agnostic `dragonfly-client-plugin` crate managed by `PluginFactory`. Together with the existing `BackendFactory`, all client plugins live under `server.pluginDir` across four slots: `backend`, `auth`, `ratelimiter`, and `stats`. Each slot runs an in-tree default implementation when no shared library is installed and replaces it via `register_plugin` when a `.so` or `.dylib` is present in its subdirectory, requiring no new YAML configuration blocks and governing both HTTP Proxy and gRPC traffic from a single instance.

## Goals

1. Centralize inbound authentication, QPS and bandwidth rate limiting, and per-request traffic accounting into `dragonfly-client-plugin` so one plugin implementation governs both HTTP Proxy and gRPC requests.
2. Match the `BackendFactory` loading model: run in-tree default implementations out of the box, scan `{server.pluginDir}/{auth,ratelimiter,stats}/` on startup, and replace the builtin implementation through `register_plugin` without adding new configuration sections to `dfdaemon.yaml`.
3. Consolidate rate-limiting code by moving `dragonfly-client-util/src/ratelimiter` into `dragonfly-client-plugin/src/ratelimiter` and moving `BBRConfig` into `dragonfly-client-config`.
4. Keep cluster-wide emergency blocklists (`dynconfig.block_list`) and Prometheus daemon metrics (`dragonfly-client-metric`) intact in core so external plugins cannot disable control-plane circuit breakers or break standard dashboards.

## Architecture

![Overview](./overview.png)

`dfdaemon` initializes `BackendFactory` and `PluginFactory` once in `main.rs` and shares `Arc<PluginFactory>` across `Proxy`, `DfdaemonDownloadServer`, `DfdaemonUploadServer`, `Task` (`Piece`), `TCPServer`, and `QUICServer`. Both protocol entrypoints convert incoming requests into a `RequestContext` without `hyper` or `tonic` dependencies.

| Slot | Subdirectory | Trait | Builtin Default | Responsibility | HTTP Proxy / gRPC Mapping |
| --- | --- | --- | --- | --- | --- |
| `backend` | `backend/lib<scheme>.{so,dylib}` | `Backend` | `HTTP`, `ObjectStorage`, `Hdfs`, `HuggingFace`, `ModelScope`, `OpenCsg` | Origin storage `stat`, `get`, `put`, and `exists` | Shared by Proxy P2P tasks and gRPC tasks |
| `auth` | `auth/lib<name>.{so,dylib}` | `Auth` | `DefaultAuth` | Validate incoming credentials and access rules from applications calling `dfdaemon` | `Unauthorized` -> HTTP `401` / gRPC `UNAUTHENTICATED`; `PermissionDenied` -> HTTP `403` / gRPC `PERMISSION_DENIED` |
| `ratelimiter` | `ratelimiter/lib<name>.{so,dylib}` | `RateLimiter` | `DefaultRateLimiter` | Request QPS, adaptive `BBR` admission, and download/upload bandwidth limits | `RateLimitExceeded` -> HTTP `429` / gRPC `RESOURCE_EXHAUSTED` |
| `stats` | `stats/lib<name>.{so,dylib}` | `Stats` | `DefaultStats` | Emit per-request byte breakdown, latency, and error records on stream teardown | Triggered in `Drop` by `PluginBody` (HTTP) and `StreamGuard` (gRPC) |

### Modules

```text
client/
├── Cargo.toml                                            # Register dragonfly-client-plugin and examples/*
├── dragonfly-client-core/src/error/mod.rs                # Add DFError::RateLimitExceeded
├── dragonfly-client-config/src/dfdaemon.rs               # Relocate BBRConfig from dragonfly-client-util
├── dragonfly-client-backend/                             # Existing backend plugin crate (Backend, BackendFactory)
├── dragonfly-client-plugin/                              # Unified governance plugin crate
│   ├── Cargo.toml
│   ├── src/
│   │   ├── lib.rs                                        # PluginFactory, TrafficSource, RequestContext
│   │   ├── auth/
│   │   │   ├── mod.rs                                    # NAME = "auth", Auth trait, AuthenticateRequest/Response
│   │   │   └── default.rs                                # DefaultAuth (proxy BasicAuth)
│   │   ├── ratelimiter/
│   │   │   ├── mod.rs                                    # NAME = "ratelimiter", RateLimiter trait, request types
│   │   │   ├── bbr.rs                                    # Relocated BBR adaptive limiter
│   │   │   └── default.rs                                # DefaultRateLimiter (leaky_bucket::RateLimiter + BBR)
│   │   └── stats/
│   │       ├── mod.rs                                    # NAME = "stats", Stats trait, StatsRecord
│   │       └── default.rs                                # DefaultStats (no-op)
│   └── examples/
│       ├── auth/{Cargo.toml, src/lib.rs}                 # Example dylib auth plugin
│       ├── ratelimiter/{Cargo.toml, src/lib.rs}          # Example dylib ratelimiter plugin
│       └── stats/{Cargo.toml, src/lib.rs}                # Example dylib stats plugin
├── dragonfly-client-storage/src/server/{tcp.rs, quic.rs} # Acquire upload bandwidth via PluginFactory
└── dragonfly-client/src/
    ├── bin/dfdaemon/main.rs                              # Build and inject Arc<PluginFactory>
    ├── proxy/{mod.rs, body.rs}                           # Entry hooks and PluginBody Drop guard
    ├── grpc/{dfdaemon_download.rs, dfdaemon_upload.rs}   # Entry hooks and StreamGuard Drop guard
    └── resource/piece.rs                                 # Acquire download bandwidth via PluginFactory
```

### PluginFactory and Shared Context

`PluginFactory` follows the same construction and symbol convention as `BackendFactory`. It loads `DefaultAuth`, `DefaultRateLimiter`, and `DefaultStats` first, then checks `{plugin_dir}/auth`, `{plugin_dir}/ratelimiter`, and `{plugin_dir}/stats`. If a shared library is present, `libloading` resolves `register_plugin`, replaces the corresponding boxed trait object, and retains the `Library` handle in `libraries` for the lifetime of the factory so dynamic symbols are never unloaded while requests are in flight.

```rust
/// Identifies which dfdaemon server accepted the request.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum TrafficSource {
    HTTPProxy,
    GRPCDownload,
    GRPCUpload,
}

/// Protocol-agnostic request metadata shared across Auth, RateLimiter, and Stats.
#[derive(Debug, Clone)]
pub struct RequestContext {
    pub source: TrafficSource,
    pub method: String,
    pub url: String,
    pub remote_ip: Option<IpAddr>,
    pub application: Option<String>,
    pub tag: Option<String>,
    pub priority: i32,
    pub headers: HashMap<String, String>,
    pub tenant: Option<String>,
    pub started_at: Instant,
}

/// Factory holding active governance plugins and their backing dynamic libraries.
pub struct PluginFactory {
    auth: Box<dyn auth::Auth + Send + Sync>,
    ratelimiter: Box<dyn ratelimiter::RateLimiter + Send + Sync>,
    stats: Box<dyn stats::Stats + Send + Sync>,
    libraries: Vec<Library>,
}

impl PluginFactory {
    pub fn new(config: Arc<Config>, plugin_dir: Option<&Path>) -> Result<Self> { ... }
    pub fn auth(&self) -> &(dyn auth::Auth + Send + Sync) { &*self.auth }
    pub fn ratelimiter(&self) -> &(dyn ratelimiter::RateLimiter + Send + Sync) { &*self.ratelimiter }
    pub fn stats(&self) -> &(dyn stats::Stats + Send + Sync) { &*self.stats }
}
```

External plugins compile as `crate-type = ["dylib"]` against `dragonfly-client-plugin` and `dragonfly-client-core` (without pulling in `hyper`, `tonic`, or `rocksdb`) and export the single symbol:

```rust
#[no_mangle]
pub fn register_plugin() -> Box<dyn Auth + Send + Sync> {
    Box::new(CustomAuth::new())
}
```

## Design

### Auth

`Auth` validates incoming requests sent by external applications (`containerd`, `curl`, `dfget`, or SDK clients) to `dfdaemon`. Cluster blocklists pushed by Manager (`dynconfig.block_list`) remain in core and run ahead of `Auth` so control-plane emergency denylists stay active even when an external auth plugin is loaded.

```rust
pub const NAME: &str = "auth";

pub struct AuthenticateRequest {
    pub context: RequestContext,
}

pub struct AuthenticateResponse {
    pub tenant: Option<String>,
    pub headers: Option<HashMap<String, String>>,
}

#[async_trait]
pub trait Auth: Send + Sync {
    fn name(&self) -> &str;
    async fn authenticate(&self, request: AuthenticateRequest) -> Result<AuthenticateResponse>;
}
```

By default, `DefaultAuth` enforces `proxy.server.basicAuth` (`Credentials::verify` against the `Authorization` header) when `source == TrafficSource::HTTPProxy` and `basic_auth` is configured, returning `Error::Unauthorized` (`401`) on invalid credentials. When `basic_auth` is unset or `source` is gRPC, `DefaultAuth` returns `Ok(AuthenticateResponse { tenant: None, headers: None })`. An external `libauth.so` can verify bearer tokens or signatures, enforce custom allowlists/denylists (`Error::PermissionDenied` -> `403` / `PERMISSION_DENIED`), strip internal auth headers, and populate `tenant` for downstream rate limiting and accounting.

![Auth Default Sequence](./auth-sequence.png)

### RateLimiter

`RateLimiter` unifies request-level QPS and adaptive load shedding with byte-level download and upload bandwidth throttling. `dragonfly-client-util/src/ratelimiter` (`bbr.rs` and the `leaky_bucket::RateLimiter` constructor) moves into `dragonfly-client-plugin/src/ratelimiter`, so all rate-limiting code lives in one crate.

```rust
pub const NAME: &str = "ratelimiter";

pub struct AcquireRequest {
    pub context: RequestContext,
}

pub struct AcquireDownloadBandwidthRequest {
    pub context: Option<RequestContext>,
    pub traffic_type: TrafficType,
    pub is_prefetch: bool,
    pub bytes: u64,
}

pub struct AcquireUploadBandwidthRequest {
    pub bytes: u64,
}

#[async_trait]
pub trait RateLimiter: Send + Sync {
    fn name(&self) -> &str;
    async fn acquire_request(&self, request: AcquireRequest) -> Result<()>;
    async fn acquire_download_bandwidth(
        &self,
        request: AcquireDownloadBandwidthRequest,
    ) -> Result<()>;
    async fn acquire_upload_bandwidth(
        &self,
        request: AcquireUploadBandwidthRequest,
    ) -> Result<()>;
}
```

By default, `DefaultRateLimiter` preserves `dfdaemon`'s existing rate limits:

1. `acquire_request`: for `HTTPProxy`, calls `try_acquire(1)` on the proxy `leaky_bucket::RateLimiter` (`proxy.server.requestRateLimit`, default `4000` req/s) and returns `Error::RateLimitExceeded` (`429`) when exhausted. For `GRPCDownload` and `GRPCUpload`, checks `BBR::acquire()` (`server.adaptiveRateLimit`) together with the gRPC request rate limit (`download.server.requestRateLimit` / `upload.server.requestRateLimit`, default `400` req/s), returning `Error::RateLimitExceeded` (`RESOURCE_EXHAUSTED`) on overload.
2. `acquire_download_bandwidth`: acquires `proxy.prefetchBandwidthLimit` (default `10 GiB/s`) when `is_prefetch` is true, `download.backToSourceBandwidthLimit` (default `50 GiB/s`) when `traffic_type == TrafficType::BackToSource`, and `download.bandwidthLimit` (default `50 GiB/s`) across all piece downloads.
3. `acquire_upload_bandwidth`: acquires `upload.bandwidthLimit` (default `50 GiB/s`) in `TCPServer` and `QUICServer` before sending piece bytes to remote peers.

![RateLimiter Default Sequence](./ratelimiter-sequence.png)

### Stats

Prometheus counters in `dragonfly-client-metric` aggregate node-level totals and cannot carry high-cardinality labels such as `tenant`, `url`, `task_id`, or `remote_ip`. `Stats` emits one structured `StatsRecord` at the end of every HTTP Proxy response stream or gRPC task stream for per-tenant traffic accounting, billing, and access auditing.

```rust
pub const NAME: &str = "stats";

pub struct StatsRecord {
    pub context: RequestContext,
    pub task_id: Option<String>,
    pub status_code: Option<u16>,
    pub local_cache_bytes: u64,
    pub remote_peer_bytes: u64,
    pub back_to_source_bytes: u64,
    pub direct_proxy_bytes: u64,
    pub duration: Duration,
    pub error: Option<String>,
}

pub trait Stats: Send + Sync {
    fn name(&self) -> &str;
    fn record(&self, record: StatsRecord);
}
```

Because `Proxy` returns `Response<BoxBody<Bytes, Error>>` as soon as the first piece or upstream response header arrives, `Proxy` wraps the response body in `PluginBody` (`impl hyper::body::Body + Drop`) and gRPC wraps `ReceiverStream` in `StreamGuard` (`impl Drop`). As frames flow to the caller, the wrapper accumulates the actual bytes delivered by source (`local_cache_bytes`, `remote_peer_bytes`, `back_to_source_bytes`, `direct_proxy_bytes`). When the stream finishes or the caller disconnects mid-transfer, `Drop::drop` invokes `plugin_factory.stats().record(StatsRecord)` unconditionally. By default, `DefaultStats::record` is a no-op while core Prometheus metrics continue recording as before.

![Stats Default Sequence](./stats-sequence.png)

### Backend

`Backend` (implemented in `dragonfly-client-backend`) abstracts origin storage protocols behind `BackendFactory`. By default, `BackendFactory` registers 12 builtin schemes (`http`, `https`, `s3`, `gs`, `abs`, `oss`, `obs`, `cos`, `hdfs`, `hf`, `modelscope`, and `opencsg`) and overrides or extends them when `{server.pluginDir}/backend/lib<scheme>.{so,dylib}` is present.

During task initialization (`Task::download_started`), `BackendFactory::build(url)` dispatches by URL scheme to `Backend::stat` to retrieve `content_length` and response headers. When a piece is fetched from origin (`Piece::download_from_source`), `Backend::get` issues a ranged read (`GetRequest { range }`) and streams `GetResponse<Body>` into local storage.

![Backend Default Sequence](./backend-sequence.png)

## Configuration

No new YAML section is added to `dfdaemon.yaml`. External plugins are discovered from `server.pluginDir`, and the builtin defaults read the existing fields:

```yaml
server:
  # Root directory scanned for backend/, auth/, ratelimiter/, and stats/ shared libraries.
  pluginDir: /usr/local/lib/dragonfly/plugins/dfdaemon
  adaptiveRateLimit:
    cpuThreshold: 80
    memoryThreshold: 80

download:
  bandwidthLimit: 50GiB
  backToSourceBandwidthLimit: 50GiB
  server:
    requestRateLimit: 400

upload:
  bandwidthLimit: 50GiB
  server:
    requestRateLimit: 400

proxy:
  prefetchBandwidthLimit: 10GiB
  server:
    requestRateLimit: 4000
    basicAuth:
      username: admin
      password: secret
```

To replace a builtin plugin at deployment time, build the plugin crate as a dynamic library with the exact Rust toolchain pinned in `rust-toolchain.toml` and place the artifact under `{server.pluginDir}/<slot>/`:

```shell
cargo build --release
cp target/release/libcustom_auth.so /usr/local/lib/dragonfly/plugins/dfdaemon/auth/
cp target/release/libcustom_ratelimiter.so /usr/local/lib/dragonfly/plugins/dfdaemon/ratelimiter/
cp target/release/libcustom_stats.so /usr/local/lib/dragonfly/plugins/dfdaemon/stats/
```

On startup, `dfdaemon` logs which implementation is active for each slot:

```text
INFO  load [default] builtin auth
INFO  load [custom_auth] plugin auth
INFO  load [default] builtin ratelimiter
INFO  load [custom_ratelimiter] plugin ratelimiter
INFO  load [default] builtin stats
INFO  load [custom_stats] plugin stats
```
