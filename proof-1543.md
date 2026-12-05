# OpenScreen #1543 proof record

- PR head: 28a87c8432c7ff970a848bbbd54cbaa11852b392.
- Live main observed at proof start: 71429489b1a4cc10bc8cfa52f47c8d266337d226.
- Original macOS cancellations had no assigned runner, recorded steps, or job logs. The reruns completed on the same head. [Arm64 compositor test](https://github.com/getopenscreen/openscreen/actions/runs/46694025907/attempts/2), [arm64 and x64 diagnostic bundles](https://github.com/getopenscreen/openscreen/actions/runs/46694025909/attempts/2).
- The contributor tested this head on AMD Carrizo plus Radeon R7 M340. VA-API export recovered from init failure on renderD129, verified DMA-BUF import on renderD128, and completed hardware export. X11 capture used MemFd and software encoding. The helper suite reported 118 passed and one live PipeWire test ignored. [Contributor's exact-head results](https://github.com/getopenscreen/openscreen/pull/1543#issuecomment-7385208038).
- The older libva setup still depends on the vaMapBuffer2 shim in [#1476](https://github.com/getopenscreen/openscreen/pull/1476), which is open and must land first.
- The PR changes 871 lines across six production files (606 additions, 265 deletions). The 300-line size lock applies.

The only listed Linux host, vivobook, did not become available during the 20-minute lease request. No leased Wayland DMA-BUF or hybrid GPU was available. Live capture, capture next-node and shared-memory recovery, decoded-pixel export identity, same-instant preview/export parity, and heavy-case comparison against main remain unverified. The proof is incomplete.
