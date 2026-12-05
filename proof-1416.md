# X11 cursor fallback proof for PR #1416

- Head: `767c7beb5c2d249267f3ece96e5be474e6e490c6`
- Base (head parent): `e0a5f4b0f9fe431ea83f8525f558777e2134a034`

Vivobook answered the SSH probe, but Rusuban did not grant the lease. Once this worker reached the front of the queue, the probe still reported the lease that expired on December 1 at 20:03 UTC. No captures or measurements ran.

## Protocol for the next run

Reuse the December 2 protocol: run paired 30-second and 90-second busy-screen X11 takes with controlled pointer motion and clicks. Track sampler launches, sidecar timing and clicks, auto-zoom regions, capture CPU including children and dropped frames. For the forced case, use a separate local build that reports zero helper samples at the fallback decision and ignores the helper track during sidecar selection. This simulates absent telemetry and does not exercise a real portal without metadata.

Export the same reference project on both unmodified builds and compare decoded frame hashes. Compare preview and export at the same timestamp and preview size. Measure export time, preview FPS, frame time, seek latency, CPU, GPU and dropped frames with the heavy workload included. Report any software-rendering or GPU-counter limitation explicitly.

## Merge gates

The exact-head CI workflow passed. GitHub reported the PR rebaseable and all 21 review threads resolved. CodeRabbit skipped this head. The capture feature changes 873 production lines and exceeds the 300-line automatic merge limit. Exact-head measurement evidence and owner authorization for merge remain outstanding.

- [PR #1416](https://github.com/getopenscreen/openscreen/pull/1416)
- [Exact-head CI](https://github.com/getopenscreen/openscreen/actions/runs/46821152117)
