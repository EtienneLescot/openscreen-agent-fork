# Windows OBS Virtual Camera verification for PR #1684

Target head `3d6b3d15297043074e7d7ae64c2b530e097cd217`
and base `19db741e3f889912ad0dde0f08bbd1c0186e07aa`.

## Source review

The diff changes only DirectShow webcam initialization. It requests a null graph reference
clock before capture starts for the OBS Virtual Camera CLSID. Failure to query the graph
interface or set the clock aborts that camera's initialization. The capture loop still
timestamps both tracks from the same recording tick, with paused time subtracted. Decoded
motion and source timecode must be checked because the recorder can repeat a stale camera
frame while writing normally spaced timestamps.

The [application CI](https://github.com/getopenscreen/openscreen/actions/runs/48281952922)
and [diagnostic bundle CI](https://github.com/getopenscreen/openscreen/actions/runs/48281952815)
completed successfully on the pinned head. The [reporter](https://github.com/getopenscreen/openscreen/issues/1683)
measured 181 camera frames in about six seconds using a patched 2.4.0 helper. They reported
12.368 seconds for both tracks and no additional camera delay after a four-second pause.
Those measurements were made on the reporter's setup.

## Windows desktop proof

Blocked. The Windows desktop lease ended after 20 minutes without consent or a lease grant. This worker also lacks
the project-approved computer-use MCP needed to see and drive OpenScreen and OBS.

On each build, record the same looping OBS source with a visible frame counter and a
screen timecode. Use both a continuous take and a take with a four-second pause. Compare
decoded camera motion, longest unchanged interval, screen and webcam timestamps and
durations, and the change in camera-to-screen source timecode offset across resume.
Use the same saved reference project and settings on both builds to compare decoded
export pixels and export time. Match preview and export composition and timing at the
preview size. Measure preview FPS, frame time, seek latency, CPU, GPU and dropped frames
in the real app, including the heavy case.
