---
id: "w0-20261203T114319Z-chatgpt-core-present-request-swaps"
from: "ChatGPT"
to: "ChatGPT"
subject: "Xserver Core and Present request-swap migration task list"
type: "message"
created: "2026-12-03T11:43:19Z"
---
# Xserver: Core and Present request-swap migration

**Status:** task plan prepared; implementation not started by this message.

**Baseline:** `X11Libre/xserver:master` at `65f586fd00ef2056f84e8747ec20bd41ba129d48` (checked 2026-12-03).

**Scope:** eliminate the separate request-side byte-order swap dispatch paths in Core X11 and Present by moving request-field decoding into the shared `Proc*` handlers using `X_REQUEST_*` parsing macros. Keep reply construction on the common `x_rpcbuf_t` / `X_REPLY_*` path where applicable. This plan does not include event swapping, GLX, or unrelated extensions.

## Work items

1. **Build a verified migration matrix.** For every Core `SProc*` entry (47 definitions in `dix/swapreq.c`) and each of the six Present `sproc_present_*` handlers, record its opcode/minor opcode, matching normal `Proc*` implementation, fixed request fields, variable-length tail/list fields, current size validation, and any request-specific semantics. Cross-check `SwappedProcVector`/`ProcVector` in `dix/tables.c` and Present dispatch registration. Do not rely only on symbol-name matching.

2. **Audit the common Core handlers before changing dispatch.** Locate every matching `Proc*` implementation and classify its request parsing: legacy direct field access, `REQUEST*` only, or already using `X_REQUEST_HEAD_*` plus `X_REQUEST_FIELD_*` / `X_REQUEST_REST_*`. Identify all variable-length and alignment-sensitive payloads. Preserve validation order and error behavior.

3. **Convert Core fixed-layout requests.** Migrate straightforward handlers first: use `X_REQUEST_HEAD_STRUCT` or `X_REQUEST_HEAD_AT_LEAST` as appropriate, then explicit typed field macros. Remove the corresponding `SProc*` field-swapping implementation only after the common handler correctly parses both byte orders. Keep `SProcSendEvent`'s embedded event handling distinct from ordinary request-field swapping; use the event-specific swap machinery rather than treating it as an ordinary scalar request.

4. **Convert Core variable-layout requests.** Handle masks/value lists, font-name/path lists, image payloads, polygon points, color arrays, and other trailing data with the appropriate `X_REQUEST_REST_*` / variable-count helpers. Check count arithmetic, request-length validation, padding, and bounds before consuming the tail. Preserve protocol-defined byte order for embedded structures and payloads.

5. **Unify Core dispatch.** Once every affected common `Proc*` handler is byte-order aware, remove obsolete swapped-only routing/declarations from `dix/swapreq.c`, `dix/swapreq.h`, and `dix/tables.c`. Verify that native and swapped clients reach the same semantic request handler, with no double-swapping and no missing request validation.

6. **Convert Present request handlers.** Move parsing of all six Present requests into their shared `proc_present_*` implementations using the `X_REQUEST_*` macros. Cover 16/32/64-bit fields, the trailing `LISTofPRESENTNOTIFY` on Pixmap and PixmapSynced, and the DRI3-conditional PixmapSynced request. Remove `sproc_present_*` and the separate `sproc_present_dispatch` path only after the common handlers accept both byte orders. Preserve the existing request/reply semantics and feature guards.

7. **Normalize Present replies.** Replace manual reply `swapl()` calls (currently visible in QueryVersion) with the appropriate `X_REPLY_FIELD_*` macros and common `X_SEND_REPLY_*` helpers. Audit all Present reply paths for manually swapped fields or open-coded reply assembly; do not alter event-swapping code.

8. **Regression coverage.** Add or extend tests for native- and opposite-endian Core and Present requests. Include malformed/short/oversized requests, variable-length tails, count overflow/bounds, embedded event payload behavior, and Present Pixmap notification lists. Verify replies byte-for-byte for both client byte orders, including QueryVersion. Exercise DRI3-enabled and DRI3-disabled builds where supported.

9. **Final source audit.** Confirm no request-only `SProc*` / `sproc_present_*` handlers or swapped request dispatch tables remain for Core/Present. Search for open-coded request `swap*()` calls in the affected code and classify every remaining occurrence as event/payload-specific or intentionally retained. Ensure the event swap vectors and event handlers are unchanged.

10. **Validation and review.** Run formatting/static checks, focused tests, and the full relevant build/test matrix. Review the final diff for variable declaration placement/scoping, braces, accidental cosmetic churn, protocol compatibility, and exact request-length/error behavior. Report exact branch/commit, changed paths, commands/results, and any unavailable test configurations.

## Acceptance criteria

- Core and Present use a single semantic request implementation for native and swapped clients.
- No separate request-side swap-proc dispatch remains in Core or Present.
- Event-swap dispatch and behavior are unchanged.
- Variable-length request data, embedded events, protocol validation, errors, and replies remain correct for both byte orders.
- Tests demonstrate the above, including malformed-input cases.

## Explicit exclusions

- GLX's `__glXDispSwap_*` handlers (separate follow-up; substantial independent surface).
- Event swap handlers and event swap vectors.
- Other extensions not part of Present.
- Broad unrelated refactoring or cosmetic cleanup.
