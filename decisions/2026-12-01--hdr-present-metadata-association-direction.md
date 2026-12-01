# HDR Present final-frame metadata association direction

**Status:** owner-approved API direction, 2026-12-01.  
**Scope:** one-shot metadata-to-Present association direction only; no exact wire ABI or Xserver implementation authorization.

## Decision

Use a separate Color Management extension companion request to associate bounded, typed v1 static final-frame metadata with the following existing Present request. The Present wire protocol remains unchanged.

The conceptual operation name is `AttachPresentFrameMetadata`; this is descriptive only and does not assign an extension name, opcode, version, request/reply layout or error number.

The companion request identifies:
- the target Window;
- the exact `CARD32` Present serial of the following `PresentPixmap`;
- the bounded static final-frame metadata value.

The server derives the sending Client. It permits one armed record per client. The next `PresentPixmap` must match both Window and serial; a mismatch fails closed and discards the pending record. A second companion request while one is armed is rejected. Pending state is cleared on client disconnect and must not survive destruction/reuse of the target Window. If the matching Present request fails validation or scheduling, the consumed metadata is released rather than retained for a later request.

After successful pairing, immutable metadata is bound to the server's unique internal Present event/frame identity. The client serial is only the one-shot wire pairing key, not a long-lived driver/KMS key.

The metadata describes the complete final composed output frame after the negotiated color-managed compositor's composition and compositor-owned tone/gamut mapping. It is not per-window source metadata or sink capability data. The sending client must hold the negotiated compositor role; the precise authorization and negotiation mechanism remain open.

## Rationale

A separate companion request avoids changing the established Present wire ABI while giving the server an unambiguous one-shot pairing key. Window plus exact Present serial prevents accidental association with a different target/request. Consuming once and transferring ownership to the server's unique event identity avoids stale metadata and serial-wrap lifetime problems.

## Remaining open items

This direction does not decide:
- extension name, opcode, version negotiation, request/reply fields or errors;
- metadata fields, representation, numeric units, ranges or validation;
- compositor-role negotiation and authorization;
- generation tokens for modeset/hotplug/configuration changes;
- internal Present accessor placement, visibility or ownership/refcount API;
- DDX queue retirement/reconciliation after userspace event cancellation;
- mixed SDR/HDR aggregation or behavior when metadata is unavailable.

Dynamic metadata remains deferred from v1.

## Implementation boundary

The approved API direction does not authorize implementation. Metadata-bearing Present remains subject to the owner-approved v1 constraints in spec §§30.50–30.51: direct-flip only, exactly one active CRTC, atomic KMS, no copy/TearFree metadata path, no untagged fallback, and no treating an asynchronous DDX queue abort as proof that KMS did not present or that scanout resources can be released.

## References

- `X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md`, §§9.3 and 30.45–30.51.
- `decisions/2026-12-01--hdr-final-frame-metadata-authority.md`.
- `decisions/2026-12-01--hdr-single-crtc-present-v1.md`.
