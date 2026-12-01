# HDR output configuration API direction

**Status:** owner-approved design direction, 2026-11-30.  
**Scope:** API ownership and transaction model only; no wire ABI or Xserver implementation authorization.

## Decision

Color-specific output configuration will use typed, versioned requests in the Xlibre Color Management extension. It will not be implemented by writing generic RandR output properties, and clients will not be given raw DRM property IDs as the API.

RandR remains responsible for output identity, geometry and mode timings. It may expose read-only discovered color capabilities and the effective committed color state for observation. Color-specific output configuration is controlled through the versioned Color Management API.

## Conceptual operations

The following names describe operation roles only. They are not approved extension names, opcode assignments or wire layouts.

- **QueryOutputCapabilities** — report color spaces, EOTFs, component depths and other configurations that the complete active output backend can actually use, constrained by sink capabilities.
- **GetOutputConfiguration** — report the requested and successfully committed color configuration, distinguishing committed state from any pending transition.
- **SetOutputConfiguration** — submit a typed per-output configuration transaction for color-specific state such as output colorspace, EOTF and component depth.

Mode timing remains in RandR. The exact request fields, enums, units, versioning, errors, generation handling and authorization model remain open.

## Transaction and compatibility requirements

1. Validate a candidate against the current RandR mode, sink capabilities, active DDX/backend and actual DRM/KMS support.
2. Commit the complete color-specific output state atomically through the owning backend.
3. Publish the new state as committed only after the backend commit succeeds.
4. On validation, TEST_ONLY or commit failure, retain the previous valid output configuration; never report success after an ignored backend failure.
5. Hotplug, mode changes, VT transitions and backend reset must invalidate or revalidate affected state and preserve a working SDR fallback.
6. Unsupported configurations must fail explicitly. The absence of this extension or backend support must leave legacy RandR and SDR behavior unchanged.

The exact atomic commit mechanism and whether the protocol exposes an explicit test-only operation remain open.

## Keep frame metadata separate

Three different kinds of information must not be conflated:

1. **Sink capabilities** discovered from EDID.
2. **Persistent selected output configuration** controlled by the operations above.
3. **Final composed-frame HDR metadata** associated with one actual physical presentation.

Final-frame metadata is not part of persistent output configuration. Do not expose a mutable per-output “current frame metadata” setter. Do not copy EDID static metadata or a source window's metadata into the final-frame KMS property.

The authority allowed to supply final composed-frame metadata, mixed SDR/HDR aggregation policy, and exact association with Present/physical flips (including multi-CRTC, clone and TearFree cases) remain separate owner decisions.

## XTS consequences

Once the wire ABI is approved, the Go XTS suite should cover:

- output capability discovery and byte-order correctness;
- valid and invalid configuration requests;
- unsupported sink/backend combinations;
- failed atomic commit preserving the previous committed state;
- readback distinguishing requested, pending and committed state;
- hotplug/mode-change revalidation and SDR fallback.

As already decided for HDR XTS, these tests compile in ordinary CI but execute only with `XTS_HDR=1`. When explicitly enabled, missing HDR support is a failure, not a skip.

## References

- `X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md`, especially sections 9.2, 9.3 and 22.
- `X11Libre/go-x11proto` PR #12, `docs/hdr-protocol-draft.md`, section 7.

This decision selects the API direction only. It does not freeze extension naming, versioning, wire structures, request semantics, final-frame metadata authority, or authorize Xserver implementation.
