# Printventory — upstream contributions WBS

**Phase (SoT):** [printventory·PH3] follow upstream merges → n1 image bump
Source Plan: `docs/plans/upstream-contributions-PLAN.md`
Updated: 2026-10-02

| WBS ID | Work package | Done means | Owner | Depends on | Status |
|---|---|---|---|---|---|
| **PV-1** | **PH1 deploy on n1** | | | | |
| PV-1.1 | Stack on n1 behind caddy-edge, SMB STL Home | https://printventory.home.jlmeredith.me serves the library | Claude | | Done 2026-10-01 |
| PV-1.2 | Remote render worker on z370 | `pv-render-worker` systemd unit drains the missing-thumbnail queue | Claude | PV-1.1 | Done 2026-10-01 — 1,400 thumbnails in ≈22 min, 29–118 models/min with 2 workers |
| **PV-2** | **PH2 fix + file upstream** | | | | |
| PV-2.1 | Rebase all six branches on current upstream/main (ecd2c3f) | `git merge-base` = upstream/main for every branch | Claude | | Done 2026-10-01 |
| PV-2.2 | Test on z370: every `node *.test.js` + `xvfb-run npx playwright test`, main vs each branch | Summary per branch with host + result dir | Claude | PV-2.1 | Done 2026-10-02 — z370 `~/pv-test/results-20261001-204151`: every branch identical to main (unit 16/17, Playwright 65 passed / 21 failed / 44 did not run, same 21 env failures); library-paths 9/9 |
| PV-2.3 | File one issue per fault with the measured numbers | Issues open on TechJeeper/Printventory | Claude | | Done 2026-10-01 — #96 scan-progress, #97 thumbnail reload storm, #98 grid scroll, #99 SIGTERM exit 1, #100 remote render worker |
| PV-2.4 | Push public branches to jlmeredith/Printventory | 5 branches on origin (security branch excluded) | Claude | PV-2.1 | Done 2026-10-01 |
| PV-2.5 | Open one PR per branch, `Fixes #N`, scroll PR notes its dependency on the storm PR | 5 PRs open upstream | Claude | PV-2.2, PV-2.3, PV-2.4 | Done 2026-10-02 — #101 scan-progress, #102 thumbnail storm, #103 grid scroll (depends on #102), #104 SIGTERM, #106 render worker |
| PV-2.6 | Private security report for `/api/file` + `/api/download` (Gmail draft + format-patch) | Draft in Jamie's Gmail, Jamie sends it | Jamie | | Blocked on Jamie — draft ready: subject "Printventory security report: /api/file and /api/download serve any file on the server" |
| PV-2.7 | Restart Immich once the worker queue drains | Immich containers up | Claude | PV-1.2 | Done 2026-10-01 — n1 rebooted (unclean shutdown ~20:39 MDT); Immich autostarted |
| **PV-3** | **PH3 follow upstream** | | | | |
| PV-3.3 | Diagnose missing folder hierarchy after image bump | Cause verified against n1 logs, database and source; recovery boundaries recorded | Codex | PV-3.1 | Done 2026-10-02 — [primary evidence](../folder-loss-2026-10-02.md): SMB auto-mount disabled after Oct 1 reboot; offline scan deleted 5,409 catalog rows before Oct 2 image bump; live DB empty; recovery not performed |
| PV-3.1 | Bump image tag once PRs merge, remove worktrees | compose pinned to a release that contains the fixes | Claude | PV-2.5 | Done 2026-10-02 — upstream 2.2.14 (ae6570a) reimplemented #96–#99 itself; PRs #101–#104 closed as superseded, their branches/worktrees removed; n1 on `printventory/printventory:2.2.14`, `pv-graceful.sh` dropped (`docker stop` ExitCode 0 verified), https://printventory.home.jlmeredith.me 200. #106 (render worker, Fixes #100) still open, mergeable, no review yet |
| PV-3.2 | Add auth (or a shared token) to server mode, or get upstream to | HTTP + WS bridge no longer open to anyone on the LAN | Jamie | PV-2.6 | Blocked on Jamie 2026-10-02 — security draft to caffeinegamer@gmail.com still unsent, no maintainer reply; app stays LAN-only (accepted risk in deploy/README.md) |
