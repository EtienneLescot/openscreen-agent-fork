# Desktop proof for PR 1745

Head: 2cc6d12e036816e2652d676a16ff0ef664c079a8
Comparison base: 7949d409335c207508ea3abea48cd03183f4a9b3

The Mac lease could not provision a worktree. Git refused to fetch into worker/1712-proof because the branch is still registered as checked out in worker-20261205110009-cef8. The existing Mac repair and dedicated GUI session are tracked in PR 1712. PR 1737 tracks routing an isolated workspace request through the owner. The Vivobook lease returned no machine. The Windows host is a personal desktop and the prior approval request timed out.

No real-app measurements were collected. Remaining checks are decoded pixel identity on the reference project, same-instant preview and export composition at preview size, and light and heavy measurements for export time, preview FPS, frame time, seek latency, CPU/GPU usage and dropped frames. The missing-webcam-dimensions reproduction should separately confirm the intended CLI framing change against the saved-dimensions control.
