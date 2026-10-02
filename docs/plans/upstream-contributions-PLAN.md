# Printventory — upstream contributions plan

**Phase (SoT):** [printventory·PH2b] test+file issues/PRs → TechJeeper

Goal: run TechJeeper/Printventory on n1 (see `deploy/README.md`), fix what breaks in server mode, and send every fix upstream rather than carrying patches.

## Phases

- **PH1 — deploy on n1** (done 2026-10-01): stack at `/mnt/user/appdata/printventory`, edge vhost, SMB mount of the M4's ExternalSSD as STL Home, remote render worker on z370.
- **PH2 — fix + file upstream**: one worktree and one commit per fault under `wt/`, tests on z370 (`~/pv-test/Printventory`, never on the Mac), one GitHub issue per fault with the measured numbers, one PR per branch that says `Fixes #N`. The `/api/file` path-traversal fix goes to the maintainer privately (Gmail draft + `git format-patch`), never as a public branch.
- **PH3 — follow upstream**: once PRs merge, bump the image tag in `deploy/docker-compose.yml`, drop local patches, delete the worktrees.

## Layout

- `upstream/` — clone of the fork (`origin` = jlmeredith/Printventory, `upstream` = TechJeeper).
- `wt/<branch>` — one worktree per branch, all rebased on `upstream/main`.
- `deploy/` — compose, README, `pv-graceful.sh`.
- `tools/render-worker/` — the worker as it runs on z370 (same code as `feat/remote-render-worker`).

WBS: `docs/wbs/upstream-contributions-WBS.md`.
