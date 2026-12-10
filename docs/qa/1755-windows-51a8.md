# PR #1755 Windows Studio proof status

Run worker-20261210121335-51a8, enrolled windows-qa Windows guest, interactive rusuban console session 1, 1024 × 768 virtual display. SSH, desktop doctor and window enumeration initially succeeded. The visible Studio windows belonged to other QA builds. They were left untouched.

The live PR head was 3dfa080063724bb2630dc23462438ae98fd70019. The local origin/main merge base and parent were both ce663c121ca41be546782f9b4299b10aeffe775d.

| Arm | Official Windows x64 build run | Installer SHA-256 verified on guest |
| --- | --- | --- |
| Base | [48531705147](https://github.com/getopenscreen/openscreen/actions/runs/48531705147) | B42A17ADF2F02816B22E3DF80C1011D7C72E3B0835C55823AE23671C95329F6A |
| Head | [48531705302](https://github.com/getopenscreen/openscreen/actions/runs/48531705302) | 3784CBF5D7528567E164B89B998023C8CC918E0203C6989CF32B475E2CF00B7C |

Each installer was extracted with 7-Zip into its own arm in the temporary leased worker worktree. Each app payload contained 153 files. The staged launcher required the enrolled console and used a separate profile per arm. The [fixture generator](https://github.com/getopenscreen/openscreen/commit/6c37c9cc5585a55821d20c3482b04d6169d51736) supplied the cut and control projects and cursor sidecar. The media was regenerated at 480 × 270, 30 fps with a burned-in, zero-based source frame number. The cut starts at timeline 2.400 s and source 2.500 s, frame 75. A retry should verify the displayed source number and the exact timeline instant since consecutive export frames can share source frame 75.

After staging, screenshot returned no image. A retry reported both an unavailable QA lease and an SSH banner exchange timeout. Neither verified Studio build was operated. The first incoming frame was untested, as were base drift, corrected timing, preview/export agreement and unaffected decoded pixel identity. Export time, preview FPS, frame time, seek latency, CPU/GPU and dropped frames were unmeasured, including the heavy case. Physical display, capture and hardware GPU coverage were outside the guest scope.

Evidence remains todo on the head, including Linux and the incomplete macOS checks.
