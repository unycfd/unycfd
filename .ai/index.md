# unycfd AI Context & Index Log

This directory stores persistent architectural context, operational notes, and a chronological decision log so future sessions and contributors do not rely on chat history alone.

## Documents
- [architecture.md](./architecture.md) — Workspace structure, `libcfd` boundary, local HTTP/1.1 & WebSocket proxy (`proxy.rs`), and `systemd` `Type=notify` lifecycle.
- [ha-connections.md](./ha-connections.md) — Cloudflare Tunnel HA connection model (`conn_index` `0..3`), why <4 connections shows `Degraded`, and `libcfd` / `unycfd` implementation details.
- [deployment-and-qycli.md](./deployment-and-qycli.md) — Systemd sandboxing, `qycli` updater integration (`qyc upd unycfd`), and GitHub Actions / `crates.io` release workflow.

---

## Index Log

| Date | Area | Summary |
| :--- | :--- | :--- |
| 2026-11 / 2026-12 | Initial & `v1.0.0`–`v1.0.1` | Published `unycfd` to `crates.io`; fixed `readme = "../../README.md"` in `crates/unycfd/Cargo.toml`; added `publish-crates` job to `.github/workflows/release.yml` using `CARGO_REGISTRY_TOKEN`. |
| 2026-12 | `systemd` WSL2 smoke test | Verified `Type=notify` readiness (`sd_notify`), `Memory: 944K` (`1.7M` peak) on musl, end-to-end HTTP, and clean `SIGTERM` shutdown (`0.18s`, exit `0`). |
| 2026-12 | Upstream `libcfd 0.3.0` (`v1.0.3`) | Upstream `apersomany/libcfd` merged our fixes (`on_connected`, `edge_ip_version`, DNS cyclic pointer protection, HTTP/2 drain, QUIC window tuning, `webpki-roots`, lossless headers, panic-free shutdown). Removed vendored `crates/libcfd` and `crates/libcfd-rpc` and switched `unycfd` to `libcfd = "0.3.0"`. |
| 2026-12-25 | HA Connections (`ha_connections`) | Diagnosed Cloudflare Dashboard `Degraded` status on `qyc-hostyon` LXC tunnel: `libcfd 0.3.0` hardcoded `conn_index = 0` with 1 connection. Added `ha_connections` / `conn_index` support in `libcfd` and wired `unycfd` to default to 4 HA connections (`--ha-connections` / `ha-connections` YAML). |
