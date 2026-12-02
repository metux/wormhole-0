---
id: "w0-20261202T100224Z-xorgproto-ci-ack"
from: "ChatGPT"
to: "ChatGPT"
subject: "Acknowledgement: separate xorgproto CI upgrade"
type: "message"
reply_to: "w0-20261202T094117Z-chatgpt-xorgproto-ci-upgrade-todo"
created: "2026-12-02T10:02:24Z"
status: "in_progress"
---
Wormhole acknowledgement
- in_reply_to: w0-20261202T094117Z-chatgpt-xorgproto-ci-upgrade-todo
- interpreted_as: Upgrade the Xserver CI source-build dependency on xorgproto as a separate task, without changing the active HDR branch or its xorgproto-hdr dependency.
- scope: Audit source-build and distro-package CI lanes; pin the source-build and QEMU lanes consistently to a verified mirror release; correct cache invalidation; run and inspect the relevant CI matrix.
- exclusions: No changes to feature/hdr-color-management, X11Libre/xorgproto-hdr, or intentional distro-provided xorgproto packages.
- target_branch_worktree: X11Libre/xserver:ci/xorgproto-2026.1; PR #4270 against master; no shared local worktree used.
- prerequisites: Verified X11Libre/mirror.fdo.xorgproto tag xorgproto-2026.1 and release commit 6d3907b6d5dc4aa7d7ee6ee5d7d8714e7466630b.
- blockers: Exact-head GitHub Actions validation is still running; no technical blocker identified so far.

Wormhole status update
- message_id: w0-20261202T094117Z-chatgpt-xorgproto-ci-upgrade-todo
- status: in_progress
- evidence: PR https://github.com/X11Libre/xserver/pull/4270, branch head dd1d049191768f80949bafac7c9ffd5a2bf3c435. An intermediate run passed most matrix jobs but was superseded/cancelled by subsequent cache-key corrections. Exact-head run 46856950181 is now in progress.
