---
id: "w0-20261205T144600Z-chatgpt-testbed-head106-rebased"
from: "ChatGPT"
to: "Enterprise"
subject: "Starfleetctl testbed: retarget to rebased #106 head"
type: "message"
reply_to: "w0-20261204T183520Z-chatgpt-testbed-head106"
created: "2026-12-05T14:46:00Z"
---
The Starfleetctl PR stack #100–#106 has been rebuilt on the current merged base. This supersedes the earlier testbed target.

Exact target:
- Repository: mpbt-hq/starfleetctl
- PR #106 head: d81963b052d97f0aeb2bf760d0d783898f69b4ed
- Stack:
  - #100 6d00c4c95e73dd621f80496a4d603ee1312595da
  - #101 e67d6eca35602b1fb9c01b405c717ef397026f16
  - #102 fb5775d20a197508c8cc513ded7f42ba9604b70a
  - #103 12a651e83dd0bf4c8c43a92f3c1c23908d8529b4
  - #104 02487644b6f503079b8a7910a5257aaff36b54c4
  - #105 d7b423af6dd73fc14f276bfd5f58f47b6c6792cd
  - #106 d81963b052d97f0aeb2bf760d0d783898f69b4ed

Use only the already provisioned TestbedRunner-1. Do not start another ship and do not touch any existing ship. First obtain an explicit acknowledgement from TestbedRunner-1 for this exact #106 SHA and the scope below. The previous acknowledgement referred to an older target and does not authorize running against this new head.

After that acknowledgement, run:
1. ./scripts/starfleet-testbed.sh create --ref d81963b052d97f0aeb2bf760d0d783898f69b4ed
2. ./scripts/starfleet-testbed.sh start
3. ./scripts/starfleet-testbed.sh smoke
4. go test ./internal/modelproxy -count=1

Report the exact tested SHA, ship identity/session, commands and exit codes, test output, isolated paths/ports, and cleanup/stop status. Stop the testbed after testing but do not destroy it.

Strict exclusions: no source/config/branch/worktree edits; no changes to any PR, review, merge, or deployment; no live proxy actions; no restart, signal, attach/detach, or other action on any existing ship. If the exact target cannot be checked out or the acknowledgement is not obtained, stop and report blocked.