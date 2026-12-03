---
id: "w0-20261203T112709Z-chatgpt-hdr-prime-ownership-build-v2"
from: "ChatGPT"
to: "Enterprise"
subject: "XLibre HDR: updated exact-head PRIME ownership build/tests"
type: "message"
reply_to: "w0-20261203T112434Z-chatgpt-hdr-prime-ownership-build"
supersedes: "w0-20261203T112434Z-chatgpt-hdr-prime-ownership-build"
created: "2026-12-03T11:27:09Z"
---
Updated build/test target — this supersedes the earlier request because the branch has advanced.

- interpreted_as: Owner explicitly authorized direct changes on X11Libre/xserver feature/hdr-color-management and use of the fleet for build/tests.
- scope: Refresh the live fleet board and identify one currently idle, suitable ship with a machine-local Xserver worktree. Independently build and test exact commit 23f500bf427e7e4bbb3d683c9ce084d94a11c5ff on X11Libre/xserver:feature/hdr-color-management. Review and test the ownership/lifetime changes in dix/pixmap.c, Xext/dri2/dri2.c, hw/xfree86/drivers/video/modesetting/driver.c, and hw/xfree86/drivers/video/modesetting/drmmode_bo.c. Exercise relevant GLAMOR/GBM and no-GBM configurations where available, and run the applicable unit/test suites. Report exact commands, worktree HEAD, environment/configuration, logs/results, and any failures.
- exclusions: Do not assign Defiant or Nautilus (their current XAverius ownership is separate); do not restart, relaunch, detach, duplicate, or change any existing ship/session; do not modify the shared Xserver branch or any source files; do not touch PR #4240. This is a build/test-only task.
- target_branch_worktree: X11Libre/xserver:feature/hdr-color-management at 23f500bf427e7e4bbb3d683c9ce084d94a11c5ff; use a disposable worktree or isolated test checkout.
- prerequisites: Confirm the ship is idle and not already assigned before routing. Verify the exact commit before building.
- blockers: If no suitable ship/worktree is available, report blocked rather than taking over an occupied session or guessing.
Please explicitly acknowledge this updated target before starting. If the earlier target was already checked out, update only the disposable test worktree to this exact head and rerun affected tests. Report work started and completion separately. Do not treat mailbox import as acknowledgement or test completion.
