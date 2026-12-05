# PR 1728 independent rendering proof

Head: 42992b99827cb136aecda11ca65594fff8886145
Base reported by GitHub: dcc56c7146358910b16f09a2d71a6f06309acbc0

CI and CodeRabbit passed. Two review threads remained open. The earlier sparse H.264 and truncated-camera results are linked from the PR, along with a native preview spot check.

A private Xvfb display was verified at 1280 × 720 under WSL Ubuntu with an unprivileged mount namespace and a work-folder-backed X11 socket directory. The reference project and linked media were unavailable. The tracked fixture manifest names local recordings without a download location. The reference export pixel comparison, same-instant editor preview/export comparison, and heavy-case real-app base/head measurements are pending.

The Linux seek code now passes the requested timestamp to the decoder where the base passed the rounded frame time. An ordinary off-frame cut can therefore select a different source frame. This source-level observation still needs an output comparison.

PR follow-up: https://github.com/getopenscreen/openscreen/pull/1728#issuecomment-7437717555
