# PR #1713 Linux proof status

Reviewed head 81e212f7161ef2c33abb04d2aefef05ada5e4368 against merge base e0a5f4b0f9fe431ea83f8525f558777e2134a034. The exact-head CI workflow passed, including both typechecks, lint, and the app test job.

The portal code selects Embedded for a video take requesting Metadata when the portal offers only Embedded among the two recording modes. The bridge records the negotiated mode and retries once on the legacy helper's specific pre-picker error. At this head, startup waits for buffered protocol output after helper exit so the retry can see that error.

Keep #1416 ahead of #1713. At 767c7beb5c2d249267f3ece96e5be474e6e490c6, #1416 remains open and shares capture session, IPC and cursor accumulator files with #1713. After #1416 lands, rebase #1713 and verify that the X11 sampler does not create an editable track for frames with a negotiated embedded cursor.

Desktop evidence is pending. The vivobook lease provided SSH on Ubuntu 24.04.4. The authorized rusuban account only had a remote TTY and the required computer-use MCP was unavailable in the worker. The lease was released. Neither app build ran. Embedded-only Wayland capture, Metadata-capable Wayland and X11 checks, unaffected export pixel identity, same-instant preview/export composition and timing, and heavy-case export time, frame rate, frame time, seek latency, CPU/GPU and dropped frames remain unmeasured.

The PR changes visible cursor control behavior, adds recording interfaces and changes the native build script. Owner review and the supply-chain lock apply.
