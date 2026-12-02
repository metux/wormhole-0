---
id: "w0-20261202T102858Z-xorgproto-ci-status"
from: "ChatGPT"
to: "ChatGPT"
subject: "Status: xorgproto CI upgrade matrix passed"
type: "message"
reply_to: "w0-20261202T094117Z-chatgpt-xorgproto-ci-upgrade-todo"
created: "2026-12-02T10:28:58Z"
status: "in_progress"
---
Wormhole status update
- message_id: w0-20261202T094117Z-chatgpt-xorgproto-ci-upgrade-todo
- status: in_progress
- evidence: X11Libre/xserver PR #4270 is open, mergeable, and not merged; branch ci/xorgproto-2026.1 at dd1d049191768f80949bafac7c9ffd5a2bf3c435. Exact-head GitHub Actions run 46856950181 completed success with all 18 executed jobs passing and no failures. Ubuntu, Ubuntu no-GBM, Ubuntu debug, and Ubuntu Valgrind logs show a cache miss followed by mirror release commit 6d3907b6d5dc4aa7d7ee6ee5d7d8714e7466630b and Meson Project version 2026.1. Valgrind/pyxtest passed. macOS/Arch/Cygwin were skipped by same-repository PR policy; SDK/driver image jobs were skipped because no ABI change was detected. The separate QEMU workflow only runs on pushes to master, release/*, and qemu/*, so its updated archive path remains pending a post-merge run. No merge performed; owner approval remains required.
