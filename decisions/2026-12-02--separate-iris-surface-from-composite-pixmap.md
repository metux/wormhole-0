# Decision: separate IRIS Surface from the core Composite backing Pixmap

**Date:** 2026-12-02  
**Status:** Accepted architectural direction  
**Scope:** XLibre HDR / IRIS color-management design

## Decision

Compositor-facing HDR/color-managed content is exposed through a separate IRIS
Surface interface associated with a Window. The existing Composite
`NameWindowPixmap` / `CompositeNameWindowPixmap` contract remains unchanged
and continues to identify an ordinary core Pixmap with its existing depth,
storage, and Drawable semantics.

The IRIS Surface is not a core Drawable or Pixmap. It exposes immutable
content generations describing the actual samples made available to the
compositor. A generation retains the storage and metadata references needed
by consumers that have acquired it. Publishing a newer generation or
invalidating a client-visible identifier must not invalidate an already
acquired generation; internal references and the backend release lifecycle
govern actual reclamation.

Composite remains responsible for ordinary Window hierarchy, redirection,
geometry, stacking, clipping, and Damage. IRIS owns the color-managed Surface
contract and its generation/acquire/release semantics. This does not redefine
or extend the existing Composite wire protocol.

## Rationale

- Do not represent a 64-bpp FP16 allocation as an ordinary core Pixmap or
  silently change the meaning of CompositeNameWindowPixmap.
- Do not force ordinary core drawing, GC, Render, DRI3, or Pixmap depth/BPP
  rules to understand FP16.
- Keep the Window/compositing relationship separate from the actual
  compositor-facing color-managed samples.
- Keep public XID invalidation separate from internal object and GPU-buffer
  lifetime; already accepted/acquired work remains safe through retained
  references.

## Boundaries and unresolved design

This decision approves the architectural separation only. It does **not**
freeze a wire ABI or authorize implementation.

The following remain open and must be designed separately:
- Surface creation and whether it has a client-visible XID/resource;
- compositor claim, authorization, and Composite manual-redirection ownership;
- generation notification, acquisition, supersession, and release requests;
- DMA-BUF descriptor layout, FD limits, and native-fence details;
- transport/client-library capability negotiation and failure semantics;
- resize, disconnect, hotplug, multi-screen/Xinerama, and consumer teardown;
- which source changes publish generations in the initial profile.

The current protocol draft records a provisional two-phase handoff
(BufferReady without FDs, AcquireBuffer with descriptor and producer fence,
ReleaseBuffer with a release fence or explicit NO_USE). These mechanics,
including the candidate exclusive compositor claim and manual-redirection
check, remain proposals rather than approved ABI.

FD transport must follow the owner's existing DRI3/Xtrans connection-FIFO
decision. Do not introduce HDR-specific FD framing or change generic
Xtrans/DIX or legacy DRI3 behavior.

## Consequences

- Keep CompositeNameWindowPixmap's core Pixmap contract intact.
- Model logical content generations separately from physical buffer
  allocations and their GPU synchronization/reuse lifecycle.
- Retain references for every acquired generation until matching release or
  a proven safe quarantine/destruction path.
- Keep all wire fields, opcodes, XID/resource choices, and implementation
  behind a separate review/approval gate.

## Source of truth

- `X11Libre/iris-proto:dev`, `spec/irisproto.md`, section 3.2.6.
- Provisional handoff details are explicitly marked as not wire-frozen there.
