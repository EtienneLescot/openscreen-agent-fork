# Linux proof access for PR #1713

Live draft head: `1cb469ddf13b5f9f6b8bcb6d1851dc631bf51b2b`. Prior comparison base: `e0a5f4b0f9fe431ea83f8525f558777e2134a034`.

The [prior report](https://github.com/EtienneLescot/openscreen-agent-fork/blob/7f72975e/proof-1713.md) collected no runtime measurements. The [#1416 handoff](https://github.com/EtienneLescot/openscreen-agent-fork/blob/proof/x11-767c7be-9444/proof-1416.md) recorded that Vivobook answered SSH and that a full 20-minute lease attempt expired behind the December 1 holder. Rusuban worker list confirms holder run worker-20261201164249-d0de is done. Both the Linux Wayland/X11 capability selector and the broad Linux selector routed to Vivobook, reported queue position 2, and withdrew after one try. Host policy denied machine doctor. No alternate registered Linux host was found. Vivobook was never accessed in this run.

The owner needs to recover the stale lease through supported administration or provide a dedicated test host with isolated sessions and a permitted portal picker and preview workflow. Reserve the first recovered Vivobook slot for #1416.

Remaining exact-head work covers embedded-only Hyprland fallback with Editable saved, Metadata Wayland with editable sidecar, direct X11, and portal X11. Record and export on each route. Compare fixed reference exports for pixel identity and same-instant preview/export at preview size. Compare real-app base and head for normal and heavy cases, including export time and preview FPS within 5%, frame time, seek latency, CPU/GPU usage and dropped frames. For the expected Hyprland behavior change, verify the head records one embedded cursor while retaining the saved preference and producing no editable sidecar.

[CI](https://github.com/getopenscreen/openscreen/actions/runs/46855238426) failed overall with the macOS compositor job cancelled. The Linux compositor, app tests, build, lint and both typechecks passed. The Intel macOS diagnostic bundle was separately cancelled. CodeRabbit now reports success and three review threads remain open. Owner review remains due for the locked helper build script, cursor UX, IPC and session changes.
