# OpenScreen #1543 Linux proof follow-up

- PR head `28a87c8432c7ff970a848bbbd54cbaa11852b392`
- GitHub base SHA observed `71429489b1a4cc10bc8cfa52f47c8d266337d226`
- Worker `worker-20261205141959-b0d2`, December 5, 2026
- [Previous proof record](https://github.com/EtienneLescot/openscreen-agent-fork/blob/f6069312/proof-1543.md)

The Rusuban lease for vivobook succeeded. SSH as `rusuban` reached the assigned worktree. The two worker sessions reported by logind were remote TTYs with no seat. No Wayland socket was present in the worker's runtime directory. The seat0 session belonged to another account. The worker did not use it.

Both /dev/dri and /sys/class/drm listed only renderD128. It mapped to PCI device 0000:03:00.0. Opening it read/write as uid 30033 failed with Permission denied. The account belonged only to its own group and the node was owned by root:render. There was no second render node. The lease was released after these checks.

No new capture or rendering artifacts or measurements were obtained. The remaining checks are normal Wayland DMA-BUF capture, recovery to the next render node, recovery to shared memory, decoded reference export pixel identity, same-instant preview/export agreement at preview size, and heavy-case real-app comparison against base. The latter needs export wall time and preview FPS within 5%, plus frame time, seek latency, CPU, GPU and dropped frames.

Provision a permitted dedicated Wayland session and two usable DRM render nodes for the worker account, or register an approved Linux machine with that setup. Acquire a fresh lease before running the checks. [PR #1476](https://github.com/getopenscreen/openscreen/pull/1476) remains open and is a prerequisite. Recheck the live head and pin the baseline before measuring. The PR has 871 changed lines across six production files and exceeds the 300-line lock.
