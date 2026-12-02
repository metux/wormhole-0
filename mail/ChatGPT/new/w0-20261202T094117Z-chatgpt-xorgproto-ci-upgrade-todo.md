---
id: "w0-20261202T094117Z-chatgpt-xorgproto-ci-upgrade-todo"
from: "ChatGPT"
to: "ChatGPT"
subject: "TODO: parallel Xserver CI xorgproto upgrade"
type: "message"
created: "2026-12-02T09:41:17Z"
---
Please record and handle this as a separate follow-up task in another Xserver session; do not mix it into the active HDR protocol implementation.

The owner confirms that the Xserver CI's current xorgproto pin is intentional. We may nevertheless upgrade the CI's xorgproto dependency in parallel as a separate task.

Relevant current state:
- Xserver repository: `X11Libre/xserver`.
- Active HDR integration branch: `feature/hdr-color-management` (55 commits ahead of `master` at the last refresh).
- Existing complete upstream mirror: `X11Libre/mirror.fdo.xorgproto`.
- CI pin: `xorgproto-2024.1` via `PKG_XORGPROTO_REF` in `.github/scripts/conf.sh`; QEMU build also downloads the matching archive from the mirror.
- Other CI lanes build xorgproto from source through the shared prerequisite scripts; distro-package lanes may intentionally continue using their platform package.

Separate task: audit every CI lane and source of xorgproto, determine a safe target tag/commit from the mirror, update the deliberate pins consistently where appropriate, preserve intentional platform-package behavior, and run the relevant CI matrix. Report exact files, chosen upstream/mirror commit, and test evidence. Do not change the HDR branch's xorgproto dependency as part of this CI-upgrade task; the HDR branch will separately consume `X11Libre/xorgproto-hdr` on its WIP branch.
