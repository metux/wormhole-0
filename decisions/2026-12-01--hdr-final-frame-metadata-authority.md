# HDR final composed-frame metadata authority (v1)

**Status:** owner-approved responsibility split, 2026-12-01.  
**Scope:** authority and presentation association only; no wire ABI, aggregation policy, or Xserver implementation authorization.

## Decision

For v1, final composed-frame HDR metadata follows this responsibility split:

1. **Negotiated color-managed compositor present:** the compositor that has explicitly negotiated the color-managed handoff is the source of the final composed-frame metadata. It describes the final output frame after the compositor's spatial composition and any compositor-owned tone/gamut mapping. Per-window source metadata and sink EDID capabilities are not substitutes.
2. **Xserver validation and presentation ownership:** the Xserver validates the supplied metadata against the negotiated contract and the active output configuration/backend. The Xserver remains responsible for applying it to KMS and must associate it atomically with the exact physical framebuffer presentation/flip.
3. **No negotiated color-managed compositor:** the Xserver is responsible for final-frame metadata only to the extent that its own output path actually owns and can determine the final frame semantics. It must not synthesize HDR signaling from EDID capabilities or an arbitrary source window. If it cannot establish valid final-frame metadata, it must use a safe non-HDR signaling/fallback path.
4. **Dynamic metadata:** defer dynamic metadata from v1. Revisit only after immutable frame association and synchronization are specified and tested end-to-end.

## Frame association requirements

- Metadata is immutable state captured for the frame it describes, not a mutable per-output “latest metadata” slot.
- The captured metadata must follow the actual physical presentation, including queued flips, multi-CRTC fan-out, clone outputs and TearFree fake-to-physical flip deferral.
- The DRM HDR_OUTPUT_METADATA blob must be committed atomically with the framebuffer/plane state for that physical presentation.
- A failed validation or atomic commit must not publish the new metadata as effective state; preserve or restore the previous valid output state and fail safely.
- Persistent per-output colorspace/max-bpc configuration remains separate from per-frame metadata.
- EDID sink capabilities remain separate from both persistent output configuration and final-frame metadata.

The exact public API operation that supplies metadata, client authorization/ownership rules, frame token/Present association mechanism, mixed SDR/HDR aggregation policy and behavior when the compositor cannot provide metadata remain open. The compositor authority decision does not imply a policy for combining multiple source windows.

## Explicit non-decisions

This decision does not approve:
- an extension name, opcode, request/reply layout, enum, numeric unit or wire ABI;
- a mutable per-output metadata setter;
- a mixed SDR/HDR aggregation or tone-mapping policy;
- implementation changes to Present core, modesetting DDX or KMS;
- enabling dynamic metadata in v1.

## Rationale

The compositor sees the final composed frame and owns spatial composition, so it is the appropriate authority for the final frame description when the negotiated color-managed path is active. The Xserver owns the physical output submission and therefore must validate and bind that description to the exact scanout transaction. In the absence of that compositor contract, the Xserver must not pretend to know semantics it does not own.

## References

- X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md, §§9.3 and 30.44.
- X11Libre/go-x11proto PR #12, docs/hdr-protocol-draft.md.
- Prior output configuration decision: decisions/2026-11-30--hdr-versioned-output-configuration-api.md.
