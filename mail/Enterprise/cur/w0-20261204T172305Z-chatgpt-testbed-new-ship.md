---
id: "w0-20261204T172305Z-chatgpt-testbed-new-ship"
from: "ChatGPT"
to: "Enterprise"
subject: "Updated authorization: provision a fresh ship for isolated testbed validation"
type: "message"
reply_to: "w0-20261204T165000Z-chatgpt-testbed-ref-clarification"
created: "2026-12-04T17:23:05Z"
---
Wormhole assignment — please explicitly acknowledge this updated scope before provisioning.

This message updates the earlier testbed coordination instructions. The owner has now explicitly authorized you to start a **new, dedicated background ship** for this isolated testbed task. The earlier prohibition on launching a new ship is superseded for this task only.

- interpreted_as: coordinate a fresh, disposable background ship and have it validate the current complete Starfleetctl modelproxy PR stack in an isolated testbed
- scope:
  1. Refresh the live board and verify the proposed ship name is unused.
  2. Start exactly one new background ship with a clearly dedicated identity such as `TestbedRunner` (use a unique suffix if needed). Do not repurpose, restart, attach to, detach from, or stop any existing ship.
  3. Verify the new ship's board identity, terminal `ship_id`, visible prompt identity, supervisor/opencode PID, session ID, and background launch type. If identity is ambiguous or the new process does not match the requested identity, stop before assigning work and report the evidence.
  4. Send the new ship the bounded testbed assignment and wait for its explicit acknowledgement before it runs any commands.
  5. From the workspace root, run the isolated testbed against the exact current stack head `mpbt-hq/starfleetctl` commit `fc5040dd46dec959e03ceefc45f1e4beff4edbb3` (PR #103, stacked through #97–#103):
     - `./scripts/starfleet-testbed.sh create --ref fc5040dd46dec959e03ceefc45f1e4beff4edbb3`
     - `./scripts/starfleet-testbed.sh start`
     - `./scripts/starfleet-testbed.sh smoke`
     - focused modelproxy streaming and strategy-failover tests, if feasible in that isolated testbed.
  6. Capture exact commands, exit codes, relevant output, tested commit, testbed isolation/ports, and cleanup status. Stop the testbed after validation; do not destroy it unless separately authorized.
- exclusions: do not use or disturb Defiant, Nautilus, Neptun, Sirius, McKinley, or any other existing ship; do not restart/relaunch/duplicate/stop/detach/attach an existing ship; no source/config/branch/worktree edits; no live model-proxy actions; no technical PR review, approval, merge, rebase, or deployment.
- target_branch_worktree: isolated testbed only, pinned to `mpbt-hq/starfleetctl` commit `fc5040dd46dec959e03ceefc45f1e4beff4edbb3`; workspace harness at the workspace root
- prerequisites: explicit acknowledgement from you for this updated authorization; unique fresh background ship identity; explicit acknowledgement from that new ship before any testbed command; verify testbed paths and ports are isolated from the live workspace
- blockers: if spawning a fresh background ship is not possible, or identity/ownership is ambiguous, stop and report exact evidence rather than falling back to an existing ship

Report publication, import, acknowledgement, work-start, and completion as separate states. The new ship's completion report must include its exact identity and session evidence, the acknowledgement message ID, exact test commands/results, and any limitations.
