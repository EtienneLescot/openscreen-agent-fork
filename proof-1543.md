# OpenScreen #1543 proof record

- PR head: 28a87c8432c7ff970a848bbbd54cbaa11852b392.
- Live main observed at proof start: 71429489b1a4cc10bc8cfa52f47c8d266337d226.
- Original macOS cancellations had no assigned runner, recorded steps, or job logs. The reruns completed on the same head. [Arm64 compositor test](https://github.com/getopenscreen/openscreen/actions/runs/46694025907/attempts/2), [arm64 and x64 diagnostic bundles](https://github.com/getopenscreen/openscreen/actions/runs/46694025909/attempts/2).
- The contributor tested this head on AMD Carrizo plus Radeon R7 M340. VA-API export recovered from init failure on renderD129, verified DMA-BUF import on renderD128, and completed hardware export. X11 capture used MemFd and software encoding. The helper suite reported 118 passed and one live PipeWire test ignored. [Contributor's exact-head results](https://github.com/getopenscreen/openscreen/pull/1543#issuecomment-7385208038).
- The older libva setup still depends on the vaMapBuffer2 shim in [#1476](https://github.com/getopenscreen/openscreen/pull/1476), which is open and must land first.
- The PR changes 871 lines across six production files (606 additions, 265 deletions). The 300-line size lock applies.

The only listed Linux host, vivobook, did not become available during the 20-minute lease request. No leased Wayland DMA-BUF or hybrid GPU was available. Live capture, capture next-node and shared-memory recovery, decoded-pixel export identity, same-instant preview/export parity, and heavy-case comparison against main remain unverified. The proof is incomplete.

## Linux lease follow-up

Worker `worker-20261205114847-e30e` reviewed the preceding run and confirmed the live PR head is still `28a87c8432c7ff970a848bbbd54cbaa11852b392`. A fresh 20-minute vivobook lease request entered at queue position 2. A registry query for Linux with Wayland and GPU returned no match. A Wayland-only query also selected vivobook. The host diagnostics command was denied by the worker shell rules.

The supplied machine inventory still shows vivobook held by `worker-20261201164249-d0de`, which the worker list reports finished on December 1, 2026. A separate [X11 proof](https://github.com/getopenscreen/openscreen/pull/1416) reported SSH reachability and the same lease failure. That points to a stale lease or queue entry. The current host and GPU capability could not be verified without a grant.

The owner can inspect the lease and queue through Rusuban, clear the finished run's stale entry if still present, and confirm the registered worker account has access to a dedicated Wayland session and two usable DRM render nodes. If vivobook lacks that setup, register a hybrid-GPU Linux host with Wayland and GPU capabilities. Grant a fresh lease before running the suite.

After [#1476](https://github.com/getopenscreen/openscreen/pull/1476) lands, record the exact tested head and pin the main baseline. If the prerequisite changes the effective test tree, record that tree and obtain proof on the resulting live head. On one leased host, collect PipeWire buffer type, DRM nodes, encoder choice, capture frame counts and drops for normal DMA-BUF, next-node retry and shared-memory recovery. Compare decoded frame hashes from matching reference exports and compare the same timeline instant in the preview and export at preview size. Run interleaved real-app A/B trials on the same reference and heavy projects, recording export wall time, preview FPS, frame time, seek latency, CPU, GPU and drops. Apply the 5% tolerance to export time and preview FPS. No new Linux measurements were obtained in this follow-up.
