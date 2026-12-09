# Rendering evidence for OpenScreen #1720

Status: incomplete. Head 794101fb3618b3364f334b9b27c806553114482c. Comparison base 7949d409335c207508ea3abea48cd03183f4a9b3, also the merge base.

The worktree had no installed dependencies, built Electron app, or native binaries. The nine upstream workflow runs listed for this head had zero artifacts. The diagnostic run required action. The documented reference project (proj_a7468696) and export fixture (proj_5b3ac6bc) were absent from tracked paths. No reviewed runtime assets or authorized isolated GPU session were obtained in this run.

Static inspection covered the changed workflow, package and native build entry points and the treatment asset and media paths. The release build stages SHA-256-pinned Sherpa ONNX and CrispASR archives, then extracts them. The app can launch those bundled executables with separately downloaded, hash-checked models. The RNNoise path uses the added npm dependency. Integrity pins alone do not establish that the payloads are reviewed. No project code or installer was executed.

The treatment path maps the original video stream with FFmpeg stream copy. The compositor uses the original recording path to look up cursor telemetry for a treated clip. These source checks cannot establish that the remux preserves timestamps or that preview and export agree at those timestamps. The PR diff passed git diff --check.

Outstanding measurements:

- Decoded frame hashes and timestamps for the reference export on base and head.
- Real-app export wall time and preview FPS for reference and heavy cases, evaluated against the ±5% gate.
- Matched preview/export frames at preview size, with composition and effect timing checked.
- Frame time, seek latency, CPU/GPU usage and dropped frames.
- Treated clip source-to-remux picture and timestamp comparison, plus visible cursor timing in preview and export.

[PR](https://github.com/getopenscreen/openscreen/pull/1720) · [Exact-head diagnostic run](https://github.com/getopenscreen/openscreen/actions/runs/48162247320)
