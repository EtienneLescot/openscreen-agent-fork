# OpenScreen #1543 Wayland proof handoff

The proof targets 28a87c8432c7ff970a848bbbd54cbaa11852b392. No registered Linux machine matched both Wayland and GPU capabilities. An explicit Vivobook lease request returned without a lease. Its previous check found one DRM render node, inaccessible to the lease account, and a Wayland session belonging to the owner.

The owner needs to arrange registration of a dedicated dual-GPU Linux host. The host administrator needs to provide a dedicated Wayland session with working PipeWire and screen-cast portal access, and read/write access for the lease account to both GPUs' DRM render nodes. Confirm that the two nodes map to distinct GPUs and that the required VA-API capabilities are available to that account.

After leasing the provisioned host, verify the live head and comparison base. Exercise multi-GPU device selection with actual Wayland capture and export. Compare decoded reference-export pixels for identity and compare preview and export at the same instant and preview size for effects, composition and timing. For normal and heavy real-app cases, collect before/after export time, preview FPS, frame time, seek latency, CPU/GPU usage and dropped frames. Export time and preview FPS must stay within 5% of base. Record results for the tested head through Rusuban.

No capture, export or performance measurements ran in this attempt. Remaining gates include hardware proof, the #1476 dependency, the size lock and exact-head CI verification. Rusuban showed CodeRabbit passing, zero open threads and a rebaseable head. Its failure rollup showed an ignored Discord check failure.
