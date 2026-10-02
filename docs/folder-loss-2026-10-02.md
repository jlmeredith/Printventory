# Missing folder hierarchy — 2026-10-02

The Mac SMB library failed to remount after n1 restarted on October 1. Printventory's server-mode scan treated inaccessible models as deleted files and removed their catalog records. The folder tree comes from those records, so it disappeared. This happened before the October 2 upgrade to 2.2.14; the upgrade did not remove folder navigation.

## Primary evidence

- **n1 syslog:** October 1, 20:41:11 MDT: `Remote Share '//MAC-MINI-M4/ExternalSSD' is not set to auto mount.` Inspection on October 2 found `/mnt/remotes` empty. This contradicts the auto-mount claim in `deploy/README.md`.
- **Persisted app log:** `/mnt/user/appdata/printventory/data/logs/app.log` records `2026-10-02T02:43:13.357Z [info] Server mode: Removed 5409 missing or skipped files from library` — October 1, 20:43:13 MDT. The subsequent image bump is recorded in [PV-3.1](wbs/upstream-contributions-WBS.md).
- **Source at release `ae6570af90e1fa428efbbe80b15fcdc804d9df0e`:** [main.js:4876–4879](https://github.com/TechJeeper/Printventory/blob/ae6570af90e1fa428efbbe80b15fcdc804d9df0e/main.js#L4876-L4879) runs missing-file cleanup before scanning the root. [Lines 4692–4760](https://github.com/TechJeeper/Printventory/blob/ae6570af90e1fa428efbbe80b15fcdc804d9df0e/main.js#L4692-L4760) classify inaccessible paths as missing, then automatically delete model records and their relationships in server mode. The behavior predates 2.2.14.
- **Folder tree:** [main.js:12883–12895](https://github.com/TechJeeper/Printventory/blob/ae6570af90e1fa428efbbe80b15fcdc804d9df0e/main.js#L12883-L12895) reads indexed `filePath` values, not the filesystem; [folder-tree-lib.js:313–315](https://github.com/TechJeeper/Printventory/blob/ae6570af90e1fa428efbbe80b15fcdc804d9df0e/folder-tree-lib.js#L313-L315) omits roots without indexed models. `folder-tree.js` is unchanged between previous source checkout `16b728f` and release `ae6570a`.
- **Read-only database inspection on n1:** live `/root/.config/printventory/data/printventory.db` and `/root/.config/printventory/backup_printventory.db` each contain zero model rows. `data/printventory.db.mirror-bak` contains 4,064 rows, all under obsolete `/mnt/models/m4/` paths; it is not a verified current recovery copy. Queries ran inside the deployed container using `better-sqlite3` with `readonly:true` and `fileMustExist:true`.

## Recovery boundary

Restore the existing Mac SMB mount and enable its persistent auto-mount, then rescan only after confirming the intended library is accessible. Protect catalog cleanup against offline roots before relying on unattended scans. A rescan rebuilds the index and hierarchy; it does not guarantee recovery of deleted catalog metadata. The original `/Volumes/ExternalSSD/3D Printing` directory was confirmed to exist by the investigating orchestrator; individual files were not exhaustively verified.

This investigation made no production changes and ran no tests or load. Logs were read over **ssh linkstationn1**; source comparison ran locally. The deletion log counts catalog records, not confirmed deleted source files.

Related: [deployment](../deploy/README.md), [WBS PV-3.3](wbs/upstream-contributions-WBS.md), Graphiti memory group `printventory`, episode `FINDING: Offline SMB scan erased Printventory folder catalog`.
