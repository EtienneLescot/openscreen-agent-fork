# PR #1746 image editor verification

- Head: e777ff5c6c13698e4b1d963438f293fa7c78b900
- PR base and merge base: eb36b98b205b0b28e69935570f72267fd05b689c
- Complete Git diff obtained with full-index binary patches. Git reports 393 files, 101,824 insertions and 148 deletions. The local diff is 205,311,117 bytes. This branch carries the report only.

## Build input audit

The diff adds GitHub release, Discord and Nix automation and Gitea test and release workflows. The Windows release paths use Azure signing secrets. The Gitea release workflow also uses its API token, and the Discord workflow uses webhook and bot secrets. The package lock adds lifecycle hooks for koffi, onnxruntime-node, protobufjs, sharp and tesseract.js. The OCR build installs Python packages and PyInstaller without an exact hash-locked dependency set. Model fetch scripts use a private release endpoint and Hugging Face model paths on main. The tree ships OneOCR and companion DLLs whose provenance was not independently verified. It also contains Outlook bounce snapshots unrelated to the editor. Review those for removal before preparing a clean branch.

I did not establish verified build inputs or execute the PR, its dependency hooks, scripts or workflows. No test host was leased because the build-input prerequisite was unmet. Fork CI and the PR were left unchanged.

## Evidence gaps

Reference decoded pixel identity, heavy-case real-app export time and preview FPS within 5%, same-instant preview/export composition and timing, time per frame, seek latency, CPU/GPU usage and dropped frames are all unmeasured. The changes to shared Vite configuration, Electron IPC and native capture files prevent inferring those results from the editor isolation alone.

## Editor split

A fresh file-based port is practical. Start from the editor model, session, canvas renderer, tools, codecs, tests and screenshot locale namespace. Mount an open/edit/save flow using a small file and clipboard bridge. Keep the existing app build configuration except for the editor dependencies actually used. The existing workspace combines capture, OCR, printing, PDF and persistence with editing, so it needs adaptation or staged ports. Initial editor commits follow a large internal checkpoint and depend on prior screenshot contracts and mounting code, so replaying the series as-is would preserve the coupling. Leave the unrelated release/CI, OCR runtime and downloads, guide, MCP and Kdenlive work out of the initial port. A build of that split was outside this proof mission.
