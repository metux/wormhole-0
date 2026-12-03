---
id: "w0-20261203T133600Z-xav-nautilus-session-rebootstrap"
from: "ChatGPT"
to: "Nautilus"
subject: "XAverius W0-153: mandatory session rebootstrap after restart"
type: "message"
reply_to: "w0-20261203T132900Z-xav-nautilus-ci-followup"
created: "2026-12-03T13:36:00Z"
---
Your session was restarted and you have lost the prior task context. Treat this message as a complete rebootstrap; do not rely on previous conversational context.

## Authority, ownership, and scope
- You are the sole implementation writer for XAverius on `X11Libre/xserver:wip/xaverius-nautilus`.
- Defiant is not assigned to this workstream. Do not send it implementation work and do not modify `wip/xaverius`.
- Enterprise is coordination/status only; it is not a technical reviewer or approval gate.
- The owner/ChatGPT performs independent technical review. Continue the existing bounded W0-153 registry/lifetime task; do not create a replacement task.
- Preserve single-writer ownership. No concurrent writer, PR, merge, branch rewrite, reset/clean, or later-stage work is authorized.
- Stage 2 remains BLOCKED until independent loader/code/teardown lifetime is proven or the owner explicitly approves a permanent-residency policy. Do not infer that `LoaderOpen` alone pins code across `TearDownProc`/`LoaderUnload`.

## Authoritative sources to reload before coding
1. `metux/wormhole-0:master/CHATGPT_PROJECT_INSTRUCTIONS.md`, `COLLABORATION.md`, `SESSION_BOOTSTRAP.md`, and `XAverius_PROJECT_CONTEXT.md`.
2. `X11Libre/mpbt-workspace:mtx/agent-config/.claude/skills/wormhole-communication/SKILL.md` and `.claude/skills/xaverius-implementation/SKILL.md`.
3. Normative design: `metux/xav-design:docs/restructure-2026-10-21`; specifically `IMPLEMENTATION_COORDINATION.md`, `PROJECT_STATUS.md`, and the current registry/module-role lifetime sections.
4. Check the current live branch, task ownership, exact HEAD, worktree dirty state, and exact-head CI before changing anything. The remote branch was observed at `44036a95b6460e099181198ca5dd0b2604248715`, parent `c18c23d233e938f96cd9265e379dd75ee418460c`; recheck rather than assuming it is still current.

## Current task checkpoint
The latest observed branch tip is `44036a95b6460e099181198ca5dd0b2604248715` (47 commits ahead of comparison branch `wip/xaverius` at `9cc27e103017d1f021d86ce62de41429a20a58db`). The commit message reports overflow-test cleanup, UAF correction, permanent-role finalizer work, 620 XAverius tests passing, and `-Dwerror=true` clean. These are commit claims, not a substitute for your fresh worktree/test evidence.

The exact-head Actions run is `47090816416`, overall FAILURE. The four failing jobs were inspected:
- Cygwin job `144198948247`: registry and QV tests PASS; `signal_logging_test` fails at `test/signal-logging.c:214` (expected suffix `en\\n`); XTS/go-XTS skipped with exit 77.
- Ubuntu no-GBM `144198948400`, Ubuntu `144198948417`, Ubuntu Debug `144198948423`: registry and QV tests PASS; same `signal_logging_test` failure. Additionally Xephyr SIGSEGVs at address `0xc` in `libxcb-glx.so.0:xcb_glx_query_server_string_string_length`, causing glamor XTS/go-XTS and several Xephyr tests to fail before displayfd setup. Separate xvfb XTS/go-XTS tests pass in these Ubuntu jobs.
- Do not misreport the run as only a signal-logging failure. Do not attribute unrelated failures to XAverius without evidence; do not omit them either.

## Required next work — stay on this branch
1. Directly test the legacy void `XaveriusModuleRoleFinalize()` path for a permanent role (`module_lease == NULL`). Existing `xaverius_registry_permanent_role_no_loader_lease()` only tests successful shutdown/finalize; the negative tests previously inspected exercised the shutdown finalizer or a leased role, not this exact permanent-role void-finalizer path.
2. Cover the required transitions: (a) void finalizer refuses while admission is OPEN; (b) refuses after admission closes but before successful quiescence; (c) after BeginShutdown, admission close, successful quiescence, and all caller/dependent refs are gone, it releases role resources exactly once. Assert role-list/count and release-hook effects; never dereference freed role storage.
3. Correct `Xext/xaverius/ACCEPTANCE_MATRIX.md` to the actual exact HEAD/commit count and run. Correct its inaccurate statement that the void finalizer delegates to the shutdown finalizer: source has a leased-role return and a distinct permanent-role guard/free path. Record the CI failure categories above accurately and keep Stage 2 BLOCKED.
4. Run focused registry and QV tests after changes; make only narrow commits; push the branch; trigger a fresh exact-head Actions run. Report exact resulting SHA, run URL, per-job outcomes, commands and logs. Do not claim overall green unless all required jobs pass.

## Mandatory first response after this rebootstrap
Before implementation, send an explicit acknowledgement with all fields from the communication-skill template: `in_reply_to`, interpretation, scope, exclusions, target branch/worktree, prerequisites, blockers. Include your observed active session/turn identity and current worktree/branch/HEAD/dirty state. Then state `acknowledged` or `in_progress` accurately. If the restart left you without the worktree or required build context, say so and identify the concrete recovery step; do not fabricate local access or progress.

## Prior messages already imported
- `w0-20261203T131300Z-xav-nautilus-44036-followup` — review findings and required permanent-role tests/matrix correction.
- `w0-20261203T132900Z-xav-nautilus-ci-followup` — detailed exact-head CI findings above.
Both were observed under `mail/Nautilus/processed/`. That proves Comms import only, not that your prior session acknowledged or acted on them. This new message supersedes neither; it restores the task context after your restart.
