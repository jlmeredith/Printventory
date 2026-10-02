# Printventory on n1 (deployed 2026-10-01)

- URL: https://printventory.home.jlmeredith.me (LAN fallback http://192.168.4.100:5050). MCP: `/mcp`.
- Upstream: github.com/TechJeeper/Printventory, image `printventory/printventory:2.2.14` (pinned; bump the tag + `docker compose pull && up -d`).
- Stack: `/mnt/user/appdata/printventory/` (this `docker-compose.yml`), data in `./data`. Compose Manager autostart: `/boot/config/plugins/compose.manager/projects/printventory`.
- Models: `/mnt/user/libraries/3d-models` → `/mnt/models` (STL_HOME, rescanned every 60 min).
- Edge: caddy-edge vhost `@printventory` → `printventory:5000` over `n1-edge`; `printventory` added to EDGE_HOSTNAMES; Pi-hole v6 `dns.hosts` record set directly (backups `*.bak-printventory-*`).
- Gotchas: app has **no auth** — keep it LAN-only. Unraid has no python3 (edit configs on the Mac, scp back). Pi-hole v6 `pihole-FTL --config dns.hosts` prints a non-JSON list; re-quote every entry before setting it.

## Multiple library locations (2026-10-01)
- Each location becomes a folder under `/mnt/remotes/<NAME>` (Unraid Unassigned Devices → Add Remote SMB Share, auto-mount on), and the container sees it through the `/mnt/remotes:rslave` mount. Add each folder in Printventory **Settings → STL Home**, one row per folder.
- M4 Mac: share the **whole ExternalSSD volume** over SMB in System Settings → General → Sharing → File Sharing, and mount it on n1 as `//Mac-Mini-M4.local/ExternalSSD` (the Mac's IP is DHCP). Mounted at `/mnt/remotes/MAC-MINI-M4_ExternalSSD` (Unassigned Devices, auto-mount, SMB user `jamiemeredith`). STL Home is that whole mount. No copies: the files live only on the Mac, and the share drops when the Mac sleeps. (2026-10-01: an unrequested rsync mirror of `3D Printing` was removed.)
- We do not mount all of `/mnt/user`: the app has no auth and can trash or move files.
- Planned stops exit 0 since 2.2.14 (upstream fixed #99: the entrypoint runs electron directly instead of via npx). The `pv-graceful.sh` wrapper used on 2.2.13 was removed 2026-10-02; `docker stop` on 2.2.14 verified ExitCode 0 on n1.


## Known security exposure (accepted by Jamie 2026-10-01)
Three Mac-side changes were needed to make the SMB mount work:
1. ExternalSSD is shared in File Sharing.
2. Windows File Sharing is on for `jamiemeredith`, so an NT hash is stored for the admin account.
3. `/usr/sbin/smbd` has **Full Disk Access**, which macOS requires to serve an external volume.

Printventory has **no auth** and mounts the share read-write, so anyone on the LAN who can reach https://printventory.home.jlmeredith.me can trash or move files on the Mac's SSD through it.
Lower-risk alternatives that were considered: run Printventory on the M4 itself, or move the library onto n1. To roll back: remove `smbd` from Full Disk Access, turn off Windows File Sharing for the account, stop sharing ExternalSSD, and remove the Unassigned Devices remote share.

## Thumbnail rendering offloaded to z370 (2026-10-01)
- `tools/render-worker/pv_render_worker.py` runs on z370 as the systemd service `pv-render-worker` (`/etc/systemd/system/pv-render-worker.service`, code in `~/pv-render-worker/`). It finds models via MCP `get_models_missing_thumbnails`, fetches each file via `/api/file/<path>`, and renders with `stl-thumb` under xvfb (3MFs are flattened to STL first). It then calls `set_thumbnail`. Logs: `journalctl -u pv-render-worker`. Failed ids are kept in `~/.cache/pv-render-worker/failed.json`.
- `PV_WORKERS=2`, because every file still streams through n1 from the Mac share.
- Printventory `mem_limit` was raised to 6g. Each saved thumbnail used to make every open browser tab reload the whole grid (upstream #97, fixed in 2.2.14), and that pushed it to its 4g cap.
- **Immich is PAUSED** (`docker stop immich_server immich_machine_learning immich_postgres immich_redis`) to give n1 headroom. Restart it with `docker start immich_postgres immich_redis immich_server immich_machine_learning` once rendering finishes.
