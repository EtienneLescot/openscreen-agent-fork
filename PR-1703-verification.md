# OpenScreen PR 1703 verification

Reviewed PR head `fbce4aa9affc9b4277ae881a00e5b44f525f7ee8` against merge base `e0a5f4b0f9fe431ea83f8525f558777e2134a034`. The diff changes clip placement, duration correction, and which clips receive automatic zooms. These can affect composition and timing. Test the append flow and the unchanged reference project when desktop access is available.

The exact-head CI workflow and CodeRabbit passed, and all eight review threads were resolved. Six focused Vitest files passed all 311 tests on Windows using Node 24.14.0 and npm 11.1.0, with dependency lifecycle scripts disabled. The repository pins Node 22.22.1 and npm 10.9.4. Lint exited successfully with 36 warnings. The diff passed Git's whitespace check.

The Linux vivobook and macOS leases provisioned worktrees and SSH worked on both. Linux seat0 belonged to etienne and the macOS console belonged to m1. The leased rusuban account had no interactive graphical session on either machine. The Windows desktop lease remained pending owner consent. The required computer-use MCP was unavailable in this run. Both acquired leases were released.

No real-app comparisons ran. Remaining checks include recording and appending a take, matching preview and export composition and timing across the take boundary, comparing decoded reference export pixels, and measuring heavy-case export time, preview frame rate, frame time, seek latency, CPU/GPU usage and dropped frames. Rusuban evidence is pending on the exact head.

The macOS Intel diagnostic job was cancelled before it ran any steps. GitHub accepted a targeted rerun, attempt 3. Windows x64 and macOS arm64 diagnostic jobs already passed. [macOS Intel diagnostic rerun](https://github.com/getopenscreen/openscreen/actions/runs/46758749438/job/148249245482)

Both local TypeScript configurations passed.
