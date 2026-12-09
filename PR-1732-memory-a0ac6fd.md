# PR #1732 follow-up

Evaluated a0ac6fdd2e795159c6e2f0a9497a7f87cebd9f7e against dcc56c7146358910b16f09a2d71a6f06309acbc0. The earlier verification is in 4e9344b7. The replacement PCM review thread remains open on the live PR.

## Headless Windows diagnostics

The exact-head source collects every successful flagged decode, clears its programme window and retains the PCM until the voiceover overlay pass. This preserves narration order and prevents overlapping replacements from erasing one another. Live replacement storage scales with the sum of decoded spans, including overlaps. At 48 kHz stereo float, 60 one-minute takes require 1,382,400,000 bytes of sample storage alone, plus programme and decoder memory.

A Node process decoded the same generated 60-second AAC tone once per take via FFmpeg to stereo f32 PCM, allocated and touched a programme buffer, and ran each case in a fresh process. Peak RSS is Node's process high-water mark, excluding the FFmpeg child. Each case ran once. This models buffer lifetime with real PCM, without executing the compositor. Node buffer allocation and garbage collection affect absolute RSS.

| Takes | Sequential peak MiB | Retained peak MiB | Retained PCM MiB |
| --- | ---: | ---: | ---: |
| 1 | 118.3 | 118.3 | 22.0 |
| 10 | 405.0 | 514.9 | 219.8 |
| 30 | 844.7 | 1394.4 | 659.3 |

At 30 takes, clearing took 36.1–36.7 ms and decoding plus subprocess overhead took 4.85–5.03 s. Total elapsed was 4.94 s sequential and 5.13 s retained. These timings do not estimate compositor overhead. The prior 6.5% increase was a 420 ms median difference on a debug Windows native export with one replacement, before this retention path existed. Prior direct clearing measurements were 2.78 ms debug and 0.42 ms optimized. The previous timing remains unexplained. A controlled rerun needs the original D3D11/NVENC fixture and interleaved comparisons of base, earlier head and exact head, with separate decode, normalize, overlay and video pipeline timings. No equivalent native export was run here.

## CI and desktop proof

The Intel macOS Rust job failed on exact-head run attempt 2. FFmpeg built, a cache lookup reported ENOTFOUND, and Cargo timed out retrieving the crates.io index for anyhow. Other compositor jobs and CodeRabbit passed. A targeted retry on the same head is appropriate for this infrastructure failure. Project rules do not explicitly authorize a worker to rerun an already-executed workflow. Obtain maintainer authorization or have a maintainer rerun the Intel job. No retry was submitted.

The approved computer-use tool was unavailable to this worker, so no leases or desktop actions were attempted. The previous verification also found that the Linux and macOS console sessions belonged to other users. Linux needs the dedicated X11 lease route with a ready authorized interactive session and working computer-use. macOS needs a leased authorized GUI session for the test account and working computer-use. Windows needs explicit personal desktop lease consent and working computer-use. Verify actual app visibility and input after obtaining each session.

All real Electron checks remain pending on all three platforms. This includes reference pixel identity, same-instant preview/export effects and timing, capture and voiceover behavior including failed and short media, and heavy export time, preview frame rate, frame time, seek latency, CPU/GPU and dropped frames. Evidence remains todo for the exact head.

- [PR #1732](https://github.com/getopenscreen/openscreen/pull/1732)
- [Open PCM retention thread](https://github.com/getopenscreen/openscreen/pull/1732#discussion_r4810973637)
- [Intel macOS job](https://github.com/getopenscreen/openscreen/actions/runs/47518774796/job/145670919297)
