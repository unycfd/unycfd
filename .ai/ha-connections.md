# High-Availability (HA) Connections

## Why Cloudflare Dashboard Shows "Degraded"
Cloudflare Tunnel Dashboard classifies a tunnel's health by its active edge connection count:
- **Healthy:** 4 active connections (`conn_index` `0`, `1`, `2`, `3`), typically spread across 2 Cloudflare edge colos.
- **Degraded:** 1–3 active connections. Traffic still flows, but edge node rotations/restarts (which happen roughly twice a day per connection) cause brief reconnect gaps (~1s) instead of seamless failover.
- **Down / Inactive:** 0 active connections.

## Root Cause in `libcfd 0.3.0`
In `libcfd 0.3.0`:
- `EdgeConnector::run` ran a single sequential edge loop.
- `register_on_stream` in `src/edge/control.rs` hardcoded `conn_index` to `0`.
- Spawning multiple `unycfd` processes or multiple `EdgeConnector` instances against `libcfd 0.3.0` would fail with `DUPLICATE_CONNECTION_CAUSE` on `conn_index = 0`.

## Implementation Design
1. **`libcfd` (`crates/libcfd`):**
   - `EdgeOptions` exposes `ha_connections: u8` (default `1` in `libcfd` to preserve existing library behavior, or configurable per caller).
   - `EdgeRunParameters` / `RegistrationOptions` pass `conn_index: u8` (`0..ha_connections`) into `control::register_on_stream`, replacing the hardcoded `0`.
   - `EdgeConnector::run` spawns `ha_connections` concurrent connection worker tasks (clamped to `>= 1`), each rotating through discovered `edges` starting at offset `conn_index` so connections spread across different edge IPs/colos.
   - `on_connected` fires once when the first connection registers (so `sd_notify("READY=1")` is immediate), and `shutdown` notifies all workers concurrently so unregister/drain happens in parallel within `grace_period`.
2. **`unycfd`:**
   - Defaults `ha_connections` to `4` (matching `cloudflared`).
   - Configurable via CLI `--ha-connections <N>` or YAML `ha-connections: <N>`.

## Publishing / `crates.io` Dependency Note
`crates/unycfd/Cargo.toml` on `crates.io` depends on `libcfd` from `crates.io`. Until upstream `apersomany/libcfd` merges the `ha_connections` PR and publishes a new `libcfd` version on `crates.io`:
- `unycfd` uses `[patch.crates-io]` in workspace `Cargo.toml` (pointing to `michacassola/libcfd`) for local builds and GitHub Release binary builds (`unycfd-x86_64-unknown-linux-musl`, etc.).
- `cargo publish -p unycfd` ignores `[patch.crates-io]` and will only succeed once the upstream `libcfd` version with `ha_connections` is live on `crates.io`.
