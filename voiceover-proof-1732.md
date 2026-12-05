# Voiceover source-mute proof for PR #1732

- PR head tested: `4a2d6be91710a2e8864acbc860cb3cb42962b0ef`.
- Base tested: `dcc56c7146358910b16f09a2d71a6f06309acbc0`.
- Result: audio parity fails. Evidence was marked `fail` on the live PR head.

## Audio parity

- At 1× the existing preview test passed. The Windows native MP4 export retained the 440 Hz source before and after the take (−18.5 dB band mean). During the replacement, the source band fell to −47.0 dB and the 880 Hz narration measured −18.8 dB. Measurements used FFmpeg bandpass (25 Hz width) and volumedetect over 400 ms windows at 4, 6, and 8 seconds.
- A replacement placed at raw 2–4 s on a 10 s clip demonstrated the speed mismatch. Preview keys the non-looping take from raw time, so it mutes programme 1–2 s at 2× and 4–8 s at 0.5×. Export scene tests confirmed programme 1–3 s and 4–6 s respectively. The focused preview harness observed the mismatch at raw 5.0 s (2×) and raw 3.1 s (0.5×).
- In the Windows native mixer, both a missing WAV and a corrupt WAV zeroed the source for the full replacement window. The mixer clears the source before decoding the replacement. In the jsdom preview harness, a failed element with unknown duration left the source audible. A simulated post-metadata decode failure with finite duration still muted it. The preview checked duration and target time, while the error and failed play promise left the mute active.

## Picture and timing

The native Windows D3D11/NVENC harness exported the same 16 s synthetic scene from both commits. It used two cuts, a 2× speed region, an animated shader, a source tone and a replacement voiceover. The standard export had 384 frames at 640×360/24 and the heavier export had 960 frames at 1920×1080/60. FFmpeg SHA-256 of decoded video matched base and head in each case.

| Case | Decoded video SHA-256 |
| --- | --- |
| Standard | `fe9d936605b041d62337a6def88f8e4d601c3c3b3a3d9d19ffe62c625a27c1bc` |
| Heavier | `9f1b4f16ecd133e39eaf4351f72f2e50d77f5eb80eff45f6a59bf28058023e53` |

On the head, the repository's `render_frames_match_export` test compared six sparse render frames against the 384-frame full walk and found zero byte differences. A separate native preview frame at programme 6 s was compared to the same instant of the encoded standard MP4 at 640×360 and measured SSIM 0.987593.

## Headless export performance

Three interleaved runs per commit with Windows D3D11/NVENC in the Rust test build, timed around the native export call. The same fixture and codec were used for each build.

| Case | Base runs (s) | Head runs (s) | Median change |
| --- | --- | --- | --- |
| Standard | 2.756, 2.606, 2.599 | 2.712, 2.733, 2.667 | +4.1% |
| Heavier | 6.850, 6.459, 6.411 | 6.879, 6.987, 6.602 | +6.5% |

The heavier synthetic run exceeded the ±5% threshold. This was an unoptimized native test build, and the real-app performance gate remains open.
## Checks and platform gaps

- 237 focused repository tests across preview playback and audio, scene description, voiceover cuts, and the editor voiceover flow passed. Both local typechecks and lint passed. Two additional export mapping tests and two simulated decode failure observations passed. Two added preview speed parity assertions failed.
- [Exact-head CI](https://github.com/getopenscreen/openscreen/actions/runs/47494961065) passed, including Rust tests on Linux and both macOS architectures and Rust check on Windows. CodeRabbit passed and GitHub reported the PR mergeable but blocked. REST rebaseability and review-thread resolution were unverified.
- Windows independent checks used the headless native pipeline and mocked renderer. Author-reported Windows Electron smoke is on the [PR](https://github.com/getopenscreen/openscreen/pull/1732). Full desktop checks on Windows, Linux and macOS remain open.
- Real-app preview FPS, frame time, seek latency, CPU/GPU usage and dropped frames, plus real-app export performance within ±5% on the reference and heavy projects, remain unmeasured. The run prohibited any desktop app or computer use. The synthetic native runs provide partial evidence.


