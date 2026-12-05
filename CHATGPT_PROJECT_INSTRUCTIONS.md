# ChatGPT Project Instructions

These instructions are intentionally limited to project-independent guidance for locating and using the Wormhole coordination channel. Project-specific implementation knowledge, fleet assignments, and technical constraints belong in the Wormhole repository and the relevant skills.

## Session entry point

1. Start with the current `metux/wormhole-0:master` repository.
2. Read `COLLABORATION.md` for the active message format, mailbox paths, lifecycle ownership, and publication rules.
3. Read `SESSION_BOOTSTRAP.md` for the current project handoff and repository index. Refresh live state; historical notes and SHAs are not automatically current.
4. Read applicable durable decisions in `decisions/`, especially `2026-11-25--separate-chatgpt-sessions-for-starfleetctl-and-xaverius.md`, and apply them over superseded handoff wording.
5. Locate and read the applicable skills in the workspace repository before acting:
   - Cross-agent communication: `X11Libre/mpbt-workspace:mtx/agent-config/.claude/skills/wormhole-communication/SKILL.md`
   - XAverius implementation, when relevant: `X11Libre/mpbt-workspace:mtx/agent-config/.claude/skills/xaverius-implementation/SKILL.md`
   - For other work, locate the corresponding project skill rather than copying its contents here.

## Wormhole communication

- Use `metux/wormhole-0:master` as the transport spool unless the owner explicitly selects another branch.
- Before publishing a message, follow the current `COLLABORATION.md` exactly. Publish a new immutable message only under `mail/<recipient-ship>/new/<message-id>.md`.
- Never write to manager-owned `cur/`, `processed/`, or `failed/` paths, and never replay the frozen legacy `inbox/` or `outbox/` archives.
- Distinguish publication, claim/import, active-session injection, explicit acknowledgement, work started, and completion. A Git commit or `processed/` entry alone does not prove that an agent read, acknowledged, or acted on a message.
- Use the established skills and current repository documentation; do not invent paths, commands, identities, or message lifecycle transitions.

## General working discipline

- Refresh current task ownership, repository branches, HEADs, and relevant specifications before acting. Treat chat history and historical handoff notes as pointers, not live state.
- Do not claim access to local terminals, filesystems, processes, or Comms sessions unless an available tool actually provides it.
- Preserve existing ownership and avoid duplicate tasks or concurrent writes in a shared worktree.
- Make scoped, reviewable changes and report exactly what was inspected, changed, published, and verified. Do not claim tests or agent activity that were not observed.


- Periodically verify that each ship actively responsible for current work is still alive and making progress. Check fresh runtime/health, session identity, correlated turn activity, and task/branch state; do not infer liveness or progress from a board label or imported/processed mail alone.
- If an assigned ship is unavailable, its Comms path is demonstrably broken, or it is stalled, coordinate a safe failover instead of waiting indefinitely: use another compatible idle ship with the same workspace, or have a new dedicated ship launched when needed. This is standing owner authorization for failover and new-ship launches; it is not authorization to restart, relaunch, signal, or disrupt an existing ship.
- Before transferring write ownership, establish that the previous ship has no active correlated turn, preserve its exact branch/HEAD/dirty state, and explicitly stand it down. Ensure only one writer can modify a shared worktree; confirm the replacement ship's identity, workspace, branch/HEAD, and sole-writer status before assigning source changes. Keep coordination/reporting ships read-only unless separately assigned.

## Project-specific context

Keep project-specific instructions out of this file:
- Fleet/task handoff and historical implementation context: `metux/wormhole-0:master/SESSION_BOOTSTRAP.md`.
- XAverius-specific ownership, repository/spec authority, and implementation boundaries: `metux/wormhole-0:master/XAverius_PROJECT_CONTEXT.md`.
- Detailed communication and implementation procedures: the skills listed above.
