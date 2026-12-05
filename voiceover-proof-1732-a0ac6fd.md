# PR #1732 proof status

Base: `dcc56c7146358910b16f09a2d71a6f06309acbc0`.
Head: `a0ac6fdd2e795159c6e2f0a9497a7f87cebd9f7e`.

Proof blocked. This run prohibits graphical apps and computer use. The repository's real capture checklist requires a desktop session and desktop interaction. Windows desktop approval was pending, Linux was second in the lease queue, and macOS repository provisioning twice failed because the mirror tried to fetch into worker/1712-proof while that branch was checked out elsewhere. The previous macOS worker also reported no GUI session. No authorized desktop capture took place.

Real capture/export and audio parity at 1×, 2× and 0.5× with cuts, overlaps, missing, corrupt and short media remain unverified. Pixel identity, same-instant composition/effects/timing, reference and heavy export duration and preview FPS against ±5%, frame time, seek latency, CPU/GPU usage and dropped frames remain unmeasured on this head. There are no new media artifacts.

The [previous proof](https://github.com/EtienneLescot/openscreen-agent-fork/blob/proof/voiceover-c58b/voiceover-proof-1732.md) used the same base and earlier head 4a2d6be91710a2e8864acbc860cb3cb42962b0ef. Its Windows native test-build medians increased 4.1% for the standard case and 6.5% for the heavy case. The follow-up isolated buffer clearing at 2.78 ms debug and 0.42 ms optimized, versus the 420 ms median heavy-export difference. Current code decodes each replacement once before overlay, retains all decoded replacement PCM until the clearing pass completes, and still performs per-voiceover loudness normalization at overlay. Retained PCM is a candidate for measuring peak memory with many overlapping takes. It does not explain the earlier single-replacement slowdown from inspection. Reproducibility and cause remain unknown.

Code inspection also identified a case for the desktop audio matrix. VirtualPreview permits a replacement with nonfinite duration and no element error to mute the source while play() is pending. Export gates the source mute on decoded PCM. Slow loading or media that takes time to report failure can therefore yield a transient preview mute. This is a static finding and was not reproduced in the app.

Rusuban reported rebaseable against the current base and zero open review threads. Keep [#1730](https://github.com/getopenscreen/openscreen/pull/1730) first and recheck rebaseability afterward. Exact-head CI and CodeRabbit were pending at the initial check. No evidence success was recorded.
