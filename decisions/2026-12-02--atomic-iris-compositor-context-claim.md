# Atomic IRIS Compositor Context Creation and Screen Claim

Date: 2026-12-02

## Decision

Compositor Context creation and acquisition of the compositor claim for its
logical X screen are one atomic operation.

The operation must either:
- allocate and initialize the client-owned Context resource and establish
  exclusive ownership of the logical screen; or
- fail without leaving a Context XID, partial Context state, or screen claim.

Destroying the Context or losing its owning connection releases the screen
claim immediately. Already acquired buffer leases remain independently
referenced and quarantined as needed; they do not prevent a new Context from
claiming the screen. Old leases cannot publish or acquire new content.

## Xinerama intent

A logical Xinerama screen should behave as one large screen from the IRIS
compositor-claim perspective. The intended public model is one Context for
that unified logical screen, not one Context per physical head. RandR Outputs
remain separately addressable output identities.

The exact mapping through Xinerama/PanoramiX internals and underlying
ScreenRec/output objects is deferred for a later implementation-oriented
review. This decision does not prescribe how those internals must be
represented.

## Rationale

Combining resource creation and claim acquisition avoids observable
half-created states and races between independent create/claim requests.
Releasing the claim independently of outstanding leases prevents a dead
compositor's GPU work from blocking compositor replacement while preserving
the safety of buffers still in use.

## Scope and open questions

This decision approves only the atomic create-and-claim lifecycle and the
logical Xinerama behavior described above. It does not freeze:
- request names, opcodes, wire layouts, error codes, or error precedence;
- the complete Context/Surface/Generation/Lease identity proposal;
- the per-Window authorization rule, including Composite manual-redirection
  ownership and automatic redirection;
- exact Xinerama/PanoramiX implementation mapping;
- generation and lease counter exhaustion behavior;
- detailed fence, disconnect, timeout, or backend quarantine policy.

The separate compositor-facing IRIS Surface architecture remains governed by
`2026-12-02--separate-iris-surface-from-composite-pixmap.md`.
