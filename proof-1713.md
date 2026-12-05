# Capture proof status for PR #1713

Head `1cb469ddf13b5f9f6b8bcb6d1851dc631bf51b2b`, PR base `e0a5f4b0f9fe431ea83f8525f558777e2134a034`. This continues report `worker-20261205105454-ec1d`.

## Runtime evidence

Vivobook was reported SSH-reachable. The lease request entered at position 3. The #1416 worker also reported being queued behind an expired December 1 lease on the same host. A lease grant is required before accessing the machine. The worker rules also prohibit graphical apps, computer use and opening windows on anyone's desktop. The OpenScreen CLI supports windowless capture and export, but portal capture normally opens an interactive system chooser. A permitted isolated test session is needed for that path and for visual preview verification.

| Route | Exact-head base/head result | Remaining check |
| --- | --- | --- |
| Embedded-only Hyprland | Unrun. Author confirmed portal capabilities on Omarchy. | With Editable saved, compare base failure before source selection against head recording with System cursor, saved preference retained, no editable sidecar and one cursor in preview and export. |
| Metadata-capable Wayland | Unrun. Session and portal mode unverified. | Verify Editable recording, sidecar and matching cursor behavior in preview and export. |
| Direct X11 | Unrun. Session unverified. | Confirm direct route and compare recording, cursor sidecar and export. |
| Portal X11 | Unrun. Session and portal mode unverified. | Confirm portal routing independently of direct X11 and verify fallback with Embedded-only capability. |

No real-app performance or pixel data were collected. Remaining evidence includes a pixel-identical reference export, same-instant preview/export comparison, and normal and heavy-case export time, preview frame rate, frame time, seek latency, CPU/GPU and dropped frames. The expected Hyprland behavior change needs its own functional comparison because the base is expected to fail to capture with Editable saved.

## Remaining gates

- [Exact-head CI](https://github.com/getopenscreen/openscreen/actions/runs/46855238426) concluded failure. Lint, both typechecks, app tests, build and Linux compositor tests passed. The macOS compositor job was cancelled. The [Intel macOS diagnostic job](https://github.com/getopenscreen/openscreen/actions/runs/46855238520/job/143369979610) was also cancelled.
- [CodeRabbit skipped automatic review because the PR is a draft](https://github.com/getopenscreen/openscreen/pull/1713#issuecomment-7341596690). The exact-head rollup has no CodeRabbit check. Draft readiness is pending.
- Owner review covers the locked helper build script (its probe now asks for an embedded cursor), the cursor availability and tooltip behavior, the probe and notification IPC, and the persisted cursor mode and CLI/MCP contract changes. The diff exceeds the automatic limits with 43 non-exempt files and 762 changed lines.
