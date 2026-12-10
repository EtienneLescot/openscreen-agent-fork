# OpenScreen #1763 alternating Studio preview measurements

Vivobook Linux x86_64, leased isolated X11 :191, Openbox at 1280×720. Electron 43.4.1 with the same CPU launch flags and native compositor on both arms. Head 2aeef29031da336835f14907275f506962ee4c55 was verified live and against the staged source marker. Base 85da807c4480f4f24148d54d40e5653cfdad67e8 used the staged comparator of identical tree 2e52b3e1765ff90b60afcc6027202a45721ae6df. No rebuild or transfer of runtime artifacts.

Loaded the six-second Heavy reference project in Studio using scoped X11 input. Fixture SHA-256 before and after was 3bb5ee45bd0f2356e82d50a1ccdda37938a609628823a5d7747c0fbe70854d32. Both timelines showed the six-second clip, three annotations, 1.80× zoom and imported music. The profiles under the stage's profiles directory were named worker-20261210095829-8693-base-hud and worker-20261210095829-8693-fixed-hud. Both began fresh and were reused on relaunch. Reopened the same project from recent projects, warmed with a full playback and a ruler seek after each launch, and ran one arm process at a time. Used the same ruler seek from the end to zero then clicked play. Collected canvas paint timestamps with playback time in [0.500, 5.500) seconds. Both arms had a 284×160 backing canvas, 272×153 CSS canvas and 1224×689 renderer viewport with DPR 1.046875, visible at the window boundaries.

Process logs showed CPU fallback on llvmpipe and no sign of pending recording handoff, asset import, model download, transcription, or export during sampling. The compositor log's dmabuf export flag describes a backend capability. The observer counted renderer presentations and sampled Linux process-tree CPU near the two window boundaries. CPU percent is relative to one logical core. One-minute host load ranged 2.37–3.74 during measurement.

| Order | Arm | Canvas FPS | Median paint interval (ms) | CPU (%) |
| --- | --- | ---: | ---: | ---: |
| 1 | Base | 19.00 | 37.6 | 569.45 |
| 2 | Head | 19.20 | 36.8 | 568.40 |
| 3 | Head | 19.80 | 38.4 | 561.92 |
| 4 | Base | 19.40 | 35.8 | 568.81 |
| 5 | Head | 20.40 | 35.1 | 564.56 |
| 6 | Base | 19.40 | 35.6 | 565.38 |
| 7 | Base | 18.20 | 39.5 | 549.10 |
| 8 | Head | 20.00 | 37.0 | 563.77 |

Base mean 19.00 FPS, median 19.20, range 18.20–19.40. Head mean 19.85 FPS, median 19.90, range 19.20–20.40. Change +4.47% overall, +1.56% in ABBA and +7.45% in BAAB. Mean process-tree CPU was 563.19% base and 564.66% head. One disjoint seek from 6.000 to 2.998 s took 150.7 ms on base and 144.8 ms on head from pointer-down to first canvas paint at the target. Native frame timing and preview-drop counters were unavailable, as were hardware GPU measurements.

The controlled run did not reproduce the earlier serial repeat's −6.34% (20.00 to 18.73 FPS). The earlier four-pair result was +3.4%. Differences between blocks and protocols leave software performance unresolved against ±5%. The PR changes recording import, handoff and asset loading, with no direct changes to the ongoing preview loop. No causal cost was isolated. The timeline correction and draft PR head were preserved. #1766 remains first.

The prior unaffected export and preview/composition comparisons remain separate passing scope. Wayland Slurp/HUD A/B is a separate mission. Hardware GPU, capture devices, native preview-drop evidence, Windows and macOS remain pending.

Raw JSON, observer and launch logs are in the coordinator's durable project scratch under openscreen/1763-alternating-perf.

[Prior serial repeat](https://github.com/getopenscreen/openscreen/blob/b3866a13/proofs/1763-2aeef-vivo/performance-repeat.md)

