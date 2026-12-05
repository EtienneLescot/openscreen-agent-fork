# Real-GPU VAAPI proof for #1476

The target is [PR #1476](https://github.com/getopenscreen/openscreen/pull/1476) at `f70e2ef258049db3503523bf4fa0b41119d102fd`. Its GitHub base and the local merge base of those two commits are both `52354143afff93014e959b5177fcce4c0f122c2d`.

## Vivobook

Rusuban put this run first in the lease queue. Host rules denied `rusuban machine list`, `rusuban machine probe vivobook`, and `rusuban machine doctor vivobook`. The [recent #1416 run](https://github.com/EtienneLescot/openscreen-agent-fork/blob/proof/x11-767c7be-9444/proof-1416.md) reported successful SSH reachability and a lease still displayed past its December 1 expiry. Rusuban worker history shows that the listed holder, `worker-20261201164249-d0de`, ended on December 1. This suggests stale lease state. The live lease owner and current SSH reachability could not be verified directly in this run.

Vivobook is the only listed Linux test machine. An earlier leased run identified Ubuntu 24.04, libva 2.20 and AMD Mendocino, and got EACCES opening `/dev/dri/renderD128` as `rusuban`. GPU access in a fresh session remains to be verified.

## Test scope

- Capture with the exact base and exact head on the same real GPU and libva older than 2.22. Record the selected encoder, helper exit status, and whether the recording decodes. The exact base already checks for a Vulkan H.264 encode queue before opening the encoder, so the original [#1340](https://github.com/getopenscreen/openscreen/issues/1340) SIGSEGV may be absent. Report the observed base behavior and retain that baseline for the comparison.
- Export the same reference project and compare decoded frames for pixel identity. Compare a preview frame with the export at the same timestamp and preview size.
- Measure export time and preview frame rate in the real app against the ±5% requirement, including a heavy project. Record frame time, seek latency, CPU, GPU and frame drops.

## Outcome

Rusuban returned `refused: no machine after 20m: the run left the queue`. No lease was granted, so the base capture, exact-head VAAPI recording, rendering comparisons and real-app performance measurements remain pending. The evidence state was left at `todo`.

A Rusuban administrator can inspect and clear the suspected stale lease, then verify that a fresh leased session can open the render node. An equivalent approved Linux machine with a real GPU, libva older than 2.22, and a test session isolated from a person's desktop can also run the proof.
