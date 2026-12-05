# OpenScreen #1713 Linux proof protocol

Candidate: 1cb469ddf13b5f9f6b8bcb6d1851dc631bf51b2b. Comparison base: e0a5f4b0f9fe431ea83f8525f558777e2134a034. The PR is a draft. Recheck both SHAs before building and identify the tested SHAs in every result. If the head moves, return to the coordinator before recording evidence.

## Access and order

Reserve the first recovered Vivobook lease for #1416. Request a lease through Rusuban only once #1416 has used and released its slot or the coordinator confirms it was parked. Preserve the merge dependency independently of lease scheduling. The #1416 decision was open at preparation time and the previous worker timed out before it could use the machine.

Use only the leased worktree and permitted isolated sessions. The earlier #1713 report found SSH reachable but lease provisioning blocked. A recent Vivobook readiness run found the active Wayland session belonged to the owner, and the worker lacked access to the DRM render node. Lease recovery alone does not establish access to a dedicated desktop, portal picker, or GPU. Confirm isolation, supported Electron sandbox setup and render-node access before running. Where a real picker needs interaction, arrange a permitted operator. If a route or counter is inaccessible, record the exact blocker and release the lease.

## Capture matrix

Build both revisions with their own Linux capture helper and compositor. Use separate clean profiles, matched build flags and export settings, and a fixed animated source with timed pointer motion and clicks. Save session type, ScreenCast AvailableCursorModes, backend logs, requested and effective cursor modes, settings before and after restart, manifest and cursor sidecar inspection, and resulting exports.

| Route | Checks |
| --- | --- |
| Embedded-only Hyprland | Start with Editable saved. Record the base result, then verify the head reaches source selection, records one embedded cursor, reports System as the effective mode, preserves the saved preference and produces no editable sidecar. Export and inspect cursor motion and count. |
| Metadata-capable Wayland | Verify portal selection, Editable effective mode, aligned pointer and click samples, editable cursor rendering in preview and export, and no embedded duplicate. |
| Direct X11 | Verify actual direct backend selection in an isolated X11 session without an answering ScreenCast portal. Check editable metadata, pointer and clicks, and export. |
| Portal X11 | Verify portal selection from X11 and corroborate it with portal and helper logs. On an Embedded-only portal, verify System fallback and sidecar absence. If Metadata is available, also exercise Editable and confirm sidecar alignment. Export the recorded take. |

Record every head route through export. Repeat on base wherever it can record, and document a base rejection as the expected behavioral difference when applicable.

## Pixel and performance comparisons

- Open the exact same fixed reference project and media on base and head. Keep codec, dimensions, FPS, bitrate and renderer fixed. Decode to a common pixel format and compare per-frame SHA-256, frame counts and timestamps across the full export. Save the hashes and identify the first mismatch if any.
- On both revisions, pause the real editor at known frame timestamps including cursor clicks and effect boundaries. Collect the rendered preview canvas and presented timeline timestamp. Extract export frames by presentation timestamp, resize to the preview dimensions and compare cursor and effect placement, composition and timing. Save paired frames and differences.
- Use the reference for normal playback and export, and a busy 1080p60 edit with webcam, cursor effects, zooms and multiple clips for the heavy case. Run each build once to warm up, then collect at least three measured runs per build per case with alternating order. Lock preview size, refresh rate, export preset, media, hardware and GPU backend. Record full export wall time through finalization, new preview frames presented per playback second, median and p95 frame time and seek-to-first-correct-frame latency, process-tree CPU, GPU engine utilization and capture and preview drops separately. Keep raw samples and report medians and percent changes. Compare export time and preview FPS against the plus or minus 5 percent gate in both cases.
- Inspect scripts/perf-ab/gui-bench.mjs and scripts/perf-ab/export-bench.mjs for reusable instrumentation. The supplied run-gui.sh wrapper uses cygpath. Use an isolated Linux launcher for the actual app, and verify counters measure presented content frames rather than display refresh callbacks. Capture GPU counters with the available driver tool and identify whether GPU or software rendering actually ran.

Recheck the live head before writing evidence. Keep the prior evidence until a new proof run starts. Record the run and attach the report via the Rusuban CLI. Report per-route outcomes, raw measurement locations and any missing gates, then release the lease.
