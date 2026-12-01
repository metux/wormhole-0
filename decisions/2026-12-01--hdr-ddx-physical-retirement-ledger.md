# HDR DDX physical retirement ledger and per-CRTC scanout state

**Status:** owner-approved implementation architecture, 2026-12-01.  
**Scope:** Xserver modesetting DDX physical pageflip/scanout lifetime only.  
**Implementation target:** `X11Libre/xserver:feature/hdr-color-management`.  
**Normative requirements:** `X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md` §30.84.

## Decision

Implement both:
1. an entity-owned accepted-submission ledger, keyed by DRM stream identity and sequence, with physical event lookup independent of `ms_drm_queue` and `ms_flipdata`; and
2. an entity-owned per-CRTC current-scanout table, updated by physical pageflip completion and synchronous modeset/disable completion.

Retain live DRM CRTC/plane queries as an additional conservative retirement check. The per-CRTC table supplements those queries; it does not replace them.

## Rationale

A generation-scoped logical queue may be aborted or discarded while KMS still owns an accepted nonblocking commit. Physical completion and scanout ownership therefore need an entity-lifetime state owner containing only stable DRM IDs. Current plane occupancy alone is insufficient while an accepted target has not latched. Conversely, a physical event must update current scanout even if the corresponding logical Present callback has already been cancelled.

## Consequences

- Pending physical records contain sequence, DRM stream ID, CRTC ID, old/target FB IDs, accepted state and retirement intent; no Screen/CRTC/flipdata pointers.
- Physical event dispatch resolves the entity by FD and sequence, consumes the physical ledger first, then optionally handles the current-generation logical queue.
- Server-generation reset may discard logical queue entries without discarding accepted physical records.
- Per-CRTC current scanout is seeded/refreshed on attach and synchronous modeset/disable, updated from physical pageflip events, and invalidated on DRM stream replacement.
- Retired FB IDs are scoped to their originating DRM stream. Unknown completion, event loss, or failed plane/CRTC queries must quarantine rather than release.
- Do not retain `gbm_bo` pointers beyond their `gbm_device` lifetime; the DRM FB ID is the retirement ownership boundary.
- Cursor GEM handles remain a separate lifetime path. HDR metadata property-blob lifetime is not included in this decision.

## Validation boundary

This decision authorizes implementation on the HDR integration branch; it is not merge approval. The implementation must be built and unit-tested, then receive VKMS/hardware coverage for pending target protection, late events after logical abort, generation reset, partial multi-CRTC submission, query failure, stream reattachment, TearFree/rotation teardown and cursor teardown. Do not claim completion or merge before those checks.

## Supersedes

This resolves the owner-approval gate recorded in spec §30.90. It does not relax any other requirement in §30.84.
