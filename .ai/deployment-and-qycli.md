# Deployment, systemd & qycli Integration

## systemd Unit (`systemd/unycfd@.service` & `qycli`)
- **`Type=notify`:** `unycfd` sends `READY=1` via `NOTIFY_SOCKET` as soon as the first tunnel connection registers with the Cloudflare edge, and `STOPPING=1` on `SIGINT`/`SIGTERM`.
- **Memory tuning:** `Environment=MALLOC_ARENA_MAX=1` prevents glibc arena bloat in multi-threaded Tokio builds; musl release binaries are even smaller (`~1–3 MB` RSS).
- **Sandboxing caveats:** `ProtectSystem=full`, `ProtectHome=read-only`, `PrivateTmp=true`.
  - `/run/...` (e.g. OpenResty `/run/openresty/nginx.sock`) and `/etc/cloudflared/...` are accessible.
  - Any origin Unix socket placed under `/tmp` is hidden by `PrivateTmp=true`.

## `qycli` Integration (`/home/mc/Git/HOSTYON/qycli`)
- `fn/cloudflare` (`upd_unycfd_config`) generates `/etc/cloudflared/config-%i.yml` and `/etc/systemd/system/unycfd@.service` per Cloudflare account slug (`unycfd@<acc_slug>`).
- `fn/upd` (`upd_unycfd`) downloads the latest release binary from `https://github.com/unycfd/unycfd/releases/latest/download/unycfd-<arch>` (`x86_64` or `aarch64` musl) to `/var/qyc/bin/unycfd`, symlinks `/usr/local/bin/unycfd` and `/bin/unycfd`, and restarts running `unycfd@*` services.
- Update command on servers/containers: `qyc upd unycfd`.

## GitHub Actions & `crates.io` Release Workflow (`.github/workflows/release.yml`)
- Triggered on `v*` tags.
- `upload-assets` builds and attaches binaries + archives for 5 targets (including `x86_64-unknown-linux-musl` and `aarch64-unknown-linux-musl`).
- `publish-crates` publishes `crates/unycfd` to `crates.io` using org secret `CARGO_REGISTRY_TOKEN` (`publish-new` + `publish-update` scoped to `unycfd*`), skipping if the version is already on `crates.io`.
