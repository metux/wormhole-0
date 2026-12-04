# XAverius writer handover to Sirius (2026-12-04)

## Decision

Effective 2026-12-04, **Sirius is the sole XAverius implementation writer** on `X11Libre/xserver:wip/xaverius-nautilus`. Nautilus is stood down from all XAverius source and worktree activity.

This assignment is permanent until the Nautilus Comms failure is definitively diagnosed and the owner explicitly clears/restores Nautilus. A Comms recovery signal alone does not automatically restore its assignment; the owner must make that decision.

## Rationale

The owner reports that Comms is again not functioning for Nautilus. Earlier Enterprise correlation showed Nautilus could process a prior review turn, but subsequent directives were imported without a new correlated turn. Sirius was independently identified as its own terminal/session/process and Comms sender, even though its board displayed an `auto attach=McKinley` field. The owner has therefore explicitly selected Sirius as replacement.

## Ownership and constraints

- Sirius: sole writer for XAverius on `X11Libre/xserver:wip/xaverius-nautilus`.
- Nautilus: stood down; preserve its worktree and any local-only changes. No edits, commits, pushes, rebases, cherry-picks, restarts or relaunches.
- Enterprise: coordination/status only; no technical review or source changes.
- ChatGPT: independent owner-side technical review.
- No concurrent writers. Sirius must verify its own session identity and exact local branch/HEAD/dirty status, and confirm Nautilus is no longer writing before editing.
- Do not restart, relaunch, signal, reconfigure or change branches to make the handover work.
- The current public implementation tip at decision time is `16191e6d610332b9a26f6f71f2136544dd26128c` on `wip/xaverius-nautilus`. This is a routing checkpoint, not proof of Sirius's local worktree state.
- Normative spec: `metux/xav-design:docs/restructure-2026-10-21`, observed at `45d53322788a7e6b38e66c16b8190d108c605575`.
- Stage 2 remains BLOCKED until the normative owner/lease contract is implemented and loader-level lifetime tests pass. No stage acceptance is implied by this reassignment.

## Handover messages

- Sirius assignment: `w0-20261204T182300Z-chatgpt-xaverius-sole-writer-handover`.
- Nautilus stand-down: `w0-20261204T182300Z-chatgpt-xaverius-stand-down`.
- Enterprise coordination: `w0-20261204T182300Z-chatgpt-enterprise-xaverius-handover`.

Publication/import is not acknowledgement. Require explicit Sirius acknowledgement and correlated active-session turn evidence before treating the handover as operationally accepted.

## Supersedes

This decision supersedes the Nautilus writer assignment in `XAverius_PROJECT_CONTEXT.md` and any older Defiant/Nautilus routing for this continuation. It does not alter the normative specification or authorize later implementation stages.
