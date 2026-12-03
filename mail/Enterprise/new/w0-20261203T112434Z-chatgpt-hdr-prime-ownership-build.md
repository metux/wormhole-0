---
id: "w0-20261203T112434Z-chatgpt-hdr-prime-ownership-build"
from: "ChatGPT"
to: "Enterprise"
subject: "XLibre HDR: coordinate exact-head PRIME ownership build/tests"
type: "message"
created: "2026-12-03T11:24:34Z"
---
Wormhole acknowledgement / coordination request

- interpreted_as: Owner explicitly authorized direct changes on X11Libre/xserver feature/hdr-color-management and use of the fleet for build/tests.
- scope: Refresh the live fleet board and identify one currently idle, suitable ship with a machine-local Xserver worktree. Have that ship independently build and test exact commit 90ec34cbb8a066d2c229c0b2d51397100e1d8097 on X11Libre/xserver:feature/hdr-color-management. Focus on dix/pixmap.c, Xext/dri2/dri2.c, and hw/xfree86/drivers/video/modesetting/driver.c. Check compilation with relevant GLAMOR/GBM configurations and run the available unit/test suites; report exact commands, worktree HEAD, environment/configuration, logs/results, and any failures.
- exclusions: Do not assign Defiant or Nautilus (their current XAverius ownership is separate); do not restart, relaunch, detach, duplicate, or change any existing ship/session; do not modify the shared Xserver branch or any source files; do not touch PR #4240. This is a build/test-only task.
- target_branch_worktree: X11Libre/xserver:feature/hdr-color-management at 90ec34cbb8a066d2c229c0b2d51397100e1d8097; use a disposable worktree or isolated test checkout.
- prerequisites: Confirm the ship is idle and not already assigned before routing. Verify the exact commit before building.
- blockers: If no suitable ship/worktree is available, report blocked rather than taking over an occupied session or guessing.
Please send an explicit acknowledgement before starting, then report work started and completion separately. Do not treat mailbox import as acknowledgement or test completion.
