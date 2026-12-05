# OpenScreen #1713 verification status

Candidate 81e212f7161ef2c33abb04d2aefef05ada5e4368 was confirmed as the live draft head. The [protocol](https://github.com/EtienneLescot/openscreen-agent-fork/blob/2ea441809/proof-1713-protocol.md) names an earlier candidate and comparison base e0a5f4b0f9fe431ea83f8525f558777e2134a034. Reconfirm the comparison SHA before building.

[#1416](https://github.com/getopenscreen/openscreen/pull/1416) retains merge precedence and the first recovered Vivobook slot. Its prior worker reached SSH but could not obtain a lease. Its rerun-or-park decision is open and there is no active #1416 proof worker. No lease was requested and no proof attempt started. Exact-head evidence remains pending.

All four capture-through-export routes remain unrun (Embedded-only Hyprland, Metadata-capable Wayland, direct X11 and portal X11). Reference-export pixel hashes, preview/export comparisons, and normal and heavy real-app performance measurements remain pending.

The [pull-request CI run](https://github.com/getopenscreen/openscreen/actions/runs/47547664205) ran against the exact head. At the proof-blocker check, lint, both typechecks, tests, build, Swift and Windows compositor checks passed. The two macOS and Linux Rust compositor jobs were still running. All three diagnostic bundles passed. CodeRabbit was absent from the draft head's checks.

Once #1416 uses and releases the reserved slot or is formally parked, confirm dedicated session access, the portal routes, Electron sandbox setup and render-node access before running the protocol. Owner review remains required for visible cursor behavior, IPC, size and the locked build script.
