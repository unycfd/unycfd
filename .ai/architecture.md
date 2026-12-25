# unycfd Architecture

`unycfd` is a lightweight Cloudflare Tunnel (`cloudflared`) daemon in Rust targeting `< 3 MB` RSS on musl, designed as a drop-in replacement for `cloudflared` in resource-constrained Linux containers and `qycli`.

## Repository & Crate Layout
- `Cargo.toml` — Workspace root (`crates/unycfd`).
- `crates/unycfd/src/main.rs` — CLI/YAML config loading, `Tunnel` creation (named tunnel credentials/token or quick tunnel), `EdgeConnector` setup, `sd_notify` readiness/stopping hooks, and `SIGINT`/`SIGTERM` graceful shutdown.
- `crates/unycfd/src/cli.rs` — `lexopt`-based CLI parser accepting `cloudflared`-compatible subcommands (`tunnel`, `run`) and flags (`--config`, `--token`, `--url`, `--protocol`, `--edge-ip-version`, `--region`, `--ha-connections`, `--loglevel`, plus ignored compatibility flags like `--no-autoupdate`, `--post-quantum`, `--metrics`, etc.).
- `crates/unycfd/src/config.rs` — YAML config (`tunnel`, `credentials-file`, `token`, `edge-ip-version`, `protocol`, `region`, `ha-connections`, `ingress`) and conversion to Cloudflare's `updateLocalConfiguration` JSON payload (`ingress_to_cloudflared_json`).
- `crates/unycfd/src/proxy.rs` — `IngressOrigin` implementing `libcfd::HttpOrigin` and `libcfd::StreamOrigin` (WebSocket).
- `crates/unycfd/src/notify.rs` — Zero-dependency `sd_notify` (`NOTIFY_SOCKET` Unix datagram) for `READY=1`, `STATUS=...`, `STOPPING=1`.
- `systemd/unycfd@.service` — Template systemd unit (`Type=notify`).

## Upstream `libcfd` Boundary
`unycfd` delegates all Cloudflare edge discovery (DNS SRV), QUIC (`quinn`) / HTTP/2 (`h2`) transport, RPC registration (`libcfd-rpc`), and connection lifecycle to `libcfd`.
- Local fork for upstream PRs lives at `/home/mc/Git/michacassola/libcfd`.
- `unycfd` owns only CLI/config parsing, `systemd` notification, and the local ingress proxy (`proxy.rs`).

## Local Ingress Proxy (`crates/unycfd/src/proxy.rs`)
- **Targets supported:** `http://`, `tcp://`, `unix:/path/to.sock`, and `http_status:<code >` (e.g. `http_status:404`). Local `https://` upstreams are not implemented.
- **HTTP/1.1 forwarding:** Sends `Connection: close` per request to the local origin (no upstream connection pooling; negligible overhead on `127.0.0.1` and Unix sockets).
- **Streaming SSR & SSE:** Hop-by-hop headers (`transfer-encoding`, `connection`, `keep-alive`, etc.) are stripped; chunked origin responses are decoded on the fly via `ChunkedDecoder` and streamed to Cloudflare without buffering.
- **Headers:** `X-Forwarded-Proto: https` is injected if absent; `response_headers.append(...)` preserves multiple `Set-Cookie` headers.
- **WebSockets:** Full-duplex upgrades via `upgrade_ws_duplex` with `PrefixedStream` (preserving early frames arriving in the same TCP/Unix packet as the `101 Switching Protocols` response).
- **Leptos compatibility:** WebSocket server functions, `render_to_stream` / `<Suspense/>` / `<Await/>`, `POST` server functions, `Set-Cookie`, and `.wasm`/static asset streaming all work out of the box.
