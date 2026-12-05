# PR #1675 recording-close proof status

Test target: 26b4177f7c28f9e9bf8bdc289f674fc823f2565e.

- Windows desktop proof is incomplete. The lease request was pending consent when checked. The worker safety frame also prohibits opening graphical apps or using computer control on a person's desktop. No desktop access or live recording was attempted.
- Outstanding Windows checks: record and close with Discard and Trash enabled, verify the project and owned media disposition in the Recycle Bin and preservation of shared media, then record and close with Keep and reopen the saved project. Force a Trash failure on disposable test files and verify the Keep fallback preserves the project and remaining files.
- Exact-head CI reported 6,058 passed and 12 skipped. Automated tests cover view teardown before project deletion, refusal to proceed with permanent deletion after choosing Keep in the Trash failure prompt, reporting partial Trash moves, and shared recording preservation.
- The contributor's macOS video is outstanding. The existing request asks for a real recording with Discard (Trash enabled) and Keep. https://github.com/getopenscreen/openscreen/pull/1675#issuecomment-7436872252
- CI test job: https://github.com/getopenscreen/openscreen/actions/runs/46728940108/job/142971821951
