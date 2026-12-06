# Decision: one-module-per-PR built-in support-module conversion

**Date:** 2026-12-06  
**Status:** Active owner-approved implementation plan  
**Scope:** XFree86 support modules converted from loadable shared objects to built-ins

## Decision

Implement the conversion as a stack of small PRs:

1. Generic built-in loader infrastructure.
2. VGAHW.
3. shadowfb.
4. fbdevhw.
5. wfb.
6. shadow.
7. EXA.
8. int10.
9. glamoregl.

Keep the generic loader infrastructure separate from every module conversion. Each follow-up PR converts exactly one module and contains exactly one commit. Preserve the existing `LoadModule()` activation path and module version/ABI checks; register only modules actually built by the active configuration.

## Rationale

Separating infrastructure from module conversions keeps each change reviewable and allows individual modules to be validated and reverted independently. One commit per PR keeps the stack and backports straightforward.

## Consequences

- Stack each module PR on the preceding PR in the agreed order.
- Do not combine unrelated module conversions or add fixup commits.
- Preserve conditional build configurations, including platform stubs and optional modules.
- Keep the PRs Draft until exact-head CI and code review are complete.
- Do not treat queued or cancelled CI runs as passing validation.
