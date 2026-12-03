# Owner authorization: IRIS Surface, epoch and writer admission implementation

**Date:** 2026-12-03  
**Status:** Owner-authorized implementation scope  
**Target:** `X11Libre/xserver:feature/hdr-color-management`

## Authorization

The owner explicitly authorized implementation of the planned IRIS Surface and
epoch architecture, including DRI2 Image Description association and DRI2/DRI3
direct-writer admission, after a fresh review of the current
`X11Libre/iris-proto:dev/spec/irisproto.md` and the durable decisions listed
below.

This supersedes the earlier "implementation not authorized" gates for this
specific internal Surface/epoch/admission work.

## Required architecture

- IRIS Surface is Window-associated server state, not a core Drawable, Pixmap,
  or Composite backing Pixmap. Composite's existing NameWindowPixmap contract
  remains unchanged.
- Storage state follows the physical backing identity/generation and is
  refcounted across aliases, DRI2 buffers, accepted reads, and retirement.
- Direct-writer state is storage-scoped: AVAILABLE, EXPOSED (sticky),
  PROTECTED, and DRAINING. Admission and direct exports must be serialized.
- Context creation and the logical-screen compositor claim are atomic. A
  Surface subscription requires the effective Composite manual-redirection
  owner; IRIS must not create or alter Composite redirection.
- Surface generations are immutable. Old accepted/acquired work retains its
  storage and metadata references across Window/XID invalidation.
- DRI2 buffer creation explicitly associates the Surface's Image Description
  and compatible Pixel Format; it must not infer color semantics from Window
  Visual or depth/bpp. DRI2 buffer privates retain Surface incarnation and
  epoch until their final refcount drops.
- Epoch transitions invalidate cached DRI2 buffers before new-epoch writes are
  admitted. Old swap-event references retain the old epoch safely.
- DRI3 single- and multi-plane exports and GLX DRI2 draw-role Pixmap exposure
  are gated at their actual handoff boundaries. Read-only GLX use is not
  incorrectly treated as writable exposure.
- Damage is a dirty indication, not a queue-submission boundary. The
  modesetting DRI2 PRIME FrontLeft path requires two-way writer/snapshot
  ordering. A synchronous queue-drain fallback is permitted only for an
  actively PROTECTED backing and only when both involved screens prove the
  required operation. Ordinary DRI2 traffic must not acquire global stalls.
- Unsupported writers/backends remain ineligible; no partial or best-effort
  Surface capability is advertised.

## Wire ABI boundary

This authorization permits implementing the internal state, lifecycle,
ownership, and admission contracts. It does not assign IRIS opcodes, event
numbers, request layouts, enum values, or error numbers. The current IRIS
protocol document still marks those as TBD; do not silently freeze a wire ABI
while implementing internal foundations. Keep protocol request integration
behind that remaining specification boundary.

## Validation

Implementation must include focused lifetime/admission tests and exact-head
build/CI evidence. No Surface path may be advertised as operational until
source-write coverage, FP16 transform support, FD handoff, producer completion,
consumer release, and teardown/quarantine are all proven end-to-end.

## References

- `X11Libre/iris-proto:dev/spec/irisproto.md`, §§3.2.6–3.2.9.7, 3.6,
  4.5, 7 and 8.
- `decisions/2026-12-02--atomic-iris-compositor-context-claim.md`.
- `decisions/2026-12-02--separate-iris-surface-from-composite-pixmap.md`.
- `decisions/2026-12-01--hdr-present-metadata-association-direction.md`.
- `decisions/2026-12-01--hdr-single-crtc-present-v1.md`.
