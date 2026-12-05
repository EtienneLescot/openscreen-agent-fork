# Linux verification of OpenScreen #1726

Compared the draft [#1737](https://github.com/getopenscreen/openscreen/pull/1737) at `06615592102a0e48d64045f6eefde1937e309b1d` with its base `4e19f59e420afba3a5291be4fb68e57384686a33`. The [reporter’s original project](https://github.com/getopenscreen/openscreen/issues/1726) was unavailable. The reporter’s successful run used a separate patch with sliced decode. The draft’s previous worker report records a successful 7,634-second synthetic Windows native export under a 4.5 GiB process limit.

## Linux native export

Ubuntu WSL2, software Vulkan llvmpipe, libopenh264, pinned FFmpeg n8.1.2 SDK, Rust 1.94.1. Both revisions were compiled separately with the dev profile and distinct binary SHA-256 digests. The same small Rust harness called the production Linux compositor directly with displays unset. The input was 1280×720 at 30 fps H.264 with 48 kHz stereo AAC, generated using FFmpeg testsrc2 and a 440 Hz sine at 2× amplitude.

| Case | Base wall / user CPU / peak RSS | Head wall / user CPU / peak RSS |
| --- | --- | --- |
| Six-second single clip | 9.26 s / 16.10 s / 512,612 KiB | 6.44 s / 15.55 s / 487,636 KiB |
| 100-second multi-clip, retime and imports | 54.09 s / 217.89 s / 615,184 KiB | Unavailable |

The six-second files finalized with 180 H.264 frames and 283 AAC packets. Decoded YUV420p SHA-256 matched at `18a92ae21a769eb434a0c2cc9e76277baf2a01af91c4148186deaa6831286e4e`, and decoded float PCM SHA-256 matched at `f54ce3dd0d68627b09640c922644b9277bba6e4e1779d56659a25d0c9d96efef`. Pipeline time was 3.668 s versus 3.345 s, or 49.07 versus 53.81 output frames per second. These single observations include cold-start variability.

The heavy case used two contiguous 60-second clips, the first retimed to 1.5×, two overlapping 48 kHz stereo imported sine tracks and +12 dB programme trim. The base finalized at 100 seconds with 3,000 H.264 frames and 4,689 AAC packets. Its pipeline time was 50.91 s and throughput 58.93 frames/s. The heavy run overlapped part of the Electron build attempt. It therefore supplies diagnostic timing only.

## Isolated limiter comparison

Extracted each revision’s production limiter and loudness meter verbatim, compiled with rustc -O and ran three alternating repetitions per case. The stereo input combined 440 Hz and 1,300 Hz sinusoids. The limiting cases inserted 1.05–1.15 amplitude impulses next to each 8,192-sample boundary. Hashes of the float bit patterns matched within each case on all runs.

| Fixture | Median limiter time base → head | Median process peak RSS base → head | Matching 64-bit hash |
| --- | --- | --- | --- |
| 6 s, below ceiling | 2.279 → 2.646 ms | 6,980 → 4,756 KiB | 4941b778c4913bb9 |
| 6 s, over ceiling | 30.515 → 39.325 ms | 8,240 → 4,908 KiB | f68a6519d21a51ed |
| 120 s, below ceiling | 42.937 → 53.069 ms | 92,468 → 47,516 KiB | 0058892bcfc11875 |
| 120 s, over ceiling | 612.196 → 792.129 ms | 115,020 → 47,828 KiB | a9bb84d76a046a3f |

At 120 seconds with active limiting, the head used 58% less process RSS and took 29% longer inside the limiter. This measures a single stage and leaves overall export timing open.

## Review and remaining proof

- The isolated assembly harness matched the base fallback for a canonical single clip and three segments including silence. A one-segment plan with offset 1 and length 2 over a four-sample timeline yielded `[0.1, 0.2, 0.3, 0]` on the owned path versus `[0, 0.1, 0.2, 0]` on the fallback. Current callers build canonical plans. The public helper can misplace samples with other valid plans. [CodeRabbit finding](https://github.com/getopenscreen/openscreen/pull/1737#discussion_r4810920413)
- Decode still holds the requested PCM window. Multi-clip assembly, per-segment retimes and overlapping imports retain length-dependent memory costs. The draft leaves the original Linux crash under memory pressure unverified.
- CI passed the [Linux compositor tests](https://github.com/getopenscreen/openscreen/actions/runs/47522066972/job/145680405720). The exact-head [Nix smoke run](https://github.com/getopenscreen/openscreen/actions/runs/47522067014) finalized a two-second synthetic app export under Xvfb. It supplies no base comparison or preview measurements.
- The vivobook lease timed out after 20 minutes without granting access. The WSL environment became unresponsive during the heavy head export and Electron release-addon build, including new invocations of /bin/true. A complete isolated app session was unavailable. Same-instant preview/export parity, normal and heavy preview FPS, frame time, seek latency, CPU/GPU, dropped frames, and the ±5% real-app export-time comparison remain unverified. WSL also denied access to its hardware render node.
