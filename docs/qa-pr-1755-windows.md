# PR #1755 Windows Studio verification

Status: blocked. Windows Studio measurements are pending.

- Base: `ce663c121ca41be546782f9b4299b10aeffe775d`.
- Head: `3dfa080063724bb2630dc23462438ae98fd70019`.
- `gh pr view 1755 -R getopenscreen/openscreen --json headRefOid,baseRefOid,baseRefName` returned those revisions on main and `git merge-base <base> <head>` returned the requested base.
- Leased dedicated `windows-qa` as worker `worker-20261210002127-a4fd`. SSH as `rusuban` succeeded and `query user` showed that account active on console session 1. The lease was released after the capability check.
- The [base](https://github.com/getopenscreen/openscreen/actions/runs/48299440126/artifacts/16283190161) and [head](https://github.com/getopenscreen/openscreen/actions/runs/48309043616/artifacts/16288431200) Windows x64 diagnostic artifacts were available. The workflow packages the WGC helper and diagnostic CLI. Both regular CI runs reported zero artifacts. This run exposed no approved exact-build launcher or computer-use tool for Windows. No Studio build or launch was attempted and no desktop input was sent.

## Pending checks

1. In the leased worker worktree, prepare independent Studio builds at both SHAs. Record the executable, renderer bundle and native addon hashes. Launch each build with its own profile through the approved launcher and match the running executable to the recorded build. Verify the computer-use tool sees and controls that Studio window.
2. Record an editable cursor with the HUD, stop into Studio and export MP4. Launch a second instance with the same profile and confirm the existing instance handles it.
3. Use the same [cut and control fixtures](https://github.com/getopenscreen/openscreen/commit/6c37c9cc5585a55821d20c3482b04d6169d51736) and export settings on both builds. At 2.000 and 2.300 s, check for the base cut snapping ahead of the control and for the head cut holding the smoothed cursor until 2.400 s. Measure the transition with enough temporal resolution to verify the 15 ms tolerance.
4. Compare decoded frame hashes across the full unaffected control exports. Compare effects, composition and cursor timing in preview and export at the same timestamps and preview dimensions.
5. Repeat normal and heavy workloads on the same display and graphics backend. Report export time and preview FPS against the ±5% gate, with frame time, seek latency, CPU, GPU and dropped frames.

The [macOS native results](https://github.com/getopenscreen/openscreen/blob/f07da616312838901aa9d1baea7a45f1157b61bf/docs/qa-pr-1755-macos.md) cover the synthetic compositor fixture. Studio verification remains pending on macOS, Windows and Linux.
