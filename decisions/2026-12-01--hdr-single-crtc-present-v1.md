# HDR metadata-bearing Present v1: single-active-CRTC gate

**Status:** owner-approved design decision, 2026-12-01.  
**Scope:** v1 eligibility and failure boundary for metadata-bearing Present; no wire ABI or Xserver implementation authorization.

## Decision

For v1, metadata-bearing Present is supported only when the target output configuration has **exactly one active CRTC**.

- If more than one CRTC is active, reject/skip the metadata-bearing Present before submitting any CRTC flip. Do not fan the request out across CRTCs.
- Clone connectors attached to that one CRTC remain eligible, subject to all normal format, modifier, connector-property and atomic-commit checks.
- Extended-desktop configurations with independently active CRTCs are not eligible in v1.
- Recheck the active-CRTC condition at the point where the metadata-bearing flip is committed; a stale earlier eligibility result must not permit multi-CRTC submission after a topology change.

The restriction is deliberately on active CRTCs, not connector count.

## Existing fail-closed Present requirements retained

The single-CRTC gate complements, and does not replace, the other v1 boundaries:

1. Metadata-bearing Present must use the existing eligible direct-flip path. Copy-only and TearFree fake-flip paths are not supported for metadata-bearing Present in v1.
2. If the request is not direct-flip eligible, complete it through Present's existing Skip/Idle lifecycle before any copy or fake-flip work.
3. Metadata-bearing direct flips require atomic KMS so framebuffer/plane state and connector HDR metadata are committed together. Reject the metadata-bearing request when only the legacy non-atomic page-flip path is available.
4. If direct-flip validation or the single-CRTC atomic submission fails, do not fall through to an untagged copy. Release the frame metadata and complete through the safe Skip path, preserving the previous valid output configuration/signaling.
5. Ordinary non-metadata Present, copy and TearFree behavior remains unchanged.

## Rationale

The current modesetting DDX submits separate KMS commits per active CRTC. A later CRTC submission can fail after an earlier one has already been queued; Present's current FALSE-return path can then enter an untagged copy fallback. A single-active-CRTC gate removes this partial fan-out case from v1 without introducing cross-CRTC transaction coordination or ambiguous partial-success/timestamp semantics.

This is a conservative first implementation boundary. Multi-CRTC support can be revisited in a later version with explicit per-CRTC completion, failure and recovery semantics or a proven combined atomic transaction.

## Required tests

- Exactly one active CRTC: metadata-bearing direct atomic flip succeeds and framebuffer plus metadata are committed together.
- More than one active CRTC: request is skipped before any CRTC submission; verify both reference-CRTC orderings and extended-desktop layouts.
- Multiple cloned connectors on one CRTC: allowed only when all connectors accept the same metadata/configuration and the single atomic commit succeeds.
- Topology changes between request validation and submission: the commit-time gate rejects a now-multi-CRTC configuration.
- Direct-flip ineligibility, DDX rejection and atomic commit failure: Skip/Idle/release behavior, no copy fallback and no metadata becoming effective.
- Non-atomic KMS: metadata-bearing Present is rejected.
- TearFree/copy-only requests: skipped before copy or fake-flip registration.
- Ordinary non-metadata Present copy/TearFree regression coverage remains unchanged.

## References

- `X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md`, §§30.47–30.50.
- `decisions/2026-12-01--hdr-final-frame-metadata-authority.md`.

This decision approves the v1 policy only. It does not approve an extension wire layout, driver-facing ABI change, or implementation patch.
