# X11Libre HDR and Color Management — Design Specification

**Status:** Working design draft with owner-approved architecture decisions (2026-11-26); not a frozen wire ABI / not implementation authorization  
**Scope:** X11Libre X server HDR and color management  
**Primary implementation target:** `X11Libre/xserver:master`  
**Design authority:** owner decisions plus this document once explicitly approved  
**Related context:** `X11LIBRE_HDR_PROJECT_CONTEXT.md`  
**Related tracker:** `X11Libre/mpbt-workspace:mtx/agent-config/.starfleet-ai/dashboard/topics/xlibre/hdr-display-support.md`

> This document is intentionally a living design draft. Items marked **OPEN** require technical investigation or an explicit owner decision. Proposals must not silently become normative requirements.

## 1. Purpose

Define an API-agnostic X server color-management architecture that supports SDR, wide-gamut SDR and HDR content while preserving existing X11 compatibility.

The central architectural direction is:

**The X server performs per-window source-to-working-space color transformation before exposing window contents to an external compositor. The compositor receives already transformed window buffers and remains responsible for spatial composition.**

The X server does not replace the compositor. It owns source color semantics and source-buffer transformation; the compositor owns window placement, clipping, stacking, effects and composition. Output-specific encoding and signaling remain a distinct final-output responsibility.

This direction is referred to below as **server-side pre-compositor transformation**.

## 2. Goals

1. Give each window/drawable an explicit, validated source color description independent of its rendering API.
2. Transform source pixels in the X server, preferably using the existing Glamor GPU infrastructure.
3. Expose a stable transformed representation to Composite clients, so a compositor does not need to interpret each source's transfer function or primaries.
4. Preserve correct operation with Composite redirection, Damage, Present, DRI3 and buffer replacement.
5. Keep output capabilities, selected output mode and final-frame HDR signaling separate from source metadata.
6. Preserve legacy SDR behavior and existing 8-bit paths when no conversion is required.
7. Make acceleration optional: correctness must not depend on a particular DRM plane, color pipeline, OpenGL version or Vulkan installation.
8. Define explicit behavior for unsupported metadata, formats, transforms and allocation failures.

## 3. Non-goals

- Replacing an external X11 compositor or moving window composition into the X server.
- Requiring all clients to use DRI3, GLX, Vulkan, or a particular graphics API.
- Requiring a compositor to implement per-window HDR source conversion.
- Treating EDID sink capabilities as metadata describing the frame currently being scanned out.
- Reusing a core X11 protocol opcode or introducing an undocumented private wire convention.
- Making Vulkan headers or Vulkan runtime support mandatory for the X server.
- Raising the global minimum OpenGL profile solely to support HDR.
- Requiring a new core visual class as the first HDR delivery mechanism.

## 4. Terminology

- **Source description:** Color semantics of pixels produced by a client (colorimetry, transfer characteristics and component code range). Physical luminance mapping for relative-light encodings is a separate rendering policy.
- **Source buffer:** Original client-rendered pixmap/buffer. It remains the authoritative destination for client rendering and normal X server drawing.
- **Working space:** Common, explicitly defined color space in which transformed window pixels are exposed to the compositor and can be blended correctly.
- **Transformed buffer:** X-server-managed buffer containing source pixels converted to the working space.
- **Compositor-facing pixmap:** The pixmap/resource exposed through Composite to represent a redirected window's contents. Its relationship to the transformed buffer must be specified without changing unrelated internal drawing semantics.
- **Output description:** Per-output sink capabilities and selected output encoding/bit depth.
- **Output frame metadata:** Metadata describing the final composed frame submitted to a display output, not the sink's capabilities and not an individual source window.

## 5. Architecture

### 5.1 Pipeline

```text
X11 client (any supported rendering API)
        |
        v
Original source pixmap / DRI3 buffer
        |
        | source description + Damage / Present update
        v
X server color-management stage
        |
        | GPU transform (Glamor where available)
        v
X-server-owned transformed window buffer
        |
        | Composite-facing pixmap
        v
External compositor
        |
        | stacking, positioning, clipping, alpha, effects,
        | composition in the agreed working-space semantics
        v
Final composed output frame
        |
        v
X server / DDX / DRM-KMS output configuration and signaling
```

The diagram is conceptual. The exact point at which the transformed storage is attached to the Composite-facing pixmap is **OPEN** and must be validated against Composite resource semantics, Damage, Present and DRI3 lifetimes.

### 5.2 Responsibility split

**X server**
- Owns and validates source descriptions.
- Tracks source-buffer identity, dimensions, format and content updates.
- Converts source pixels into the agreed working space.
- Publishes only transformed window content to a color-managed Composite consumer.
- Coordinates synchronization and lifetime of source and transformed buffers.
- Exposes output capabilities and controls output configuration through the relevant X server/DDX interfaces.

**External compositor**
- Receives transformed window contents in the declared working-space representation.
- Performs spatial composition and window effects.
- Must use blending semantics compatible with that working space; in particular, alpha compositing must not accidentally operate on transfer-encoded values where linear-light blending is required.
- Produces the final composed frame and cooperates with the X server's output-mode contract.

The compositor may still need a small amount of global information about the working space and output contract. It must not need to reconstruct or transform each window from its original client source description.

### 5.3 Working-space policy

A window can span outputs or move between outputs. Therefore, the per-window transformed buffer must not be encoded directly for one particular monitor.

The default architectural direction is a common, linear-light working space with sufficient range and precision for the supported SDR/HDR sources. The final output transform (gamut mapping, tone mapping, output transfer encoding and output metadata) is separate.

**Owner decision (2026-11-26):** the compositor-facing working space is fixed as linear BT.2020 / D65, output-independent, with neutral RGB 1.0 = 203 cd/m². The negotiated compositor handoff is RGBA IEEE-754 binary16 (FP16), linear premultiplied alpha. Capability negotiation, fallback and wire-level lifecycle details remain open; see sections 24–26.

**OPEN — compositor contract:** Determine how the compositor discovers and consumes the working-space definition, and how legacy compositors behave when they do not understand the new contract.

## 6. Source color description and client API

### 6.1 API independence

Source color semantics belong to the drawable/window content, not to DRI3 or a particular rendering API. DRI3 is a useful initial buffer transport/acceleration path, but must not define the color-management protocol.

The API should be a versioned X extension with explicit version and capability negotiation. Do not repurpose core protocol opcodes.

### 6.2 Candidate description fields

A source description will need, at minimum:

- RGB primaries (or a well-defined named color space);
- white point;
- transfer function / encoding;
- transfer-function output light domain (relative-light or absolute display-referred);
- minimum/nominal/maximum luminance semantics where applicable;
- optional static content metadata, with clearly defined interpretation;
- rendering intent / conversion policy where needed.

Potential transfer functions include SDR transfer functions, PQ (ST 2084), HLG and linear. Their output light domains must be defined precisely, and any mapping from relative-light white to physical luminance belongs to rendering policy. PQ and HLG are not interchangeable.

An immutable description object referenced by a window/drawable is preferred over a collection of loosely related mutable properties. If ICC profiles are supported, profile transport, size limits, validation, caching and lifetime need explicit design.

### 6.3 Attachment scope and updates

**OPEN — owner decision:** Determine whether descriptions attach to:
- a window;
- a drawable/pixmap;
- both, with explicit inheritance/override rules; or
- a separate immutable description object bound to a window and optionally overridden for a frame.

A window-level description is convenient for conventional applications but may not describe clients that render different color encodings into the same drawable over time.

Dynamic metadata, if required, must be associated with the corresponding frame/Present transaction or immutable buffer state. It must not race a mutable window property such that metadata for frame N is accidentally applied to frame N+1.

The protocol must define:
- default description for clients that do not opt in;
- inheritance for child windows;
- behavior on reparent, resize, redirect/unredirect and destruction;
- update ordering relative to drawing and Present;
- whether a metadata change invalidates all transformed pixels;
- how clients discover supported descriptions and formats.

### 6.4 Validation and security

The server validates all client-provided values. Reject malformed descriptions, unsupported enum values, invalid ranges, NaN/Inf values, overflow and unreasonable profile sizes. A client may describe its own content; it must not be able to set global output mode, connector state or another client's window metadata.

## 7. Pixel formats and precision

Pixel storage format and colorimetry are separate concepts. A 10:10:10:2 buffer does not, by itself, mean BT.2020 or PQ. Likewise, FP16 does not define a color space.

**Scope distinction / owner decision:** the compositor-facing transformed handoff is negotiated RGBA FP16, as approved in section 24. This does **not** mean ordinary core pixmaps or all client source buffers become FP16. Client source formats remain separately capability-negotiated; existing packed 10:10:10:2 / 30-bit paths may be supported where appropriate. Pixel format and colorimetry remain separate.

The implementation must define alpha representation (straight vs premultiplied), channel order, component range, dithering and quantization. It must preserve alpha semantics while transforming color channels. For premultiplied inputs, conversion must correctly handle un-premultiplication/re-premultiplication or an equivalent mathematically correct operation, including zero-alpha pixels.

## 8. Server-side transform and buffer lifecycle

### 8.1 Source and transformed storage are distinct

The server must not overwrite a client-owned source buffer with transformed pixels. The source buffer remains the target for client rendering, DRI3/Present ownership and normal X server drawing.

Each color-managed redirected window needs server-managed transformed storage. Its dimensions, format and lifetime must track the relevant source content and window lifecycle.

### 8.2 Damage-driven updates

Damage is a candidate trigger for updating only changed regions of the transformed buffer. The implementation must:
- transform every changed source region with correct coordinate mapping;
- account for filter footprints if a transform ever involves resampling;
- preserve unchanged transformed regions;
- handle full invalidation after source-description changes, format changes, resize, buffer replacement or transform-state changes;
- avoid reporting server-generated writes as new source damage and causing feedback loops.

The existing Damage extension and Composite damage tracking must be studied for safe integration. Do not assume that a single Damage callback is sufficient for all source paths.

### 8.3 Present and DRI3

Present may replace the pixmap currently associated with a window. A transformed-buffer implementation must observe every relevant buffer replacement, not merely the first CompositeNameWindowPixmap request.

For every Present update, the server must identify:
- the exact source pixmap/buffer and its generation;
- acquire synchronization (fence or syncobj point);
- update region / valid region semantics;
- when the source becomes safe to read;
- when the transformed result is complete;
- when the compositor may read the transformed buffer;
- when the source and transformed buffers may be reused or released.

The implementation must not modify the source buffer while the client/driver owns it. Explicit synchronization should be used where supported; a correct fallback must exist for supported implicit-sync paths.

### 8.4 Composite-facing pixmap

The current CompositeNameWindowPixmap implementation obtains the current window pixmap through GetWindowPixmap(), references it as a pixmap resource, and optionally invokes the DDX Screen->NameWindowPixmap hook. That DDX hook is not, by itself, an established replacement mechanism for the pixmap returned by the Composite request.

Therefore, the design must not assume that adding a transform to the existing DDX NameWindowPixmap hook is sufficient.

**OPEN — primary integration investigation:** Find a robust way for a Composite client to keep its named pixmap resource while the server updates the transformed contents. Candidate mechanisms to investigate:
1. a stable transformed pixmap object whose storage/content is updated as source buffers change;
2. a Composite-internal per-window transformed-pixmap object exposed by CompositeNameWindowPixmap;
3. a versioned Composite/color-management contract that explicitly advertises transformed-pixmap semantics.

The solution must preserve normal GetWindowPixmap/SetWindowPixmap behavior for internal X server drawing and must not globally redirect drawing into the transformed buffer.

The contract must define behavior for:
- repeated CompositeNameWindowPixmap requests;
- compositor-held pixmap XIDs and references;
- resize / depth / format changes;
- redirect and unredirect;
- window destruction;
- Present flips and copies;
- compositor restart or replacement;
- multiple Composite clients (if supported);
- Damage notification ordering and region semantics.

### 8.5 Direct scanout

A direct-scanout path must not bypass the required source transform. If the X server or DDX submits a window buffer directly to scanout, it must submit a buffer that already satisfies the selected output contract, or the path must be rejected/fall back to a correct composition path.

Output-specific transforms may not be cached as a single per-window transform when a window spans multiple outputs. The distinction between common-space source transform and final per-output transform must remain explicit.

## 9. Output, RandR and DRM/KMS contract

Source descriptions and output descriptions are separate.

### 9.1 Sink capabilities

Read sink capabilities from EDID, including relevant CTA-861 colorimetry and HDR static metadata blocks. Existing parsing in `xf86DoInterpretHDRMetadata()` is present on master but, at the verified checkpoint, had no production call site. Integrate it safely only after validating that a complete non-NULL EDID monitor object exists.

Malformed/short EDID and missing CTA blocks must be ordinary negative test cases, not crash conditions.

### 9.2 Output mode selection

Output colorspace, bit depth and HDR enablement are selected per output only when both sink and DRM driver support the requested mode. RandR must expose the appropriate capability/configuration model and handle hotplug, mode changes and rollback.

**Owner-approved API direction (2026-11-30):** color-specific output configuration uses typed, versioned requests in the Xlibre Color Management extension. Do not use generic RandR output-property writes or expose raw DRM property IDs. RandR remains responsible for output identity, geometry and mode timings; it may expose read-only discovered capabilities and effective committed color state. The conceptual operations are capability query, configuration readback and typed configuration transaction; these are descriptive roles, not wire names or ABI. The backend validates and commits the complete color-specific state atomically, publishing it as committed only after success and retaining the previous valid state on failure. Exact fields, enums, units, versioning, errors, authorization and transaction-generation semantics remain open. See decisions/2026-11-30--hdr-versioned-output-configuration-api.md.

### 9.3 Final-frame metadata

DRM/KMS `HDR_OUTPUT_METADATA` describes the frame being sent to the output. It is not a copy of the sink's EDID capability metadata and is not the metadata of an arbitrary source window.

The output path must derive final-frame signaling from the actual composed output (including any tone mapping / gamut mapping and applicable static metadata policy). The exact policy for mixed SDR/HDR windows and multiple source metadata values remains **OPEN**.

**Owner decision (2026-12-01): final-frame metadata authority and v1 scope.** When a compositor has explicitly negotiated the color-managed handoff, it supplies metadata describing the final composed frame. The Xserver validates that metadata and owns applying it to KMS, atomically associating it with the exact physical framebuffer presentation/flip. Without a negotiated color-managed compositor, the Xserver supplies final-frame metadata only when its own output path owns and can determine the final frame semantics; it must not infer frame metadata from EDID capabilities or an arbitrary source window, and must fall back to safe non-HDR signaling when it cannot establish valid metadata. Dynamic metadata is deferred from v1. The mixed SDR/HDR aggregation policy remains open. See decision record decisions/2026-12-01--hdr-final-frame-metadata-authority.md.

DRM color-pipeline, plane and hardware LUT features may be used as optimizations. They are not correctness prerequisites.

## 10. Compositor compatibility and fallback

A compositor that supports the new contract receives transformed buffers and consumes the declared working space.

A legacy compositor that does not understand the contract must not silently receive values whose interpretation differs from its existing assumptions. The server needs explicit capability negotiation and a defined fallback.

**OPEN — owner decision:** Choose the compatibility strategy:
- keep legacy Composite behavior unless the compositor opts in to a versioned color-managed mode;
- expose a new Composite/color-management capability and separate request;
- or another explicit negotiation mechanism.

The default must preserve existing SDR behavior. A partial transform path must never silently transform only some rendering operations while leaving others in an incompatible encoding.

If a transform cannot be completed, the server must not publish stale or partially updated pixels as if they were valid. Define whether the affected window falls back to a legacy SDR interpretation, retains its last valid transformed frame, or reports an error / disables color management. The policy must avoid undefined mixed semantics.

## 11. Rendering coverage

A complete implementation must account for all ways pixels can reach a window's source buffer, including:
- core X drawing operations;
- Render/compositing operations;
- XRender glyph/text paths;
- GLX and DRI3 client rendering;
- Present copy and flip paths;
- SHM and other image upload paths;
- driver-specific pixmap import/export paths.

A Damage-based transform stage may centralize update detection, but it does not remove the need to verify that all rendering paths generate correct Damage and that the source buffer is readable with the required synchronization.

No implementation may claim full color management while only selected Glamor operations are transformed.

## 12. Failure handling and compatibility invariants

1. No HDR capability or no color-management opt-in: existing SDR behavior remains unchanged.
2. Unsupported source description: reject or explicitly fall back according to the negotiated API; never guess silently.
3. Unsupported output mode: retain a valid SDR/output mode and do not send unsupported KMS properties.
4. Allocation or shader failure: do not expose an incomplete transformed buffer.
5. Source buffer replacement: invalidate/rebuild transformed content before notifying the compositor that the new content is ready.
6. Server reset, VT switch, hotplug and output reconfiguration: rebuild or invalidate derived buffers safely.
7. Optional acceleration unavailable: use a correct supported fallback or disable the feature; never require Vulkan or a higher global GL baseline.
8. Legacy 8-bit clients retain their current fast path unless an explicitly negotiated policy requires conversion.

## 13. Testing and acceptance criteria

Tests are required at protocol, DIX/Composite, Damage/Present, Glamor and modesetting layers.

### Protocol and metadata
- version negotiation and capability discovery;
- valid and invalid descriptions;
- unknown transfer functions / primaries;
- NaN/Inf, overflow, invalid luminance ranges and oversized profiles;
- object lifetime, inheritance, destruction and update ordering;
- unauthorized attempts to modify another client's metadata or output state.

### Buffer lifecycle and Composite
- first redirect and first CompositeNameWindowPixmap;
- repeated naming of the same window;
- Damage partial and full updates;
- source-description change invalidation;
- resize, depth/format changes and reparent;
- redirect/unredirect and compositor restart;
- multiple outstanding compositor references;
- source pixmap replacement through Present copy and flip;
- synchronization proving compositor never reads an incomplete transformed buffer;
- no feedback loop from transformed writes into source Damage.

### Pixel correctness
- SDR pass-through and SDR-to-working-space conversion;
- wide-gamut SDR;
- PQ and HLG test vectors once semantics are approved;
- alpha edges, premultiplied alpha, zero-alpha pixels;
- clipping, quantization, dithering and precision;
- mixed SDR/HDR windows and correct linear-light blending;
- no dark-window, halo or color-fringe regressions.

### Output
- no-HDR EDID;
- captured HDR-capable EDIDs;
- malformed and short EDID;
- unsupported/missing DRM properties;
- hotplug, output reconfiguration and rollback;
- multiple outputs and windows spanning outputs;
- correct distinction between EDID sink capabilities and final-frame KMS metadata.

### Compatibility / build matrix
- feature disabled and enabled;
- legacy compositor / no color-managed opt-in;
- SDR-only clients;
- DRI3 and non-DRI3 source paths;
- existing supported GL baseline;
- builds without Vulkan headers or runtime;
- existing 8-bit pass-through regression tests.

Acceptance requires no silent partial coverage: every supported source path must either produce a correctly transformed compositor-facing buffer or be explicitly outside the negotiated feature capability.

## 14. Staged implementation plan

**Stage 0 — read-only EDID capability integration**
- Connect the existing CTA HDR/colorimetry parser to the normal EDID path with NULL/length safety.
- Expose/log read-only sink capabilities.
- No HDR output signaling or rendering behavior changes.
- Add malformed/short/no-HDR EDID integration tests.

**Stage 1 — output capability and mode plumbing**
- Add explicit output capability discovery and RandR configuration model.
- Add guarded DRM Colorspace/max_bpc/HDR metadata plumbing.
- Feature-gate experimental mode selection and provide rollback/SDR fallback.
- Do not yet claim per-window client color management.

**Stage 2 — client source-description API**
- Add a versioned extension and immutable source-description model.
- Define default SDR semantics, validation, object lifetime and capability discovery.
- Define the compositor working-space contract and explicit opt-in/compatibility behavior.

**Stage 3 — transformed-buffer prototype**
- Implement one well-defined source path, initially DRI3/Glamor where practical.
- Prove stable Composite-facing pixmap semantics with Damage and Present.
- Keep source and transformed storage separate.
- Add synchronization and lifecycle regression tests before enabling broadly.

**Stage 4 — complete source-path coverage**
- Cover the supported X drawing, Render, GLX/DRI3, SHM and Present paths.
- Add mixed SDR/HDR and alpha-correct conversion.
- Add non-DRI3 paths or explicitly document capability limitations.

**Stage 5 — output composition and final signaling**
- Define final output tone/gamut mapping and metadata policy.
- Ensure composited and direct-scanout paths obey the same output contract.
- Optimize with hardware color pipeline / planes where available, without making them mandatory.

Stages may be split into independently reviewable patches. Do not revive the stale `wip/hdr-prep` or historical monolithic PoC as the implementation base.

## 15. Open decisions register

| ID | Topic | Current proposal / issue | Required resolution |
|---|---|---|---|
| D-01 | Working space | Common linear-light space; exact primaries/range not selected | Owner decision after technical comparison |
| D-02 | Client pixel formats | Packed 10-bpc first; FP16 later is a candidate | Owner decision |
| D-03 | Source metadata scope | Immutable description object bound to drawable/window; frame metadata for dynamic values | Define attachment, inheritance and Present association |
| D-04 | Transfer functions | SDR, linear, PQ and HLG need explicit semantics | Define relative-light rendering policy, absolute-light semantics and conversion rules |
| D-05 | Composite contract | Compositor sees transformed buffers | Choose opt-in/versioned negotiation and stable pixmap mechanism |
| D-06 | Damage/Present integration | Damage updates plus explicit buffer-generation/sync tracking | Prove complete lifecycle and ordering in current code |
| D-07 | Failure fallback | Never publish stale/partial output as valid | Choose observable API behavior and legacy fallback |
| D-08 | Output API | Owner-approved typed, versioned Color Management requests; RandR remains mode/geometry plus read-only capability/effective-state visibility | Define exact fields, enums, units, versioning, errors, authorization and transaction generations |
| D-09 | Mixed-content output metadata | Must describe final composed frame | Define metadata aggregation / output policy |
| D-10 | ICC support | Possible immutable profile object | Decide whether required for first version or deferred |
| D-11 | Dynamic HDR metadata | Deferred from v1 by owner decision; static final-frame metadata only in v1 | Revisit only after immutable frame association and end-to-end synchronization are specified and tested |
| D-12 | Direct scanout | Must not bypass source transform | Define transformed-buffer scanout eligibility and fallback |

## 16. Current code investigation notes (2026-11-26)

Verified against `X11Libre/xserver:master` at `8f47e0e2dd7a9f2dec43acffb2cf0f80b68e5b8e`:

- `Xext/composite/compext.c`, `SingleCompositeNameWindowPixmap()`: obtains the current window pixmap using `GetWindowPixmap()`, registers a pixmap resource and optionally calls `Screen->NameWindowPixmap()`. The existing DDX hook is not demonstrated to replace the pixmap resource returned by the Composite request.
- `Xext/present/present.c`: `present_set_tree_pixmap()` changes window pixmap associations via `SetWindowPixmap()` when Present changes the displayed pixmap.
- `Xext/present/present_scmd.c`: after a successful flip, the server updates window/root pixmap associations and reports Damage for the updated window region.
- `Xext/composite/compwindow.c` and `Xext/composite/compalloc.c`: Composite redirection allocates offscreen window pixmaps and changes window pixmap associations. This must remain distinct from any compositor-facing transformed storage.
- `miext/damage/damage.c`: Damage wraps `SetWindowPixmap` and drawing operations. It is a candidate observation point, but the complete callback and lifetime behavior still needs review.
- `Xext/dri3/` and `include/dri3.h`: DRI3 provides pixmap FD import/export, formats/modifiers and syncobj-related hooks; it does not itself define source color semantics.
- `glamor/glamor_egl.c`: Glamor/GBM import/export paths provide a possible GPU-buffer basis. Format/modifier/scanout constraints need to be respected.
- `hw/xfree86/drivers/video/modesetting/present.c`: Present pageflip eligibility depends on driver/format/modifier/scanout capabilities. A transformed buffer may not automatically be eligible for direct scanout.

Relevant source paths:
- `Xext/composite/compext.c`
- `Xext/composite/compwindow.c`
- `Xext/composite/compalloc.c`
- `miext/damage/damage.c`
- `Xext/present/present.c`
- `Xext/present/present_scmd.c`
- `Xext/dri3/dri3_request.c`
- `Xext/dri3/dri3_screen.c`
- `include/dri3.h`
- `glamor/glamor_egl.c`
- `hw/xfree86/drivers/video/modesetting/present.c`

This investigation is a source review only. No Xserver code, build, runtime or test changes were made as part of this draft.

### 16.1 Damage migration and Composite resource identity

A more detailed read of `miext/damage/damage.c` establishes two useful facts:

- `DamageRegister()` records a Damage object both on the window-private list (`pNextWin`) and on the current drawable/pixmap Damage list.
- The `damageSetWindowPixmap()` wrapper removes all Damage objects registered on the window from their previous pixmap list, calls the underlying `SetWindowPixmap()`, then inserts those same Damage objects into the new pixmap's Damage list.

This is specifically designed to keep window-registered Damage objects attached as the window's backing pixmap changes, including Composite redirection and Present/rootless pixmap swaps. Thus a server-owned Damage object registered against the Window is a stronger candidate for source-update tracking than a Damage object registered against a one-time Pixmap pointer.

However, this does **not** solve the compositor-facing pixmap identity problem:

- `SingleCompositeNameWindowPixmap()` increments the current `PixmapRec.refcnt` and stores that exact `PixmapPtr` in the client's pixmap resource.
- A later `SetWindowPixmap()` changes the pixmap associated with the Window; the resource already returned by Composite still references the previously named pixmap object unless an explicit mechanism updates/replaces that resource.
- The server's Damage migration keeps a window-registered Damage object following the Window's current pixmap; it does not automatically retarget a compositor client's already-created named-pixmap resource.

This yields a promising but still unproven prototype direction: keep a server-owned Damage object registered on the Window to observe updates and pixmap swaps, while exposing a separate stable transformed Pixmap object to the compositor and updating its contents. Resize, depth/format changes, compositor re-name behavior and outstanding references still need explicit treatment. The stable-object approach must not be accepted until Composite protocol semantics and real compositor behavior are verified.

Relevant implementation locations:
- `miext/damage/damage.c:getDrawableDamageRef()`
- `miext/damage/damage.c:damageSetWindowPixmap()`
- `miext/damage/damage.c:DamageRegister()`
- `Xext/composite/compext.c:SingleCompositeNameWindowPixmap()`

### 16.2 Composite protocol lifetime and transformed-buffer representation

The Composite protocol documentation adds an important lifecycle constraint: `NameWindowPixmap` returns a reference to the off-screen storage; the window receives a new pixmap when it is mapped or resized, while the old named pixmap remains allocated until the client frees it. A compositor must name the new storage again after those lifecycle events. This matches the Xserver implementation's explicit pixmap reference in `SingleCompositeNameWindowPixmap()`.

Consequences for this design:

1. A transformed compositor-facing buffer must have an explicit generation/lifetime tied to the corresponding redirected-window storage generation.
2. On resize/remap, the server must create/prepare a new transformed generation. The old generation must remain valid while the compositor still holds a reference, then be released safely.
3. The server must not silently mutate an old named pixmap to represent a different window-storage generation or dimensions.
4. The compositor needs an unambiguous notification/update path telling it when to release the old named resource and acquire the new transformed representation. Existing Configure/Map and Damage behavior may help, but the exact ordering must be verified.
5. Present pageflip behavior must be analyzed separately from the Composite map/resize generation rule. A Present pixmap swap is not automatically equivalent to a Composite resize/remap event.

There is also a format/API issue. The legacy CompositeNameWindowPixmap request returns a normal X Pixmap resource representing the window's off-screen storage. A high-precision linear working buffer may require a representation (for example FP16 RGBA) that is not expressible as an ordinary legacy X pixmap with the window's original depth/bpp. Merely returning a different internal PixmapPtr from the existing request risks violating established depth/format expectations and does not provide the compositor with a reliable color-space descriptor.

Therefore, the preferred direction for investigation is a **versioned color-managed Composite handoff** that returns or names a transformed buffer together with:
- an explicit pixel format / DRM fourcc and modifier where applicable;
- dimensions and plane/stride/offset information;
- an immutable working-space identifier/description;
- synchronization primitives or a defined fence protocol;
- a generation identifier and lifetime/release semantics.

This could be implemented as a new X extension or an explicitly negotiated Composite extension revision. The exact transport (X Pixmap resource, DRI3 FD(s), or another server-owned buffer handle) remains **OPEN**. The legacy Composite request and legacy compositor behavior must remain unchanged unless the client explicitly negotiates the color-managed handoff.

Reference: Composite protocol/API documentation states that a new pixmap is created when a window is mapped or resized and that the old pixmap remains allocated until freed. See https://manpages.debian.org/unstable/libxcomposite-dev/XCompositeNameWindowPixmap.3.en.html and the Composite protocol text at https://sources.debian.org/src/xorgproto/2018.4-4/compositeproto.txt.

## 17. References

- X11Libre Xserver source: https://github.com/X11Libre/xserver
- X11Libre HDR/color-management discussion: https://github.com/orgs/X11Libre/discussions/251
- X11Libre misc issue #250: https://github.com/X11Libre/misc/issues/250
- Wayland color-management concepts (reference only): https://wayland.freedesktop.org/docs/book/Color.html
- Linux DRM/KMS documentation: https://docs.kernel.org/gpu/drm-kms.html
- Historical X.Org DeepColor extension discussion: https://groups.google.com/g/xorg-devel/c/JmhOVTpZcs8


### 16.3 EDID length and extension-count safety (2026-11-26 follow-up)

A fresh review of the current EDID entry points found that the Stage 0 integration must first harden the size contract. The existing `xf86ParseEDID()` API is not yet sufficient to make truncated EDID safe:

- `hw/xfree86/ddc/interpret_edid.c:243-268`: `parseEDID()` reads the base EDID fields and extension count before checking that `size >= EDID1_LEN`. It stores the extension count from `(char *)` rather than an unsigned byte, so values above 127 can become negative on platforms with signed `char`.
- `interpret_edid.c:285-291`: `xf86ParseEDID()` rejects NULL/zero inputs but accepts every nonzero size, including buffers shorter than the 128-byte base block.
- `interpret_edid.c:273-274`: the complete-raw-data flag is set for any `size > 128`; it does not verify that the buffer contains all extension blocks claimed by byte 126.
- `interpret_edid.c:465-488`: `cea_for_each_db()` trusts `mon->no_sections` when stepping through `rawData`. The flag proves only that the caller asserted completeness; it does not carry or check the actual allocation length.
- `hw/xfree86/drivers/video/modesetting/drmmode_display.c:3206-3212`: the modesetting path currently calls the legacy `xf86InterpretEDID()` (which receives no size) and sets `MONITOR_EDID_COMPLETE_RAWDATA` whenever the DRM EDID blob is merely longer than 128 bytes. It does not compare the blob length with the extension count in the base block. There is still no production call to `xf86DoInterpretHDRMetadata()`.
- `interpret_edid.c:883-889`: `xf86DoInterpretHDRMetadata(NULL)` is not safe. `cea_for_each_db()` returns early for NULL, but the caller then dereferences `monPtr->hdr` in its return expression.
- `hw/xfree86/ddc/ddc.c:443-457`: the optional `xf86DoEEDID(..., complete=true)` path allocates extension storage from the declared count, does not check `reallocarray()` before using its result, ignores individual extension-read failures, and marks the result complete unconditionally. The normal `xf86DoEDID_DDC2()` wrapper currently passes `complete=false`, so it reads only the base block.

**Stage 0 consequence:** do not simply add `xf86DoInterpretHDRMetadata(mon)` after the current modesetting parse. That would make malformed/truncated blobs a potential out-of-bounds read. First define and test a length-aware parse invariant:

1. Reject a NULL input or any size smaller than `EDID1_LEN` before reading base fields.
2. Read byte 126 as `uint8_t`; compute the number of physically available complete extension blocks from the supplied size without overflow.
3. Never expose an extension count larger than the number of complete blocks actually present. Decide explicitly whether an incomplete EDID is rejected or retained as a base/partial monitor record with extension parsing disabled; do not mark it complete.
4. Ensure every extension walker is bounded by the validated available length/count, not merely by a completeness flag. Audit non-HDR walkers too because they also consume `no_sections` and `rawData`.
5. Make `xf86DoInterpretHDRMetadata()` return false for NULL/incomplete inputs without dereferencing them.
6. In modesetting, pass the DRM blob's actual `length` through the size-aware parser and expose HDR sink capabilities only when all claimed extension blocks are present and validated. Preserve the existing legacy EDID behavior when the feature is not used.
7. For DDC reads, check allocation and every extension-read result before setting the complete flag; partial reads must not masquerade as complete EDID.

Required regression cases now include sizes 0, 1, 127, 128, 129, 255, 256, and 383 bytes; extension count 0, 1, 2 and 255; claimed count greater than available complete blocks; exact full-length buffers; extra trailing bytes; NULL monitor; malformed CTA data-block offsets/lengths; and a valid no-HDR CTA EDID. Tests must prove no extension walker reads outside the supplied buffer (ASan where available).

This is a source-review finding and a Stage 0 design constraint only. No Xserver implementation, branch, build or test was changed or run.


### 16.4 EDID parser call-site inventory and bounded-walker implications (2026-11-26)

A repository-wide code search confirms that `xf86ParseEDID()` currently has no production call site: only its declaration, implementation and the generated API feature marker are found. Existing consumers still use the legacy `xf86InterpretEDID()` / `xf86InterpretEEDID()` entry points:

- `hw/xfree86/drivers/video/modesetting/drmmode_display.c:3206-3212` parses the DRM connector EDID blob without passing its length.
- `hw/xfree86/ddc/ddc.c` uses the legacy entry points for DDC1/DDC2 reads; `xf86DoEDID_DDC2()` delegates to `xf86DoEEDID(..., FALSE)`, so that wrapper does not fetch extension blocks.
- `hw/xfree86/int10/vbe.c` parses the VBE-provided EDID through `xf86InterpretEDID()`.
- Tests call the legacy parser directly with captured EDID arrays.

The length issue is not isolated to the new HDR walker. Existing extension consumers in `interpret_edid.c` include `xf86ForEachDetailedBlock()`, `xf86ForEachVideoBlock()`, and `xf86MonitorFindHDMIBlock()`. The first two iterate `mon->no_sections` and compute extension addresses from `mon->rawData`; the CEA data-block helper used by the HDMI lookup also relies on the shared extension walker. Only `cea_for_each_db()` checks `MONITOR_EDID_COMPLETE_RAWDATA`, and that flag currently has no associated byte-length field.

**Design implication:** a fix that only adds a guard inside `xf86DoInterpretHDRMetadata()` is insufficient. The parser needs a single source of truth for the actual raw-data length / number of complete available extension blocks, and every extension walker must be bounded by it. Possible implementation choices (not selected yet):

- add tail-appended raw-data length / available-extension metadata to `xf86Monitor` and make all walkers use it; or
- normalize `no_sections` to the number of complete, validated extension blocks and preserve the advertised count separately only if a real consumer needs it.

The first choice is more explicit but changes the public structure again; the second may alter the historical meaning of `no_sections`. Audit all consumers before choosing. The legacy one-block entry point must not claim or expose unavailable extensions, while size-aware callers should retain complete valid extensions only after validating their actual byte extent. No production call site should infer completeness from `size > 128` alone.

No Xserver source was modified and no build/test was run. This remains a prerequisite design/code-review finding for Stage 0.


## 18. Visual model and client-visible drawable types (proposal; OPEN)

### 18.1 Do not conflate a Visual with a pixel format

An X11 Visual describes the interpretation and colormap model of a window's core pixel values. It is not a general buffer-format descriptor and does not carry transfer functions, primaries, white point, reference white or luminance range.

The current Xserver `VisualRec` contains a Visual ID, core visual class, RGB masks/offsets and colormap properties. Pixmap storage layout is described separately by `PixmapFormatRec` (depth, bits-per-pixel and scanline padding). Render picture formats are another layer. These existing abstractions must not be collapsed into one HDR-specific type.

### 18.2 Core Visual class decision

**Proposal: do not introduce a new core X11 Visual class for HDR/FP16 in the first version.**

The six core Visual classes (StaticGray, GrayScale, StaticColor, PseudoColor, TrueColor and DirectColor) have established protocol and client-library semantics. An implementation-private class value such as 6 is not a portable X11 Visual class. Existing clients may reject or mis-handle an unknown class, and server-side code often branches explicitly on the established classes.

Instead, an HDR-capable window should normally continue to use a core-compatible Visual class, most commonly TrueColor. The color-management extension may expose additional, versioned per-Visual capabilities/attributes, queried by Visual ID. This is referred to in this draft as an **extended Visual profile**, not a new core Visual class.

Candidate extended-Visual attributes:
- whether the Visual may be used with the color-managed window/buffer path;
- supported or preferred client buffer formats;
- whether a core pixmap representation exists for the selected format;
- alpha presence and alpha representation;
- supported rendering/transport paths (core X, Render, GLX, DRI3 or extension buffer import);
- restrictions such as required extension version or synchronization support.

The extension must not change the meaning of the core Visual class or its RGB masks. Unknown extended attributes must be safely ignorable by older clients.

### 18.3 FP16 and the limits of core pixmaps

RGBA FP16 normally requires 64 bits per pixel. The current core pixmap format model and server code have 32-bpp assumptions in important paths; a new Visual ID alone does not make a 64-bpp core pixmap legal or make core X drawing operations understand floating-point channels.

Therefore:
- packed 10:10:10:2 may be represented through a conventional depth-30 / 32-bpp TrueColor-compatible path where the DDX and server support it;
- client-visible FP16 should initially be represented as an extension-managed buffer/surface format, not by pretending it is an ordinary core depth/bpp pixmap;
- the extension must define how such a buffer is associated with a Window and how GLX/DRI3 or another transport imports/exports it;
- core X drawing requests must not silently write integer pixels into an FP16 buffer. Either define explicit conversion semantics or reject unsupported operations on that surface.

The extension may later add a richer drawable configuration model, but it must not require changing the core Visual class enumeration merely to describe a new storage format.

### 18.4 Window creation and Visual selection

A client may select a Visual ID when creating a window using the existing core CreateWindow request. The extended Visual profile is queried before selection and is immutable for that Visual on that screen.

The selected Visual does not itself select the source color description. After window creation, the client explicitly associates an immutable color-description object with the window (or with an extension-managed buffer/frame where required). This keeps window compatibility, pixel storage and colorimetry independent.

**OPEN:** Determine whether GLX FBConfigs should advertise the extended Visual profile and how a client chooses a Visual/buffer combination when the GLX Visual is only a compatibility shell for an extension-managed FP16 surface.

## 19. Pixel and buffer format model (proposal; OPEN)

A buffer format descriptor must describe storage only. At minimum it contains:
- format identifier, with a stable Xlibre-defined mapping to DRM FourCC where applicable;
- channel order and component data type (UNORM, SNORM, FLOAT, etc.);
- component widths and offsets, including alpha;
- plane count, per-plane offsets, strides and modifiers for imported/exported DMA-BUFs;
- dimensions and any required alignment;
- alpha-channel presence and component format (in the pixel format); alpha mode (straight, premultiplied in encoded/electrical values, or premultiplied in linear/optical values) is separate per-surface/buffer representation metadata;
- synchronization/import/export capabilities.

The format identifier is not a color-space identifier. In particular, FP16 does not imply scRGB, and 10:10:10:2 does not imply BT.2020 or PQ.

Initial candidate format tiers:
1. Existing core-compatible 8-bit formats: unchanged legacy path.
2. Packed 10-bpc RGB (commonly 10:10:10:2 in a 32-bit word): optional client-facing format where existing Xserver/DDX/GLX paths support it.
3. RGBA FP16: extension-managed client buffer format, requiring explicit capability negotiation and buffer transport; not a new core pixmap depth in v1.
4. X-server-owned high-precision transformed buffers: internal format selected by the server, independently of the source buffer format and the Visual.

The extension must not promise a format merely because the DRM driver can scan it out. Import, rendering, sampling, transformation, export and compositor consumption are separate capabilities.

## 20. Color-description object and attachment model (proposal; OPEN)

### 20.1 Immutable description object

The protocol should use an immutable, versioned Color Description resource. A client creates it, receives a resource ID, and may bind it to a window or an extension-managed buffer/frame. Immutability avoids races where a client changes a profile while the server is processing Damage or Present work. A changed description is represented by creating a new object and rebinding it.

The object should identify:
- RGB primaries and white point, or a registered named color space with exactly defined chromaticities;
- transfer function / encoding (at least Linear, sRGB and the explicitly selected HDR transfer functions);
- transfer-function output light domain and explicit component code range;
- minimum, nominal/reference and peak luminance semantics where relevant;
- optional static content/mastering metadata, with field-specific units and validation;
- rendering intent / gamut mapping preference, if supported;
- alpha mode as separate representation metadata, not inferred from the pixel format.

ICC profile support, if added, must be separately versioned and specify maximum profile size, validation, caching, canonical identity and lifetime. It must not be an unbounded arbitrary blob.

### 20.2 Attachment scope

**Proposal for v1:** bind the static source Color Description to a Window. The description characterizes the color values produced for that window, independent of the rendering API.

- A window without an explicit description remains in the legacy/unmanaged color mode until the negotiated color-managed path defines its legacy interpretation.
- Child windows do not silently inherit a parent's explicit description in v1; each window has its own explicit state or the documented legacy default. This avoids accidental propagation across independently rendered child content.
- Reparenting does not change the description.
- Destroying a window releases its binding; the immutable description resource remains alive while referenced by other windows or buffers.
- A description change invalidates the entire transformed content for that window, not merely the next damaged rectangle.

**OPEN:** Decide whether a pixmap/buffer-level override is required in v1 for clients that render differently encoded content into one window. If required, define precedence (frame/buffer override over window default) and make the description immutable for the lifetime of the submitted buffer/frame.

### 20.3 Dynamic metadata

Dynamic per-frame metadata must be attached atomically to the corresponding Present/buffer submission, not updated through a mutable window property. The metadata and buffer generation must travel as one presentation transaction so frame N metadata cannot be applied to frame N+1.

PQ and HLG are distinct transfer functions and require distinct reference/peak luminance definitions. The protocol must not treat one as an alias for the other.

## 21. Color transform and compositor handoff (approved semantics; wire contract open)

### 21.1 Transform semantics

For every window entering the negotiated color-managed compositor path, the X server is responsible for producing the compositor-facing transformed representation. The compositor must not need to inspect or transform each window's original source color description.

The conceptual transform is:

`source encoded samples -> decode transfer function -> source linear RGB -> convert primaries/white point -> common working-space linear RGB -> encode working-buffer representation`

The transform must preserve alpha semantics. Color channels are transformed in linear light. For premultiplied input, the implementation must correctly account for premultiplication (including zero-alpha pixels); it must not apply a nonlinear transfer function directly to premultiplied encoded values.

The compositor-facing contract must specify:
- exact working-space primaries, white point, scale/reference-white convention and numeric range;
- exact buffer format and alpha representation;
- synchronization required before compositor reads;
- generation, replacement, release and resize semantics;
- whether the compositor may sample the buffer directly or must import it through a specified API.

### 21.2 Legacy source content

A color-managed compositor cannot receive a mixture of transformed HDR buffers and untransformed legacy SDR buffers while being told that all buffers share one working-space interpretation.

**Owner-approved legacy interpretation:** windows without explicit color metadata use sRGB/D65 and the session-wide configurable RelativeLightWhiteLuminance policy defined in section 25. When the compositor negotiates the color-managed handoff, the X server transforms legacy windows according to that policy as well. If the policy cannot be applied safely, the server must keep the legacy Composite path rather than silently mixing incompatible representations.

A compositor that has not negotiated the new handoff continues to receive the existing legacy Composite representation unchanged.

### 21.3 Responsibility boundary

The X server performs per-window source-to-working-space conversion. The compositor performs spatial composition, clipping, stacking, effects and alpha blending under the declared working-space semantics. The final output transform (tone mapping, gamut mapping, output transfer encoding and output metadata) remains a separate output responsibility and must be coordinated with the final scanout path.

## 22. Proposed extension surface (conceptual; no wire ABI selected)

A single versioned extension should own color-management semantics and capability negotiation. Names below are descriptive placeholders, not approved protocol names or opcode assignments.

Candidate operations:
- QueryVersion / QueryCapabilities;
- QueryVisualProfiles (extended Visual attributes by screen and Visual ID);
- QueryBufferFormats (format/import/export/render/transform capabilities);
- CreateColorDescription / DestroyColorDescription / QueryColorDescription;
- SetWindowColorDescription / GetWindowColorDescription;
- attach a color description and optional dynamic metadata atomically to a buffer/Present transaction where required;
- negotiate a versioned color-managed Composite handoff.

The extension must define error codes, byte order, bounds, resource ownership, authorization, request ordering, event/error behavior and version negotiation. It must not reuse core opcodes or encode private state through malformed core requests.

The extension should be split internally into independent capability groups so a server can expose source metadata support without claiming FP16 import, and expose FP16 buffer transport without claiming a particular output mode. A capability must only be advertised when the full relevant path is usable.

## 23. Owner decisions required before freezing this part of the design

1. **Visual policy:** accept the proposed extended-Visual profile on top of existing core Visual classes, rather than a new core Visual class?
2. **FP16 scope:** accept extension-managed FP16 buffers in v1, while keeping them outside ordinary core pixmap depth/bpp semantics?
3. **10-bpc staging:** support packed 10:10:10:2 as an optional conventional path where available, without making it the universal HDR format?
4. **Color Description binding:** accept immutable window-level descriptions for v1, with frame/buffer-level dynamic metadata only where required?
5. **Legacy interpretation:** choose the legacy SDR profile used when a compositor negotiates the common working-space handoff but a window has no explicit description?
6. **Working space:** select exact primaries, white point, reference-white convention, numeric range and compositor buffer format?
7. **Transfer-function scope:** select which transfer functions are mandatory in v1 (sRGB/linear/PQ/HLG) and define their luminance semantics?

Unapproved portions of sections 18–23 remain draft. Owner-approved design decisions are recorded in sections 21 and 24–26 and in durable decision files; they do not freeze the wire ABI. No Xserver implementation is authorized by this document.


## 24. Common linear working space (owner-approved design; protocol details open)

### 24.1 Recommended v1 definition

**Owner-approved definition:** one fixed, output-independent, absolute-linear RGB working space for the color-managed Composite handoff:

| Property | Proposed v1 value |
|---|---|
| Working-space primaries | ITU-R BT.2020 / Rec.2020 |
| Red primary | CIE 1931 x=0.708, y=0.292 |
| Green primary | CIE 1931 x=0.170, y=0.797 |
| Blue primary | CIE 1931 x=0.131, y=0.046 |
| White point | CIE D65, x=0.3127, y=0.3290 |
| Transfer function | Linear light (identity between normalized linear values and light) |
| Reference-white scale | R=G=B=1.0 represents D65 white at 203 cd/m² |
| Nominal luminance equation | Y = 0.2627 R + 0.6780 G + 0.0593 B; multiply Y by 203 cd/m² for absolute luminance |
| Compositor handoff format | RGBA IEEE-754 binary16 (FP16), subject to negotiated support |
| Alpha in handoff | Linear, premultiplied |
| Output dependency | None; do not scale or clamp this space according to any connected display |

The space is referred to descriptively as **Xlibre Linear BT.2020 / 203** in this draft. This is a proposed Xlibre working-space profile name, not a standards body registration or wire identifier.

### 24.2 Why this choice

- BT.2020 provides a wide, standardized RGB primary set and D65 white point that align directly with the BT.2100 HDR ecosystem.
- Linear light makes alpha blending and spatial composition well-defined; encoded PQ, HLG or sRGB values must never be blended directly.
- A fixed 203 cd/m² reference scale makes the working values independent of the current output device. It is a canonical scale, not a statement that every display's diffuse/reference white must physically be 203 cd/m².
- 203 cd/m² is used as HDR reference white in common BT.2100 production guidance for a 1 000 cd/m² reference display. ITU-R BT.2408 also documents that operational HDR reference-white levels can vary with nominal peak display luminance. Xlibre deliberately chooses a fixed internal scale instead of inheriting a display-dependent production target; output mapping handles the difference.
- Rec.2020 is preferred over ACEScg for this system compositor contract because BT.2020/D65 is directly aligned with common HDR display signaling. ACEScg remains a valid client/source color space and must be transformable into the working space; it is not the compositor handoff space in v1.

### 24.3 Numeric range and FP16 behavior

The nominal RGB value 1.0 is reference white, **not a maximum**.

- Values above 1.0 are valid and represent highlights above reference white. For example, neutral RGB 4.0 represents 812 cd/m².
- Negative RGB components are valid intermediate values and may be produced by conversion of colors outside the Rec.2020 primary triangle or by color transforms. They must not be clipped merely because they are negative.
- Gamut mapping and clipping are not performed during source-to-working-space conversion. They belong to the later output transform.
- The implementation must not silently clamp working RGB to [0, 1].
- The source-to-working transform must preserve finite values as accurately as the selected buffer precision allows. Non-finite FP inputs (NaN and infinities) must not be allowed to poison compositor blending; the exact sanitization/error policy remains OPEN.
- FP16's finite numeric range is ample for the nominal PQ range when scaled by 203 cd/m² (10 000 cd/m² is approximately 49.26 in working-space units). This does not make FP16 the required client source format; it is the proposed compositor-facing intermediate.

### 24.4 Absolute luminance conversion

All source descriptions converted into this working space must resolve their signal values to a common absolute-light scale before the final RGB matrix conversion.

For relative-light RGB sources:
- decode the source transfer function according to its exact definition, producing normalized linear-light component values relative to source white;
- convert source linear RGB to XYZ using the matrix derived from its declared primaries and white point;
- chromatically adapt to D65 when required by the source's relative-colorimetric semantics;
- apply the active rendering policy's relative-white luminance mapping to convert normalized relative-light values to cd/m²;
- convert to linear BT.2020 and divide by 203 cd/m² to obtain Xlibre Linear BT.2020 / 203 values.

The relative-white luminance mapping is not part of the Image Description. It is supplied by the rendering policy and applies consistently to explicit relative-light RGB descriptions and the implicit legacy sRGB description. The v1 default is 203 cd/m²; lower session-configurable values such as 80 or 100 cd/m² remain possible. It is independent of output peak and must not vary per output.

For PQ/ST 2084, the transfer function provides an absolute luminance interpretation and must be decoded accordingly. Do not apply the relative-white rendering-policy multiplier to PQ or treat PQ code value 1.0 as the working-space reference white.

For absolute-colorimetric XYZ/PCS sources, preserve the explicit absolute scale supplied by the XYZ description; do not apply relative-white policy scaling or an implicit chromatic adaptation.

For HLG, the transfer function alone is insufficient to determine a unique absolute display luminance mapping in all viewing environments. The protocol must define the required HLG system gamma / nominal peak / viewing assumptions before HLG sources can be advertised as fully supported. Until then, a server must not silently treat HLG as PQ or invent a peak-luminance assumption.

### 24.5 Alpha and blending contract

The transformed compositor-facing buffer uses linear-light, premultiplied alpha:
- alpha is linear and remains in [0, 1];
- RGB is multiplied by alpha after color conversion into the working space;
- blending is performed on premultiplied linear RGB and linear alpha;
- the source buffer's alpha mode must be described independently from its pixel format (e.g. straight, premultiplied in encoded/electrical values, or premultiplied in linear/optical values);
- nonlinear transfer decoding must not be applied directly to encoded-premultiplied RGB. The transform must correctly unpremultiply where necessary, decode/convert in the correct domain, then premultiply in linear working space;
- zero-alpha pixels must not leak arbitrary hidden RGB into the transformed result.

The pixel format states whether an alpha channel exists and how it is stored. The alpha mode is independent representation metadata, as demonstrated by the separate color-representation model in Wayland.

### 24.6 Consequences and limits

- Windows spanning multiple outputs receive the same transformed values; no monitor-specific transform is baked into their per-window buffers.
- Moving a window between outputs does not require reinterpreting or regenerating the source-to-working-space transform solely because the output changed. The final output transform may change.
- The compositor can blend transformed windows consistently, but remains responsible for spatial composition, effects and final output composition.
- The output stage maps this common working space to each output's actual color volume, luminance range, transfer function and supported KMS signaling. It may tone-map or gamut-map there.
- A compositor that has not negotiated the color-managed handoff continues to use the unchanged legacy Composite path.

### 24.7 Owner decisions still required

1. Approve or change the BT.2020/D65 primaries and white point.
2. Approve the fixed 203 cd/m² reference-white scale, explicitly independent of output peak.
3. Approve RGBA FP16 as the v1 transformed compositor handoff format, with capability negotiation and a defined fallback when unavailable.
4. Approve linear premultiplied alpha as the compositor-facing contract.
5. Select the chromatic-adaptation method.
6. Define HLG system-gamma / nominal-peak interpretation before advertising HLG support.
7. The relative-light white mapping is owner-approved in section 25: 203 cd/m² by default, session-configurable, shared by explicit and implicit relative-light sources, and not per-output.
8. Define the policy for NaN/infinity values in client-provided floating-point buffers.

Section 24 is a design recommendation, not yet an owner-approved normative ABI. No Xserver implementation is authorized by this section.


## 25. Relative-light source luminance rendering policy (owner-approved design direction)

### 25.1 Separation from source encoding

An Image Description defines the source encoding only: RGB colorimetry (primaries and white-point chromaticity), exact transfer characteristics and their output light domain, and explicit component code range. It does not assign a physical luminance to relative-light white. A parametric relative-light RGB description contains no `reference_white_nits` field or equivalent per-image luminance multiplier.

The rendering stage supplies the mapping from normalized relative-light source values to absolute luminance. This is rendering policy, not an Image Description, Pixel Format or alpha-association property. The same source encoding therefore has the same encoding identity regardless of the current session's chosen relative-white luminance.

### 25.2 Policy scope and default

The active v1 policy is a single session/server-wide `RelativeLightWhiteLuminance` value, expressed in cd/m². It maps neutral relative-light source white (linear source RGB = 1,1,1) to the selected absolute luminance before conversion to the common working-space scale.

**Default: 203 cd/m².** This anchors relative SDR graphics white to the common HDR reference white. Lower values such as 80 cd/m² (conventional sRGB reference viewing) or 100 cd/m² remain configurable alternatives.

The policy applies uniformly to explicit relative-light RGB Image Descriptions, including sRGB and linear RGB, and implicit legacy unmanaged sRGB/D65 sources. There is no per-image or per-output override in v1. A Color Description cannot override this policy because it does not contain a physical relative-white luminance. The policy is independent of monitor peak and output selection, so a window spanning multiple outputs receives identical transformed source values.

Absolute-light source encodings bypass this policy: PQ/ST 2084 is decoded to its defined absolute luminance; absolute-colorimetric XYZ/PCS retains its explicit XYZ scale. Scene-referred HLG remains unavailable until its display-referred rendering assumptions are specified.

### 25.3 Configuration and runtime behavior

The exact configuration interface and validated range remain **OPEN**; candidate sources include an X server configuration option or a session policy exposed through the future color-management extension. The selected value must be finite and positive.

If runtime policy changes are supported, changing `RelativeLightWhiteLuminance` invalidates and regenerates the complete transformed content of every affected relative-light source. The server must publish a new transformed-buffer generation only when its contents are complete and synchronized. A partial mixture of old and new mappings is not valid. Absolute PQ and XYZ sources are not invalidated solely by this policy change.

### 25.4 Owner decisions recorded

The owner approves the following design direction:
1. Keep the common working space as output-independent linear BT.2020 / D65 with 1.0 = 203 cd/m².
2. Use negotiated RGBA FP16 for the transformed compositor handoff, with linear premultiplied alpha; capability negotiation and a defined fallback remain required.
3. Map all relative-light RGB source white through a single session/server-wide rendering policy, defaulting to 203 cd/m² and allowing lower configured values such as 80 or 100 cd/m².
4. Apply the same relative-light policy to explicit relative-light descriptions and implicit legacy sRGB; do not store a physical white luminance in the Image Description.
5. Keep the policy independent of output/monitor. PQ and absolute XYZ/PCS bypass it.

Still open: exact configuration interface/range, chromatic-adaptation method, HLG absolute-luminance assumptions, non-finite floating-point input policy, and the final wire ABI / compositor handoff protocol. These decisions do not authorize Xserver implementation of the complete Surface path.

### 25.5 Reference viewing versus HDR composition

The default above is specifically for the HDR color-managed composition path. The conventional sRGB reference-display viewing condition commonly uses 80 cd/m², while this design defaults relative SDR white to 203 cd/m² when composited in the common HDR working space. The policy allows the session to choose a lower value when desired.

The implicit legacy source profile remains sRGB/D65. Its source encoding is fixed; only the session-wide rendering policy determines the physical luminance assigned to its relative white. Explicit relative-light descriptions use the same policy rather than carrying their own luminance multiplier.


## 26. Chromatic adaptation and source-to-working transform (owner-approved design; wire ABI open)

### 26.1 Recommended chromatic-adaptation method

**Owner-approved v1 decision: use the linear Bradford chromatic adaptation transform (CAT) as the single mandatory method for relative-colorimetric source RGB descriptions whose declared white point differs from D65.** Use full adaptation (degree of adaptation = 1); do not expose CAT selection or degree-of-adaptation as a per-window or per-output tuning knob in v1.

Rationale:
- ICC.1:2022 recommends linear Bradford when there is no specific reason to choose another CAT, citing broad implementation and demonstrated visual performance.
- Different CATs produce different results; fixing one method avoids inconsistent output across server backends, compositors and drivers.
- Bradford is widely deployed in profile-based color management and is therefore a practical interoperability baseline.
- CAT16 is a valid later research/extension candidate, but there is no established requirement in this desktop source-to-common-working-space use case that justifies making it the v1 default or adding a negotiation axis now.

The algorithm is the linear Bradford model described in ICC.1:2022 Annex E (not an implementation-specific approximation). Given normalized source and destination white XYZ vectors Ws and Wd (both with Y=1), and the ICC linear Bradford cone-response matrix B, compute:

`M_CAT = inverse(B) * diag((B*Wd).x/(B*Ws).x, (B*Wd).y/(B*Ws).y, (B*Wd).z/(B*Ws).z) * B`

Apply `M_CAT` to XYZ values after transfer decoding and source RGB-to-XYZ conversion. The destination white is D65. If the source white is already D65, skip adaptation (identity transform). Do not apply a second CAT later in the output path merely because the output has another white point; output adaptation, if any, belongs to the output transform.

### 26.2 Relative versus absolute colorimetric meaning

A white-point chromaticity does not by itself tell us whether the source values should undergo appearance adaptation or preserve absolute measured colorimetry. This distinction must be explicit in the source-description model before the wire ABI is frozen.

**Owner-approved v1 semantic rule:**
- Relative-colorimetric RGB source descriptions use the declared source white point and the fixed full Bradford transform to adapt that white to D65.
- Absolute-colorimetric XYZ data, or a profile transform that already produces absolute colorimetric PCS values, must preserve its declared colorimetry and must not receive an additional implicit CAT.
- The source-description model must explicitly distinguish relative RGB semantics from absolute-colorimetric XYZ / already-adapted PCS data. This distinction must be versioned and must not be inferred from transfer function, primaries, or buffer format alone.

ICC profile ingestion and CMM ownership remain a separate open design question; see section 26.6.

### 26.3 Proposed source-to-working pipeline

For a relative-colorimetric RGB source with a valid Color Description:

1. Interpret the source buffer according to its declared pixel format and alpha mode. Correctly unpremultiply encoded-premultiplied input before nonlinear transfer decoding; handle zero-alpha samples without leaking hidden RGB.
2. Decode the declared transfer function into linear-light source RGB. PQ must resolve to absolute luminance; HLG remains unavailable until its system-gamma / nominal-peak semantics are specified.
3. Convert linear source RGB to normalized source XYZ using the matrix derived from its declared primaries and white point.
4. Apply full linear Bradford adaptation from the source white point to D65, unless the source white is already D65.
5. Convert D65 XYZ to linear BT.2020 RGB.
6. Resolve luminance semantics before scaling into the working space: for relative-light RGB encodings (including sRGB), multiply the normalized linear BT.2020 RGB values by the active session rendering policy's RelativeLightWhiteLuminance, then divide by 203 cd/m². For PQ, the decoded values already represent absolute luminance and bypass that policy; divide their absolute-light values by 203 cd/m². For an absolute-colorimetric XYZ/PCS source, preserve its supplied absolute scale, convert it to the working-space primaries without implicit adaptation, then divide by 203 cd/m². A linear scalar commutes with the CAT and RGB/XYZ matrices, but the implementation must use one defined convention and preserve absolute luminance.
7. Premultiply the resulting linear working RGB by linear alpha and write RGBA FP16. Do not clamp gamut excursions or values above 1.0.

The implementation may combine steps 3–6 into a precomputed 3x3 matrix plus scalar for a given immutable Color Description. Such optimization must be numerically equivalent to the specified order and must not change semantics.

### 26.4 Validation and numerical behavior

- Source and destination white chromaticities must be finite and valid; reject invalid descriptions rather than silently substituting D65.
- The CAT matrix must be finite and invertible. Reject a description if the resulting transform is singular or numerically unusable.
- Identical source and destination white points must produce an identity CAT (within the defined canonical numeric representation).
- Negative XYZ/working RGB components created by adaptation or gamut conversion are valid intermediates; do not clamp them.
- No per-output or per-monitor CAT choice is permitted in the source-to-working transform.
- Relative-white luminance is a rendering-policy scale, not a chromatic adaptation parameter. Changing `RelativeLightWhiteLuminance` must not change the CAT matrix.

### 26.5 Open design questions

1. ~~Approve linear Bradford as the fixed v1 CAT for relative-colorimetric source RGB descriptions?~~ **Approved by owner, 2026-11-26.**
2. ~~Approve full adaptation only (no partial adaptation control in v1)?~~ **Approved by owner, 2026-11-26.**
3. ~~Define the explicit source-description distinction between relative-colorimetric RGB and absolute-colorimetric / already-adapted PCS data?~~ **Approved by owner, 2026-11-26.**
4. ~~Define ICC profile ingestion and CMM ownership so source adaptation occurs exactly once.~~ **Owner decision, 2026-11-26: defer arbitrary ICC profiles and CMM integration beyond v1; use parametric Color Descriptions only.**
5. Define validation tolerances and canonical white-point precision for identity detection and matrix caching.

### 26.6 ICC profile ingestion and CMM ownership (v1 owner decision)

**Owner-approved for v1 (2026-11-26): support parametric Color Descriptions only; defer arbitrary embedded ICC profiles and CMM integration.**

The v1 Color Description model carries explicit, validated source-encoding parameters: RGB primaries, white point, transfer function and its output light domain, explicit component code range, and the relative-versus-absolute colorimetric interpretation. Physical luminance mapping for relative-light values is supplied by rendering policy, not the Color Description. It does not carry an arbitrary ICC profile blob or require a general-purpose CMM.

Rationale:
- Keeps the first source-to-working transform deterministic and bounded.
- Avoids ambiguity over rendering intent, profile connection space (PCS), profile-specific chromatic adaptation and which component owns CMM execution.
- Avoids making a CMM dependency a prerequisite for the first color-managed path.

Future ICC support requires a separate owner decision and design covering one clearly identified CMM, rendering-intent behavior, profile lifetime/cache rules, PCS adopted white/scale and exactly-once adaptation. It must not be added implicitly to v1.

### 26.7 Remaining section-26 work

Validation tolerances and canonical white-point precision for identity detection and matrix caching remain open. HLG remains gated pending system-gamma / nominal-peak semantics; non-finite FP16 input/output policy remains open.

The decisions in sections 26.1, 26.2 and 26.6 are owner-approved design direction, not a frozen wire ABI. They do not authorize Xserver implementation. The extension protocol, validation tolerances, canonical numeric representation and remaining open questions must be resolved before implementation.

## 27. Direct output conversion when no compositor is active (design proposal)

### 27.1 Motivation and separation from the compositor path

When no compositor is active, X11 does not normally expose a separately composited, color-managed buffer for every window. The server and clients update the screen/root presentation surface, and the display engine scans that final desktop image out to one or more outputs.

In this mode, it may be more efficient and architecturally correct to convert the **final desktop image independently for each output** into that monitor's selected output color space, rather than first converting every window into the compositor-facing common working space. This is a separate output path, not a change to the owner-approved compositor handoff.

The two paths have different responsibilities:
- **Compositor active:** transform each source window into the common, output-independent linear BT.2020 / D65 working space (203 cd/m² scale); hand the transformed buffers to the negotiated compositor interface. The compositor performs spatial composition; the output stage then converts the composed result for each output.
- **No compositor:** preserve the normal non-redirected desktop rendering path where possible, then apply an output-specific transform to the final desktop image for each CRTC/output immediately before scanout. The target is that output's selected encoding and color volume, not the common compositor handoff format.

### 27.2 Why conversion must be per output and late

A desktop can span outputs with different primaries, white points, transfer functions, bit depths and luminance capabilities. A window may cross an output boundary, and an output may be cloned or reconfigured. Therefore a single globally transformed root pixmap cannot in general be correct for all outputs.

The conversion must happen after the desktop image has been spatially assembled and be independently selectable per output. Candidate mechanisms, in preference order:
1. **Per-CRTC DRM/KMS color pipeline:** use supported degamma LUT, CTM and gamma LUT (and any future 3D LUT or equivalent blocks) to perform the output transform in hardware. This is attractive because the same source framebuffer can feed multiple CRTCs while each CRTC applies its own transform.
2. **Per-output GPU/shader conversion:** render or copy the relevant desktop region into an output-specific scanout buffer, applying the full output transform. This is needed when the hardware color pipeline cannot express the required transform or lacks sufficient precision/range.
3. **Constrained legacy fallback:** retain the existing untransformed SDR scanout when no correct transform is available. Do not silently claim HDR or color-managed output merely because the monitor advertises HDR capability.

A single shared buffer preconverted for one monitor must not be scanned out unchanged to another monitor requiring a different transform. If outputs are cloned, they may share a transformed buffer only when their effective output transforms are equivalent.

### 27.3 Output transform responsibilities

The per-output transform owns:
- Conversion from the desktop/source working representation into the output's native or selected RGB primaries and white point.
- Output transfer-function encoding (for example sRGB/SDR or PQ when explicitly enabled and supported).
- Output luminance mapping, tone mapping and gamut mapping as required by the output's actual capabilities and selected mode.
- Correct output signaling and metadata through the DRM/KMS path.

Sink EDID capabilities are constraints, not outgoing frame metadata. The server must derive output encoding and HDR metadata from the actual composed frame and selected output mode, not copy the monitor's EDID HDR static metadata verbatim.

Hardware gamma LUT alone is not assumed to implement a complete HDR transform: it may be only a 1D per-channel stage and may not provide the required 3D gamut mapping, tone mapping, precision or range. Capability discovery and an explicit fallback are required.

### 27.4 Important limits and unresolved questions

- This path is not a substitute for per-window color management. Without per-window redirection/buffers, source colors have already been rasterized into the desktop surface. Rich per-window HDR Color Descriptions may require internal redirection/composition or a future rendering contract; do not pretend a final-output transform can recover source semantics that were lost during rasterization.
- Legacy unmanaged SDR can use a defined session-level SDR interpretation and then be mapped at the output stage. The compositor-path RelativeLightWhiteLuminance policy must be reconciled carefully with this direct-output pipeline; it must not be applied twice.
- If the server's screen pixmap is shared by multiple outputs, output-specific shader conversion needs separate per-output targets or an equivalent hardware per-CRTC pipeline.
- Present flips, direct scanout, overlays, hardware cursors and video planes may bypass the primary-plane color pipeline or have separate color properties. Their color behavior must be audited; a correct primary-plane transform does not prove every plane is color-managed.
- RandR gamma controls and calibration semantics must be kept distinct from the full source-to-output color transform. Existing gamma ramps are not automatically a suitable HDR color-management API.
- Output hotplug, mode changes, clone topology and transform updates require atomic/synchronized state changes so a partially updated frame is never shown.

Open design work includes the exact server/driver ownership boundary, KMS property discovery and capability model, transform implementation fallback, multi-output scanout lifecycle, per-plane behavior, direct-scanout policy, and tests. This is a design proposal only; it does not authorize implementation or freeze a protocol/API.


## 28. Driver compatibility and proprietary NVIDIA (owner requirement)

### 28.1 Compatibility is a correctness requirement

**Owner requirement (2026-11-26): future HDR implementation must not break the proprietary NVIDIA Xorg driver.** The proprietary driver is not required to implement HDR. A configuration using that driver must retain a working, predictable legacy X11/SDR path when HDR capabilities are absent.

This is a compatibility requirement, not a promise that every NVIDIA driver release or GPU combination has been tested. The proprietary NVIDIA DDX is external to this repository; its source and binary compatibility must be validated separately on supported target versions before claiming tested compatibility.

### 28.2 Optional capability model

- HDR and color-managed buffer handoff are optional capabilities, never prerequisites for starting the server, initializing a screen, creating a window, using Composite, or presenting ordinary SDR content.
- Discover support at runtime from the actual active DDX, rendering backend, buffer formats and output path. Do not infer it from GPU vendor, PCI ID, EDID claims, presence of a DRM node, or a compile-time feature define alone.
- A DDX/backend that cannot provide a requested capability must report it as unavailable. The extension must expose an explicit capability result and reject unsupported opt-in operations cleanly; it must not partially apply a transform or silently reinterpret pixels.
- Clients/compositors that do not negotiate the new versioned contract retain existing protocol behavior and existing Composite pixmap semantics.
- If the proprietary NVIDIA DDX does not implement the optional server/driver integration, it remains on the existing SDR path. HDR is not advertised as active on that path.

### 28.3 Keep vendor DDXs outside the new mandatory dependency chain

- Do not require the proprietary NVIDIA DDX to implement new callbacks merely to load or run.
- Prefer implementation in private Xserver structures and optional, versioned capability interfaces. Avoid changing existing public driver SDK structures, callback signatures, module ABI contracts or established hook semantics.
- If a new driver-facing hook is unavoidable, design its ABI/versioning and compatibility behavior explicitly before implementation. Do not assume that appending a field is automatically binary-compatible with already-built out-of-tree drivers; inspect the actual SDK/module ABI and reserved-field policy first.
- Keep DRM/libdrm/GBM-specific output work inside the modesetting DDX or another backend that already owns those dependencies. Do not pull these dependencies into generic DIX/core code.
- Do not introduce mandatory Vulkan headers/runtime, a higher global OpenGL baseline, or a new mandatory GPU API for HDR.
- Do not change legacy Composite, DRI3, Present, RandR gamma, pixmap format/depth, or scanout behavior when the feature is not negotiated.

### 28.4 Modesetting findings from current source

The following observations were verified against `X11Libre/xserver:master` at `bb06f6ddca766c41c81494ae228c11e53df59590` (2026-11-26):

- The inspected DRM/KMS implementation is the Xorg `modesetting` DDX under `hw/xfree86/drivers/video/modesetting/`; it is not evidence about the separate proprietary NVIDIA DDX.
- Its CRTC property table currently includes `ACTIVE`, `MODE_ID`, `GAMMA_LUT`, `GAMMA_LUT_SIZE` and `CTM`. No `DEGAMMA_LUT` property handling was found in that CRTC property model.
- CRTC properties are discovered from the actual DRM CRTC with `drmModeObjectGetProperties()`. `use_gamma_lut` is enabled only when a nonzero `GAMMA_LUT_SIZE` is reported; the default policy accepts sizes up to 4096, with the existing `UseGammaLUT` option as an override. Otherwise the legacy `drmModeCrtcSetGamma()` path is used.
- The gamma LUT is a 1D per-channel `drm_color_lut`; CTM is a separate 3x3 DRM color transform. This is not a complete HDR pipeline and does not establish support for PQ encoding, tone mapping, 3D gamut mapping, or final-frame HDR metadata.
- The existing CTM path is gated by gamma-LUT use and property presence. The atomic modeset request inspected here configures CRTC active/mode and primary-plane framebuffer geometry; it does not currently include a full HDR color-pipeline state bundle. Do not treat the current gamma/CTM support as an HDR implementation.
- Present page-flip eligibility checks that the buffer format/modifier is supported by every active CRTC. The current path can flip a full-screen window/framebuffer; a transformed format that is not accepted by all active CRTCs can disable that flip path. This reinforces that format negotiation and output transforms must be optional and preserve the ordinary scanout format.
- Hardware cursors are programmed through separate cursor operations, not through the primary framebuffer's pixel transform. The modesetting Present path also has separate flip eligibility logic and refuses some flips when sprites/overlays are visible. Cursor, overlay and video-plane color behavior therefore needs independent treatment.
- The modesetting DDX has a shared screen pixmap and per-CRTC scanout state; its reverse-PRIME path tracks per-CRTC scanout pixmaps. This is not yet proof that arbitrary output-specific shader buffers can be introduced safely. Multi-CRTC, clone, PRIME and hotplug behavior require dedicated tests.

### 28.5 NVIDIA-specific validation plan

Before enabling HDR by default or changing driver-facing interfaces, validate at least:

1. Proprietary NVIDIA DDX starts the server and supports ordinary SDR clients with the HDR feature compiled in but unnegotiated.
2. Composite redirection/name-pixmap, Damage, Present copy/flip, DRI3 import/export and RandR mode changes retain their legacy behavior.
3. No new driver callback is required; capability discovery reports no HDR support where the DDX/backend cannot provide it.
4. Missing DRM/KMS color properties, unsupported formats/modifiers, unavailable Glamor/GBM and unavailable optional shader features all lead to a clean SDR fallback, not server failure or corrupted output.
5. The same server build still works with the modesetting DDX, with and without optional HDR/KMS properties.
6. Build/package dependency checks confirm that generic Xserver and proprietary-driver loading do not acquire mandatory Vulkan, GBM, or higher OpenGL requirements from the HDR work.

Test on real proprietary NVIDIA driver versions and supported GPU generations. Until that is done, report NVIDIA compatibility as a design constraint and unverified test target, not as a tested fact.

### 28.6 Implementation gate

No HDR path may become mandatory for server startup or legacy rendering. The first implementation must be opt-in, capability-gated, and independently disableable, with a demonstrably unchanged legacy path. Any proposed public driver ABI change requires a separate owner-reviewed compatibility plan. This section records a compatibility requirement; it does not authorize implementation.


### 28.7 Multi-CRTC and plane implications from the source audit

Further inspection of `drmmode_crtc_get_fb_id()`, `drmmode_glamor_handle_new_screen_pixmap()`, `drmmode_crtc_create_planes()` and the modesetting Present implementation establishes:

- The normal modesetting screen pixmap is backed by the shared `front_bo`. A CRTC normally obtains that framebuffer ID and uses its own source origin (`crtc->x`, `crtc->y`); per-CRTC PRIME scanout can instead select a per-CRTC pixmap/target.
- DRM CRTC color properties are attached to a **CRTC**, not independently to each connector. Two cloned connectors driven by the same CRTC therefore share that CRTC's gamma-LUT/CTM state. A distinct transform for each cloned connector cannot be assumed from CRTC properties alone. Connector-level colorspace signaling is a separate concern and is not equivalent to a full per-connector pixel transform.
- Separate CRTCs can in principle apply independent CRTC color state while scanning different regions of a shared framebuffer. The current Xserver code demonstrates per-CRTC CRTC objects and scanout origins, but does not yet demonstrate a complete independently managed per-output HDR pipeline.
- The modesetting driver discovers and selects a primary plane per CRTC. Cursor planes are identified separately and not selected as the primary scanout plane. Hardware cursor content is uploaded and positioned through cursor-specific DRM calls; it is not transformed by the primary framebuffer's color data path.
- Present's format/modifier check iterates all enabled CRTCs and requires the candidate framebuffer format to be supported by each. A future FP16 or other HDR scanout format must not become the mandatory screen-pixmap format, because doing so could disable existing multi-CRTC flips or prevent a screen from initializing on less capable hardware.
- The current gamma-LUT update uses a CRTC property write, while CTM is set separately; the inspected atomic modeset request does not yet bundle a complete color-pipeline state with framebuffer/mode changes. Any future color transform update must define atomicity with mode, connector, plane and framebuffer state rather than relying on these legacy gamma controls.

Consequences for the no-compositor proposal: per-CRTC transforms are a plausible optimization for extended-desktop outputs with distinct CRTCs, but clone mode, connector-specific requirements, direct scanout, cursors and auxiliary planes remain separate cases. The safe fallback remains the existing SDR path.


## 29. ScreenRec ABI boundary and optional private operation tables

### 29.1 Owner direction

**Owner preference (2026-11-26):** if HDR requires new screen/backend operations, do not add fields to `ScreenRec`. Prefer an additional private attachment through the existing DIX `devPrivates` mechanism, with a versioned operations table. This is the preferred design direction, subject to the constraints below.

### 29.2 The three ScreenRec mechanisms are not interchangeable

Current `include/scrnintstr.h` has:
- `void *devPrivate`: the legacy single opaque DDX-private pointer. Do not repurpose it for HDR or overwrite driver-owned contents.
- `PrivateRec *devPrivates`: the DIX-managed private-key store. This is the appropriate existing attachment point for new server-owned screen-private state.
- `DevPrivateSetRec screenSpecificPrivates[PRIVATE_LAST]`: per-screen private allocation bookkeeping for other object types. Do not add a new `DevPrivateType` merely to host HDR screen operations.

Use the existing `PRIVATE_SCREEN` type and `dixRegisterPrivateKey()`, then access the private with `dixLookupPrivate(&pScreen->devPrivates, key)` / `dixSetPrivate()` according to whether the key reserves inline storage or a pointer slot. The DIX layer owns `devPrivates`; never manipulate its layout or allocation directly.

For a new HDR implementation, the preferred shape is a core-owned screen-private record containing:
- an operations-table ABI version and structure size;
- a capability bitset (advertise only operations fully implemented by this screen/backend);
- a copied, immutable operations table for the registered version;
- an opaque backend context pointer, if required;
- explicit registration/teardown state.

The operations table is optional. No registration means no HDR backend operations for that screen. A missing operation or capability must be handled as unsupported and leave the legacy SDR path operational.

### 29.3 ABI and lifetime constraints

- Do not add or reorder any `ScreenRec` fields, including tail fields, for this feature.
- Do not add a value to `DevPrivateType` / `PRIVATE_LAST`: `PRIVATE_LAST` sizes the in-struct `screenSpecificPrivates[]` array, so changing it changes `ScreenRec` size and offsets of following members.
- Do not alter the position, presence, or conditionality of `reserved_for_nvidia_470_and_390`.
- Do not write to the legacy `devPrivate` field or directly change `devPrivates`.
- Keep the private key and private-record lifetime owned by the Xserver core, not by an unloadable DDX module. A DDX must not leave a key object or callback-table storage in module static memory that can become invalid if the module is unloaded/reloaded.
- Copy the registered table into core-owned private storage; validate version, size, mandatory members, and capability/member consistency before publishing it. Do not retain a pointer to a caller's temporary table.
- Define callback-context ownership and teardown. Unregister/disable callbacks before backend teardown; no callback may run after the backend context or DDX code is unloaded.
- Prefer private/internal headers and exports for the first in-tree modesetting implementation. Do not expose a public third-party driver API until its semantics and compatibility contract are stable.
- Adding an exported helper symbol is additive for old modules that do not reference it, but a new external module that calls it requires a server providing that symbol. Decide ABI minor-version policy before publishing such an API.
- Registration/allocation failure disables the optional HDR capability for that screen; it must not fail server startup or damage normal screen operation.

### 29.4 Existing NVIDIA ABI accommodation is especially sensitive

The current Xserver explicitly supports legacy proprietary NVIDIA DDX layout expectations:

- `include/scrnintstr.h` conditionally contains `reserved_for_nvidia_470_and_390` between `NameWindowPixmap` and `totalPixmapSize` under `CONFIG_LEGACY_NVIDIA_PADDING`.
- `meson_options.txt` exposes `legacy_nvidia_padding` (default false). Its description says it adds padding to `ScreenRec` to match an older ABI.
- `include/xf86Module.h` selects Video Driver ABI 28.1 with that option and 28.0 without it.
- `hw/xfree86/loader/loader.c::LoaderGetABIVersion()` has a specific compatibility path: when the padding option is enabled and the module is identified as proprietary NVIDIA, it reports `ABI_NVIDIA_VERSION` 25.2. The comments explain that 470 knows the older `ScreenRec` layout and modern 570 drivers can select the corresponding old/new code path.
- `dix/pixmap.c` initializes the reserved field to NULL. Preserve this behavior.
- The separate `legacy_nvidia_340x` option controls extra old 340x entry points; do not conflate it with the ScreenRec padding option.

These are deliberate compatibility shims, not spare extension slots. HDR must not change their field offset, initialization, compile-time selection, or loader ABI decision logic. Do not "simplify" or remove them as part of HDR work.

### 29.5 Registration timing and private allocation

The current `dixRegisterPrivateKey()` implementation explicitly supports `PRIVATE_SCREEN` keys after screens already exist: its `allocated_early[PRIVATE_SCREEN]` handler walks both regular and GPU screens and fixes up their private allocations. This makes the existing mechanism suitable for optional late registration without changing `ScreenRec` layout. It can still fail on allocation; handle that as a per-screen feature-unavailable result. The `dixRegisterPrivateKey()` API also warns that registration may relocate private storage; any pointer obtained from `dixGetPrivateAddr()` / `dixLookupPrivate()` must not be cached across subsequent private-key registrations. Prefer registering the core key during deterministic server initialization before publishing or retaining per-screen record pointers.

Use a core-owned static key and a core-owned initialization/registration helper. The driver-facing call, if any, should only submit a versioned operations table and backend context to that helper. This avoids module-owned key lifetime and keeps DDX-specific state out of the public `ScreenRec`.

### 29.6 Compatibility and regression test matrix

At minimum, before merging the first implementation:

1. Build with `-Dlegacy_nvidia_padding=false` and `true`; verify the pre-existing Video Driver ABI selection and ScreenRec reserved-field layout remain unchanged in both configurations.
2. With the HDR feature compiled in but not negotiated, run the normal SDR path with modesetting and with the proprietary NVIDIA DDX on real supported driver/GPU combinations. NVIDIA HDR support is not required.
3. Exercise proprietary NVIDIA 470 and a modern dual-ABI driver (e.g. 570) with the padding compatibility configuration where applicable; verify the loader selects the expected ABI path. Do not claim this from a compile-only test.
4. Verify no HDR registration is required for a DDX to initialize, and that absent/unsupported operations are reported as unavailable without changing Composite, Damage, Present, DRI3, RandR, cursor, or scanout behavior.
5. Exercise private-key registration with already-created regular and GPU screens, allocation failure, screen close/re-init across server generations, and backend teardown. Confirm no stale callbacks or private pointers survive.
6. Verify `sizeof(ScreenRec)`, relevant `offsetof(ScreenRec, ...)` values, `PRIVATE_LAST`, and the conditional NVIDIA padding layout are identical to the pre-HDR baseline for each build configuration.
7. Test both no-compositor and compositor paths with the HDR feature absent, unsupported, and negotiated. The unsupported case must be visually and behaviorally equivalent to the legacy SDR path.

This is a design/ABI constraint, not implementation authorization.


## 30. Internal Xserver-Core / DDX / Glamor boundary

### 30.1 Status and design objective

This section records the proposed internal architecture after inspection of Xserver master at `3132e4b7997b525d046e727c1db6656d14b5bc20` (2026-11-26). It is a design proposal, not a frozen internal API, wire ABI, or implementation authorization.

It applies the already-approved constraints:
- no new `ScreenRec` fields and no new `DevPrivateType`;
- a core-owned optional per-screen operation record attached through the existing `PRIVATE_SCREEN` / `devPrivates` mechanism;
- proprietary NVIDIA DDX remains functional on legacy SDR without implementing HDR;
- no mandatory DRM/KMS, GBM, Vulkan or higher OpenGL dependency in generic DIX/core;
- source transforms produce the output-independent linear BT.2020/D65/203 cd/m² FP16 compositor working space already agreed in sections 24–26.

The main separation is:

1. **Xserver core/DIX:** owns policy, per-window source generations, Damage/Present integration, negotiation and lifetime. It calls an optional abstract per-screen provider. It does not issue GL, EGL, GBM or DRM calls.
2. **DDX/backend provider:** registers the optional implementation for one screen. The first in-tree provider may be modesetting only. It reports the capabilities of the complete active path and coordinates allocation/export/synchronization with the rendering backend. An unsupported DDX registers nothing.
3. **Glamor:** performs GPU-side source decoding and color transformation using its existing GL context and shader infrastructure. It knows about GL textures/FBOs and its own GPU resources, but not about DRM connector policy, KMS HDR metadata, or compositor protocol semantics.
4. **Color-managed Composite extension layer:** negotiates the handoff and exposes the backend-produced buffer plus immutable working-space and synchronization information. It must not be conflated with legacy CompositeNameWindowPixmap.

The no-compositor final-output path remains a separate output-side concern (section 27). The source-transform provider described here does not replace per-output conversion.

### 30.2 Why Glamor needs a separate color-buffer object

The current Glamor implementation has a per-screen `glamor_screen_private` attached through its own `PRIVATE_SCREEN` key, and per-pixmap `glamor_pixmap_private` records. Its normal FBO creation path derives the GL internal format from the X pixmap depth through `glamor_format_for_pixmap()`. Its pixmap private also tracks tiled FBO arrays for large pixmaps and EGLImage state used by existing import/export paths.

That model is correct for ordinary X pixmaps, but it is not an appropriate representation for the negotiated RGBA FP16 working buffer:
- RGBA FP16 is not an ordinary core X pixmap depth/bpp contract;
- adding a fake depth or silently changing the format of a Composite named pixmap would violate legacy assumptions;
- the existing DRI3 export callbacks operate on `PixmapPtr` and do not by themselves define the color-managed buffer contract.

**Proposal:** add a Glamor-private opaque color-buffer object, conceptually `GlamorColorBuffer`, owned by the Glamor screen-private state. It contains the GPU storage and any EGL/GBM export representation needed by the selected backend. It is not a `PixmapPtr`, does not alter the X pixmap format table, and is not exposed as an ordinary X drawable.

The first implementation should use a dedicated renderable FP16 target (for example a GL RGBA16F texture/FBO) and an explicit shader path. It must not change the format of the normal screen pixmap or existing X pixmaps. Large dimensions must be handled explicitly: either implement tiled/segmented color buffers and region transforms, or reject dimensions the backend cannot support before advertising the handoff. Do not silently fall back to a lower-precision target.

### 30.3 Optional core-owned per-screen provider

The core should expose a private/internal registration helper backed by the core-owned `PRIVATE_SCREEN` record described in section 29. The key is registered by core code at deterministic initialization time. The provider submits a versioned table and opaque context; core copies and validates the table into core-owned storage.

Conceptual interface shape (names and exact types are illustrative, not ABI):

```c
struct XserverColorBackendOpsV1 {
    uint32_t abi_version;
    uint32_t struct_size;
    uint64_t capabilities;

    enum XserverColorResult (*query_caps)(ScreenPtr,
                                          struct XserverColorCaps *);

    enum XserverColorResult (*alloc_buffer)(ScreenPtr,
                                            const struct XserverColorBufferSpec *,
                                            void **backend_buffer);

    enum XserverColorResult (*transform_region)(ScreenPtr,
                                                PixmapPtr source,
                                                const struct XserverColorDescription *,
                                                RegionPtr source_region,
                                                void *backend_buffer,
                                                const struct XserverColorSync *acquire,
                                                struct XserverColorSync *complete);

    enum XserverColorResult (*export_buffer)(ScreenPtr,
                                             void *backend_buffer,
                                             struct XserverColorBufferExport *);

    void (*release_buffer)(ScreenPtr, void *backend_buffer);
};
```

The actual interface must use Xserver-private headers initially, not a public third-party driver SDK. It must contain no GL/EGL/GBM/DRM types and must not expose Glamor private structures to DIX. The backend buffer and synchronization objects are opaque to core. Any exported handles have explicit ownership, duplication and close rules; no file descriptor or backend handle may be retained after its documented lifetime.

The table is optional. No registration means no color-managed source handoff. Registration validation checks:
- supported ABI version and a `struct_size` large enough for every required member;
- all mandatory callbacks are non-NULL;
- every advertised capability has the callbacks and backend behavior needed to implement it;
- unknown future capability bits are ignored safely;
- registration is rejected atomically on mismatch or allocation failure.

Do not cache addresses into the DIX private allocation across further private-key registrations. Registration and unregistration must be idempotent and tied to the screen lifecycle. Unregister/disable callbacks before Glamor context, GBM device, DDX context, or module code is torn down. Core must never call a stale callback after backend teardown. A provider must not leave its key, table storage, or callback lifetime dependent on unloadable module static storage.

### 30.4 Responsibility split between modesetting and Glamor

**Initial modesetting provider**
- registers only after its rendering context and Glamor initialization have succeeded;
- determines whether the complete source-transform and compositor-export path is available on this screen;
- coordinates backend buffer sharing/export and the synchronization mechanism supported by the actual EGL/GBM/DRM stack;
- does not make HDR mandatory for screen initialization or ordinary scanout;
- unregisters before its rendering/backend resources are destroyed.

**Glamor transform engine**
- exposes private in-tree helpers for creating, transforming, exporting where appropriate, and destroying the opaque color-buffer object;
- uses its existing per-screen context and shader compilation infrastructure;
- samples the current source pixmap without changing its storage format or redirecting normal X drawing into the transformed target;
- decodes the negotiated source Color Description and writes linear, premultiplied RGBA FP16 in the agreed common working space;
- supports partial updates only when source/destination synchronization and buffer-generation rules make them correct;
- has no knowledge of connector-specific output transforms or KMS metadata.

The provider table is the boundary between core and the active screen backend. The Glamor helpers are a separate private boundary between that provider and the GPU rendering implementation. Generic core must not directly call Glamor entry points. Glamor and the modesetting DDX are built and deployed together from the same Xserver codebase as a matched set. Although the Glamor EGL module remains separately loaded, its internal HDR helper interface is a same-build interface, not an independently versioned third-party ABI. The modesetting DDX resolves the required helper symbols through the existing module loader and treats their absence as a broken/mismatched installation, not as a normal optional HDR capability result. Do not add optional-symbol probing or compatibility shims between the paired components. Runtime HDR availability remains optional: if Glamor initializes but FP16, shader, export, synchronization or other hardware/runtime probes fail, the provider simply does not register HDR capability. Generic core still has no mandatory Glamor dependency.

For the first implementation, keep these interfaces private to the in-tree modesetting path. Do not add a mandatory callback to the public DDX SDK. The proprietary NVIDIA DDX does not register the provider and continues through its existing SDR path.

### 30.5 Runtime capability probing; preserve the GL baseline

Current Glamor initialization accepts desktop OpenGL 2.1 or later and GLES 2.0 or later. HDR must not raise that baseline globally. The existence of a GL context, DRI3 support, GBM support, a 10-bit visual, or a particular GPU vendor is not sufficient evidence for FP16 color transformation.

The optional provider must probe the actual active path, including:
- renderable FP16 texture/FBO support for the selected target format, verified by allocating and checking a real framebuffer rather than trusting an extension string alone;
- shader compilation and adequate fragment precision for the v1 transforms (including PQ decode where enabled);
- source texture formats and import paths actually encountered;
- buffer export/shareability in the chosen compositor transport, including exact channel order, component type, plane layout, modifier and dimensions;
- a working synchronization path between source rendering, transform completion, compositor reads and buffer reuse;
- maximum texture/render-target dimensions and any tiling limits.

On GLES implementations where fragment `highp` or required half-float renderability is unavailable, the capability is absent. Do not silently substitute mediump math or normalized 8/10-bit storage. HLG remains unadvertised until its system-gamma and nominal-peak semantics are specified (section 26).

Capability reporting is end-to-end and per screen. For example, FP16 renderability without compositor export and synchronization is not sufficient to advertise a usable color-managed Composite handoff. A separate output-pipeline capability must be queried independently; source transform support does not prove that the output can signal or scan out HDR.

### 30.6 Buffer, generation and synchronization lifecycle

The core owns the logical source and transformed-buffer generations; the backend owns the physical GPU allocation and export resources.

For each redirected window:
1. Track the current source pixmap/backing generation, Color Description generation, and Damage region.
2. Wait until the source generation is safe to read. A Present flip/copy or DRI3 client render must not be assumed complete merely because the X request or Damage notification arrived.
3. Transform the changed region into a destination generation that is not currently being read by the compositor. If the destination is still held by a compositor reference, allocate/use another generation rather than modifying it in place.
4. Publish the new transformed generation only after its completion synchronization point is valid.
5. Keep older generations alive until every compositor reference/release synchronization has completed.
6. Reuse or destroy storage only after both GPU and compositor ownership have ended.

A Damage observer attached to the Window may follow backing-pixmap replacement through the existing Damage window-registration mechanism, but this alone does not retarget a compositor's already named legacy pixmap. The versioned handoff must therefore expose explicit transformed-buffer generations and lifetime/release semantics. Present backing changes, resize, depth/format changes, unredirect, window destruction, compositor restart and Color Description replacement must all create or retire generations deterministically.

The initial implementation should prefer immutable published generations and full-frame transformation until region-update correctness is demonstrated. Partial Damage transforms are an optimization, not a requirement for correctness. Do not publish a buffer with stale pixels, mixed Color Description generations, or incomplete writes.

The synchronization abstraction must be transport-neutral at the core boundary. It may be implemented by a native fence, syncobj point, or another validated mechanism in the backend. The current Glamor XSync integration flushes GL before triggering an X Sync fence; that is not by itself proof of a compositor-visible DMA-BUF fence or end-to-end GPU synchronization. Do not advertise explicit external synchronization until the complete producer/consumer path has been tested. If a supported implicit-sync path is used, its guarantees and limitations must be specified and tested separately.

### 30.7 Negotiation and failure behavior

The compositor-facing protocol must negotiate this contract explicitly and versionedly. It must receive, as one coherent handoff:
- the transformed buffer handle/transport descriptor;
- exact storage format, channel order, component type, dimensions, planes/strides/modifiers where applicable;
- the immutable common working-space identity (linear BT.2020/D65, 203 cd/m² scale);
- linear premultiplied-alpha semantics;
- source/buffer generation identity;
- acquire/release synchronization semantics.

The protocol name, opcode allocation, exact wire structures, transport handle type and multi-client policy remain open. Do not repurpose core opcodes or silently alter legacy CompositeNameWindowPixmap. A compositor that does not negotiate continues to receive the legacy pixmap with its existing semantics.

Negotiation must fail before entering color-managed mode if the backend cannot guarantee that every visible source reaching the compositor is transformed according to the negotiated contract. Once the new contract is active, an individual transform/allocation/synchronization failure must not leak the untransformed source buffer as though it were in the working space. The server must report a protocol/backend error and follow a defined transition back to the legacy path (or terminate that negotiated mode) only after safely quiescing outstanding generations. No partial transform and no silent format substitution.

### 30.8 Scope exclusions and open design gates

This provider is only the **source-to-common-working-space** path. It does not implement:
- output-specific tone mapping, gamut mapping, transfer encoding or DRM/KMS metadata;
- the no-compositor per-CRTC final-output path;
- arbitrary ICC profile ingestion or CMM integration (deferred beyond v1);
- HLG until its luminance semantics are specified;
- a public third-party DDX ABI;
- a new mandatory DRI3 or Vulkan dependency.

Before implementation, the following must be separately reviewed and decided:
1. exact core provider registration API and callback/error semantics;
2. whether the first modesetting provider should own both Glamor transformation and buffer export, or whether buffer transport requires a separate internal DDX sub-interface;
3. exact FP16 external buffer formats/modifiers supported by the compositor transport and modesetting stack;
4. source-buffer access and completion guarantees for GLX/DRI3/Present paths;
5. Composite extension negotiation, generation/release protocol and compositor restart behavior;
6. full-window coverage, maximum dimensions, tiled-buffer strategy and failure transition;
7. tests proving the legacy path is unchanged with no provider, including proprietary NVIDIA DDX testing on real supported hardware.

No Xserver source code has been changed by this design work. This section does not authorize implementation.


### 30.9 Verified modesetting / Glamor module lifecycle

The current modesetting DDX source at the inspected HEAD makes the integration point more concrete: The user confirms that modesetting and the Glamor module are always built and deployed together from the same codebase. Accordingly, the internal HDR helper interface between these paired components is not treated as an independently versioned optional module ABI:

- `hw/xfree86/drivers/video/modesetting/driver.c::load_glamor()` loads `GLAMOR_EGL_MODULE_NAME` with `xf86LoadSubModule()` and resolves the Glamor entry points with `LoaderSymbolFromModule()`. The resulting function pointers are stored in the per-screen `modesettingRec::glamor` sub-structure.
- `try_enable_glamor()` calls the resolved `egl_init2` entry point and marks Glamor enabled only after that initialization succeeds. The existing `glamor_gbm` flag is set from `GLAMOR_EGL_CAP_TEXTURE_GBM_BO`; it is not proof of FP16 FBO renderability, FP16 external export, or end-to-end compositor synchronization.
- The modesetting `CloseScreen()` path unregisters Damage, frees modesetting BOs and may destroy the GBM device before chaining to the wrapped screen CloseScreen. A color provider must therefore quiesce outstanding color-buffer work and unregister its core callbacks **before** those resources are freed and before the Glamor close/cleanup chain runs.
- `FreeScreen()` subsequently releases the per-screen modesetting record. No core callback may retain or dereference that record after provider unregistration.

Consequences for the proposed interface:
1. The modesetting provider owns the core registration and its callback context. Its callbacks call the required internal Glamor HDR helpers through the function pointers resolved from the paired Glamor module.
2. Because modesetting and Glamor are built and deployed together, the HDR helper symbols are required parts of this internal same-build interface whenever the matching Glamor module is loaded. A missing symbol indicates a packaging/build mismatch and should be diagnosed as such; it is not a runtime capability probe and must not be silently treated as a supported older-module variant.
3. This does not make HDR mandatory. The provider registers HDR capabilities only after Glamor initialization and all feature-specific runtime probes succeed. A valid paired build with unsupported FP16, shader precision, export, synchronization or hardware simply runs without HDR.
4. The provider's early `CloseScreen()` teardown must stop new work, wait/release outstanding transform and compositor generations according to the negotiated protocol, unregister the core ops table, destroy its opaque buffers, and only then allow the existing modesetting/GBM/Glamor teardown to proceed.
5. The Glamor module's lifetime must cover every provider callback. The existing paired module-loading/lifetime rules must guarantee this; if they do not, the implementation must add an explicit lifetime guard rather than retain callable pointers past module teardown.

This narrows the proposed first implementation: modesetting owns the optional core provider; Glamor supplies required internal helpers in the matched build. HDR remains a runtime-optional per-screen feature, not a mandatory DDX/server capability.


### 30.10 Proposed ownership of physical color buffers and export

This subsection records a concrete implementation proposal based on the current Xserver master source at `3132e4b7997b525d046e727c1db6656d14b5bc20`. It is not yet an owner-approved API or implementation authorization.

#### Verified current ownership facts

- The modesetting DDX loads `glamoregl` as a separate module and resolves its entry points through `LoaderSymbolFromModule()`. The `glamor` implementation is built as a static library and linked into `libglamoregl.so`; it is not linked directly into `modesetting_drv.so`. The two modules remain a runtime module boundary even though they are built/deployed together.
- Glamor's EGL screen-private state owns the EGL display/context, DRM fd, and (when enabled) GBM device. It also tracks DMA-BUF export and native-fence capabilities.
- After Glamor initialization, modesetting obtains the same GBM device through `glamor_egl_get_gbm_device()` and uses it for modesetting BO allocation. It therefore does not need a second GBM device for the HDR source buffers.
- Existing Glamor DMA-BUF export functions operate on ordinary `PixmapPtr` objects. The legacy single-FD/stride helpers are not a sufficient descriptor for a general multi-plane color-buffer handoff.
- Glamor already has `glamor_egl_flush_fence_fd()`, which creates an EGL native-fence sync, flushes GL, and duplicates the resulting fence FD. It is an existing producer-fence building block, not proof of a complete compositor acquire/release protocol.
- `glamor_egl_syncobj_supported()` probes DRM timeline-syncobj support used by the existing DRI3 path. That probe alone does not establish that the proposed compositor protocol can import, wait on, signal, and release the exact synchronization objects it needs.

#### Recommended responsibility split

1. **DIX/core owns logical state only.** It tracks per-window source descriptions, source/transformed generations, publication state and logical references. It does not own GBM BOs, EGLImages, GL textures, DRM handles or EGL sync objects.
2. **The modesetting provider owns per-screen orchestration.** It registers the optional core provider after Glamor has initialized; verifies that the complete color-buffer/export/synchronization path is usable; delegates physical allocation, GPU transforms, DMA-BUF export and EGL fence operations to Glamor's required same-build internal helpers; and connects those operations to the negotiated Composite handoff. It should not implement a second GBM allocator or duplicate Glamor's EGL resource bookkeeping.
3. **Glamor owns physical color-buffer resources.** A private opaque `GlamorColorBuffer` owns its GBM BO (or equivalent exportable storage), EGLImage, GL texture/FBO and export/synchronization resources. It is separate from `PixmapPtr`, the X pixmap format table and normal window backing storage. Creation, transformation, export, fence import/wait, and destruction all run in the Glamor EGL module using its existing context and GBM device.
4. **The color-managed Composite extension owns protocol transport.** It sends duplicated DMA-BUF plane FDs and producer synchronization to the compositor, receives explicit release information/fences, and correlates them with immutable buffer generations. The protocol is a color-semantics contract, not a redefinition of DRI3. Existing DRI3 FD-passing machinery may be reused as a transport implementation detail, but DRI3 must not become the source of color semantics or a mandatory generic-core dependency.

This split minimizes duplicated resource ownership: Glamor is the only layer that knows how its GL/EGL objects map to exportable storage; modesetting is the only layer that knows which screen/backend instance is active; core only knows abstract buffers and their state transitions.

#### Allocation and export contract

- Allocate the FP16 target as an opaque Glamor color buffer, not by manufacturing a fake X pixmap depth or by changing the screen pixmap format.
- Prefer an exportable GBM BO on Glamor's existing GBM device, with a format/modifier pair that has been proven renderable by the active GL/EGL stack and importable by the compositor. A concrete v1 candidate is `DRM_FORMAT_ABGR16161616F` (the DRM FourCC comment describes little-endian `A:B:G:R` 16-bit floating components, which yields R/G/B/A component order in little-endian memory). It is a candidate mapping for the agreed RGBA FP16 buffer, not an unconditional requirement: verify that the active GL/EGL implementation can render to it, that GBM can allocate it with an exportable modifier, and that the compositor imports it with the same channel/alpha interpretation. Big-endian handling and alternative formats remain open. Do not assume that a GL `RGBA16F` internal format automatically has a matching exportable DRM format.
- The transformed compositor buffer does not inherently need KMS primary-plane scanout capability. Do not require `GBM_BO_USE_SCANOUT` merely because existing screen/front-buffer allocation prefers it. Require rendering and external sharing/export; add scanout usage only if a separately designed direct-scanout optimization needs it.
- The exported descriptor must carry FourCC, modifier, width/height, plane count, and per-plane FD, stride and offset. Even if the first supported format is single-plane, the interface must not encode that assumption as a universal ABI rule.
- Every exported FD has explicit ownership and close rules. Each handoff must provide a descriptor whose FD lifetime is independent of Glamor's internal BO handle and of any other compositor handoff. The compositor must not receive a raw GBM/EGL object or an X `PixmapPtr`.
- Runtime probing must allocate a real target, attach it to the GL render path, verify framebuffer completeness and shader writes, export its planes, and verify that the exact exported descriptor can be imported by the intended consumer path. Extension strings or a successful legacy DRI3 pixmap export are insufficient.

#### Synchronization contract

Use explicit synchronization for the first color-managed handoff. The initial candidate is native-fence FD synchronization where the full producer and consumer paths support it:

1. Glamor completes the transform commands and exports a producer fence FD. The existing `glamor_egl_flush_fence_fd()` is a useful starting point, but its error handling, ownership, and ordering must be integrated into the color-buffer generation API.
2. The compositor waits on the producer fence before sampling the buffer.
3. When the compositor has finished all GPU reads, it returns a release fence FD associated with that exact buffer generation.
4. Glamor imports and waits on the release fence before reusing or overwriting that physical storage. If the EGL implementation cannot import and wait on the consumer fence correctly, that buffer is not reusable until a separately defined safe completion path has completed; a mere CPU-side reference drop is not sufficient.
5. The core retires the logical generation only after compositor release has been received and the backend confirms that reuse/destruction is safe.

The runtime capability test must cover both directions (producer export and consumer-release import/wait), not just the existing native-fence export helper. Check the exact EGL extensions and functions required for the chosen server-side or client-side wait path. DRM syncobj timeline support is a possible alternative/future transport, but the current DRI3 syncobj capability flag must not be reused as proof of this new contract. Do not advertise implicit synchronization unless its guarantees have been independently specified and tested end-to-end.

#### Consequence for the provider API

The illustrative operations table in section 30.3 is not yet complete for this lifecycle. Before freezing it:
- distinguish compositor release/reuse from final backend-buffer destruction;
- make the release callback accept the consumer's release synchronization object (or an equivalent opaque completion token);
- keep export-handle duplication/closure explicit;
- ensure the core can retain a generation while the compositor owns it without retaining EGL/GBM internals;
- define what happens when the compositor disconnects or never returns a release fence (safe retirement/leak bound, timeout policy, and negotiated-mode teardown).

A possible conceptual split is `release_buffer(..., consumer_release_sync)` to return a generation to the backend's reusable pool and `destroy_buffer(...)` to free the physical allocation after all ownership has ended. Exact names, signatures and error semantics remain open.

#### Remaining validation gates

- Verify the exact RGBA FP16 DRM format and modifier combinations on Mesa/i915, Xe, AMDGPU and other intended modesetting stacks; do not infer support from vendor identity.
- Verify export/import and both fence directions with at least one real compositor implementation before advertising the protocol.
- Verify behavior with multiple screens/GPUs and hot-unplug, because Glamor resources and GBM devices are per screen and may have different lifetimes.
- Verify that provider teardown quiesces generations before modesetting releases the borrowed GBM device and before Glamor destroys EGL/GBM state.
- Keep the existing NVIDIA requirement unchanged: no HDR provider is required, and no new mandatory DDX callback or `ScreenRec` field is introduced.

No Xserver source code has been changed. This remains a design proposal; implementation is not authorized by this subsection.


### 30.11 Buffer-generation state machine and compositor synchronization

This subsection defines the proposed v1 lifecycle more precisely. It is a design proposal, not a frozen wire protocol or implementation authorization. The detailed review was performed against Xserver master HEAD `f6df545643f02d04d06ac08f7c81f4da05f7c4cc`; a final cross-check against the subsequently advanced current master HEAD `ee4791f92516141a45b9014aaab7d0eff6afdd3a` confirmed that the relevant Glamor native-fence helper, EGL private state, and modesetting dynamic Glamor-loading/GBM integration are unchanged. A further current-master refresh to `31f845bec4425e1b2048c7763497d752dfe05352` (commit `modesetting: record the probed DRM node before claiming an fb slot`) again confirmed the Glamor fence helper and modesetting integration unchanged. A further current-master refresh to `514357ad2bdb06689f615f87936d60d13cb9a653` (commit `xfree86: pass the active ServerLayout options to configServerFlags()`) again confirmed the Glamor fence helper and modesetting integration unchanged. Use the latest Xserver master HEAD as the implementation baseline and recheck before coding.

#### Two distinct lifetimes

Do not model a window generation and a physical allocation as one state machine:

- A **content generation** identifies one immutable transformed image of one window at one source sequence, dimensions, and Color Description revision. It is identified by a monotonically increasing generation number within a negotiated client/screen epoch.
- A **physical color buffer** is a Glamor-owned allocation that may be reused for a later content generation only after every consumer lease has been safely released. A physical allocation may outlive the content generation that first used it, and a content generation may be retired while its allocation is still waiting for GPU completion.

Core stores logical identifiers, state, references, and source sequence numbers only. Glamor stores the physical allocation and GPU objects. The modesetting provider correlates the two and owns the backend lifecycle. Generation identifiers must never be reused within an epoch; reconnect or renegotiation creates a new epoch so delayed messages cannot release a newer buffer accidentally.

#### Content-generation states

The proposed state progression is:

```text
DIRTY
  -> SOURCE_SNAPSHOTTED
  -> TRANSFORM_QUEUED
  -> TRANSFORM_COMPLETE
  -> EXPORT_READY
  -> PUBLISHED / COMPOSITOR_LEASED
  -> RELEASE_RECEIVED
  -> BACKEND_RELEASE_QUEUED
  -> RETIRED
```

Meaning and rules:

1. **DIRTY** — Damage, Present buffer replacement, resize, or Color Description change has advanced the window's source sequence. Multiple updates may be coalesced.
2. **SOURCE_SNAPSHOTTED** — The server has retained the exact source pixmap/backing generation and immutable Color Description revision for this job. The source object must remain alive until the transform has finished reading it.
3. **TRANSFORM_QUEUED** — Glamor has queued the complete transform into a private destination allocation. The job carries the source producer/acquire synchronization required for the exact source generation. Damage notification alone is not proof that an external DRI3/Present producer has finished writing.
4. **TRANSFORM_COMPLETE** — The destination writes are ordered before a producer native fence. The producer fence is exported only after the transform commands have been flushed. No further writes to this destination are allowed.
5. **EXPORT_READY** — The complete descriptor and independently owned plane FDs are prepared. The descriptor includes FourCC, modifier, dimensions, plane count and per-plane FD/stride/offset. The producer fence FD is associated with this exact generation.
6. **PUBLISHED / COMPOSITOR_LEASED** — The extension has successfully sent the descriptor and producer fence to the negotiated compositor. From this point, assume the compositor may sample the buffer at any time. The server must not modify or recycle it until a matching release arrives. A failed send before publication closes all duplicated handoff FDs and leaves the generation unpublished.
7. **RELEASE_RECEIVED** — The compositor has sent exactly one release for this lease, with a release fence FD that covers all GPU reads it submitted for this generation. The server validates client/epoch/window/generation identity and rejects duplicate, stale, or mismatched releases.
8. **BACKEND_RELEASE_QUEUED** — Glamor has successfully imported the release fence and queued a GPU-side wait in the same serialized context/queue that will perform subsequent writes to the allocation. Later writes in that queue are therefore ordered after the compositor reads. Only now may the allocation return to the reusable pool. This state means safe ordering has been established; it does not claim the GPU has already become idle.
9. **RETIRED** — Core has dropped the logical generation and all its references. The physical allocation may already have been reused for a newer generation or may be destroyed separately.

A generation that is superseded before publication is never sent. Its queued transform must still be completed or safely cancelled before its destination is reused/destroyed. If a newer source sequence appears while an older transform is running, the older result is discarded after backend completion and only the latest source sequence is scheduled. Do not publish an already-obsolete intermediate image merely because its transform finished first.

#### Physical-buffer states

A physical Glamor allocation has its own lifecycle:

```text
ALLOCATED
  -> WRITING
  -> SEALED
  -> EXPORTED
  -> LEASED
  -> RELEASE_FENCE_PENDING
  -> REUSE_ORDERED
  -> WRITING                 (next generation)
```

Alternative terminal path:

```text
RELEASE_FENCE_PENDING
  -> DESTROY_PENDING
  -> GPU_SAFE_TO_DESTROY
  -> DESTROYED
```

- **ALLOCATED:** storage, EGLImage/texture/FBO and export metadata exist, but no generation is being written.
- **WRITING:** one transform owns the allocation exclusively. No compositor lease may exist.
- **SEALED:** transform writes are complete and a producer fence has been exported. The allocation is immutable.
- **EXPORTED:** descriptor FDs are duplicated and ready for one handoff.
- **LEASED:** the compositor has received the handoff; the allocation is immutable and unavailable to the pool.
- **RELEASE_FENCE_PENDING:** release was received but not yet imported/ordered by Glamor. It is still unavailable.
- **REUSE_ORDERED:** Glamor has queued the release wait in the same ordered GPU context. A subsequent write may be queued behind that wait; no CPU-side busy wait is required for normal reuse.
- **DESTROY_PENDING:** no new generation may use this allocation. Destruction waits for any submitted server and consumer work to become safe.
- **GPU_SAFE_TO_DESTROY / DESTROYED:** the backend has established safe destruction and released EGL/GBM/FD resources.

The v1 implementation must serialize operations that touch the Glamor context. A wait queued in one context does not order writes issued from an unrelated context or queue. If future multi-context rendering is added, the release dependency must be propagated to every writer queue before reuse.

#### Producer and consumer fence protocol

Use explicit native-fence FD synchronization for the first implementation, and advertise the negotiated mode only if both directions work end-to-end.

**Producer side (Xserver/Glamor → compositor):**

1. Wait/order any source acquire dependency before sampling the source. For Xserver-rendered sources, use the actual Glamor command ordering; for externally produced DRI3/Present buffers, consume the producer synchronization associated with that source generation. Do not infer completion from Damage or a Present event alone.
2. Queue the source-to-working-space transform and all writes to the destination.
3. Create/export the native fence after those writes and flush the GL command stream. The existing `glamor_egl_flush_fence_fd()` follows the create-fence, `glFlush()`, duplicate-FD pattern and is a starting point.
4. Send the producer fence FD together with the buffer descriptor. The compositor must wait on it before any sampling. Each handoff receives its own FD; close the server's transfer copy after the X transport has duplicated/transferred it according to the transport's defined FD-passing semantics.

**Consumer side (compositor → Xserver/Glamor):**

1. The compositor waits on the producer fence before sampling.
2. After submitting its final GPU read of the buffer, the compositor creates a release fence that covers every queue/context that accessed the buffer. It sends that fence with the exact window, epoch and generation identifiers.
3. The server imports the received release fence into Glamor and queues a GPU-side wait before any subsequent write to that physical allocation. A successfully imported FD's ownership follows the native-fence EGL API contract; failure must leave the FD under explicit server cleanup and must not transition the buffer to reusable.
4. Only after the backend confirms that the wait was successfully queued may the allocation become eligible for reuse.

The implementation must verify the exact EGL extensions and entry points for native-fence import/export and server-side wait (including the relevant native-fence and EGL wait-sync support). The current producer helper only demonstrates fence export. The current DRI3 timeline-syncobj probe is not evidence that this protocol works. Do not silently substitute implicit synchronization or a CPU-blocking wait when an advertised explicit path fails.

If native-fence import or server-side wait is unavailable, the v1 compositor HDR handoff is unsupported on that screen. A future alternative may use a fully specified syncobj protocol or an event-driven completion path, but it requires a separate capability and design. A blocking CPU wait is not the normal fallback because it can stall the Xserver event loop.

#### Publication, FDs, and generation identity

- The extension negotiates a protocol version and synchronization mode before any buffer is exported. Capability means the complete path, not just individual EGL extensions.
- Every publication is keyed by (client connection epoch, screen, window, content generation). The server rejects releases from another client, old epoch, wrong window, unknown generation, or already released lease.
- The server sends duplicated DMA-BUF plane FDs and one producer-fence FD. The receiver owns the received descriptors after successful transport receipt and closes them after import/use according to its own API. Neither side may close or reuse the other side's FD number; FD numbers are process-local.
- The compositor returns one release fence per published lease, after its final read. If it did not submit any GPU read, it must still return an explicit no-use release defined by the wire protocol; absence of a release is never interpreted as completion.
- A generation is immutable once published. If content changes, allocate/use another physical buffer and publish a new generation. The old generation remains leased until release. Do not update an exported buffer in place, even if the compositor claims it is currently idle.
- All partial plane-FD exports are rolled back on failure. The implementation closes every FD it still owns, destroys or quarantines the un-published allocation as appropriate, and never emits a partially valid descriptor.
- A release must be idempotently rejected after the first accepted release; duplicate messages must not double-free an allocation or decrement a lease count twice.

#### Backpressure, damage coalescing, and failure handling

- Bound the number and total size of physical buffers and outstanding compositor leases per screen/client/window. The pool must not grow without limit if the compositor stops releasing buffers.
- When no reusable buffer exists, do not block the Xserver event loop and do not overwrite a leased buffer. Mark the window dirty, coalesce subsequent Damage/Present updates, and schedule only the latest source sequence when a buffer becomes available.
- Prefer a small bounded pool (initially two or three buffers per actively updated window, subject to memory budgeting) but make the exact count configurable/derived from memory pressure rather than a protocol guarantee. If the pool limit is reached, preserve the last valid published generation and report/defer the pending update; do not silently publish stale or partially transformed pixels.
- If allocation, transform, fence export, descriptor export, or publication fails before handoff, the generation is not published. Close owned FDs and safely recycle/destroy its destination only after submitted GPU work is known complete.
- If release-fence import/wait fails after handoff, mark the physical allocation quarantined and never reuse it. Disable HDR handoff for the affected screen/client as appropriate, report the failure, and retain or destroy the resource only through a proven safe teardown path.
- If the compositor disconnects or renegotiates while buffers are leased, invalidate that client's epoch and stop new publication. Do not reuse leased buffers merely because the X connection closed. Mark them orphaned: stop server writes, drop server-side references only after local GPU work is safe, and let kernel DMA-BUF references held by the consumer/driver drain independently. A later connection receives a new epoch and cannot release old generations.
- If a live compositor never releases a buffer, retain it as leased and apply bounded backpressure. A timeout is a diagnostic/recovery trigger, never proof that GPU reads have finished.
- During screen close/hot-unplug, stop new jobs, invalidate publication, quiesce the server's own GPU work, unregister the provider, and only then tear down Glamor/GBM. Outstanding consumer leases must not cause use-after-free callbacks into an unloaded module. Resources that cannot be proven safe for reuse are destroyed/quarantined, never recycled.

#### Initial v1 simplification

To reduce correctness risk, v1 should transform a complete window image into a fresh private destination for each published content generation. Damage updates may be coalesced before a job starts, but partial destination updates/copy-forward are deferred until the full generation and release protocol is proven. This avoids dependence on uninitialized regions, old-generation copies, or writing into storage still sampled by the compositor. A later optimization can add copy-on-write or partial updates without changing the generation identity contract.

#### Consequences for the internal provider API

Section 30.3's illustrative table must be extended/reworked before implementation. At minimum it needs distinct operations with explicit ownership semantics for:

- source readiness/acquire synchronization;
- allocation and transform submission;
- completion-fence export and buffer descriptor export;
- compositor release-fence import/queue-wait;
- returning a safely ordered allocation to the pool;
- destroying an allocation after all server/consumer use is safe;
- screen/provider quiesce and teardown.

Do not combine compositor release with physical destruction in one ambiguous `release_buffer()` callback. A release makes an allocation reusable only after the release dependency is imported and ordered; destruction is a separate terminal operation. Core must never inspect or own EGL/GBM handles or fence implementation details.

No Xserver source code has been changed. No implementation authorization is implied by this lifecycle proposal.


### 30.12 Proposed provider API and two-phase Composite handoff

This subsection makes the internal provider boundary and the compositor transport more concrete. It is a design proposal only: names and message shapes below are illustrative, not a frozen C ABI or X wire ABI. No Xserver implementation is authorized.

#### Current source evidence

X11Libre/xserver master was refreshed to d96a26a11ca6ddc53050f4a96dd0becee9858077 (xfree86: mark the OutputClass HotplugDriver option as used). The following files were checked at that branch head:

- Xext/composite/compext.c: SingleCompositeNameWindowPixmap obtains the current window pixmap with GetWindowPixmap(), increments its reference, registers that exact PixmapPtr as the client's pixmap resource, then optionally calls Screen->NameWindowPixmap(). The hook does not substitute a different pixmap object in the Composite resource.
- Xext/dri3/dri3_request.c: DRI3 dispatch rejects non-local clients. FD-bearing requests declare their expected descriptor count with SetReqFds() before ReadFdFromClient(); replies send descriptors with WriteFdToClient(). DRI3 imports DMA-BUFs as ordinary Pixmap resources with depth/bpp and modifier metadata.
- os/io.c: ReadFdFromClient() and WriteFdToClient() use Xtrans receive/send-FD operations when XTRANS_SEND_FDS is enabled; otherwise they fail. FD numbers are therefore transport-local handles, not wire values.
- Xext/dri3/meson.build: DRI3 is conditionally built and has a libdrm dependency. The new color contract must not make generic DIX depend on DRI3 or libdrm.

These facts support reusing the existing Xtrans FD-passing mechanism as a transport pattern, but not reusing DRI3 pixmap resources or treating DRI3 synchronization capabilities as proof of the HDR contract.

#### Internal provider API: responsibilities and operations

Keep three ownership layers:

1. DIX/core owns the source snapshot reference, immutable Color Description revision, source sequence, logical content-generation record, compositor lease identity and protocol state. It never owns EGLImage, GBM BO, GL texture/FBO, DRM handle or EGLSync.
2. The modesetting provider owns the per-screen orchestration and the mapping between logical generations and backend allocations. It registers through the core-owned PRIVATE_SCREEN record and delegates physical GPU work to Glamor's same-build internal helpers.
3. Glamor owns the opaque physical color buffer, source sampling, FP16 render target, DMA-BUF export and native-fence import/export/wait operations.

The current illustrative XserverColorBackendOpsV1 table in section 30.3 is insufficient because transform submission, completion, export, consumer release, pool reuse and destruction have different lifetimes. Rework it around the following operation groups:

- register/probe: install a copied, versioned operations table in core-owned screen-private storage; report end-to-end capabilities only after real renderability, export/import and both synchronization directions have passed.
- begin_transform: receive a core-retained source snapshot, immutable source description/revision, dimensions, source sequence and any required source-acquire dependency; allocate or select a private destination and queue the transform. Return an opaque job token without blocking the server event loop.
- collect_transform: allow core/provider orchestration to collect completion on the server thread. On success, return an opaque buffer token plus a complete export descriptor and producer-fence FD. Do not invoke callbacks into core from an arbitrary GPU worker thread or after provider teardown.
- export/duplicate: expose the DMA-BUF plane descriptors and producer fence with explicit FD ownership. Core may transport FDs but must not interpret backend objects or synchronization internals.
- queue_consumer_release: accept the release-fence FD for one exact lease, import it in Glamor and queue the wait in the same serialized GL context/queue that will perform future writes. A successful return means ordering has been established, not that the GPU is idle.
- return_to_pool: make the physical allocation reusable only after queue_consumer_release succeeded and no other lease/reference remains.
- destroy_buffer: terminally destroy the physical allocation after server-side work is safe. This is distinct from returning it to the pool.
- quiesce/unregister: stop new jobs, drain or quarantine in-flight work, prevent new core calls, clear the core-owned callback record and only then allow modesetting/GBM/Glamor teardown.

Core should retain source pixmap and Color Description references until collect_transform confirms that the GPU no longer reads them. Provider job tokens and physical buffer tokens remain opaque. A provider must not retain borrowed pointers beyond the documented operation lifetime unless core has explicitly transferred a reference.

Keep the existing version, struct_size and capability-bit validation model. The table is copied into core-owned PRIVATE_SCREEN storage; no ScreenRec field, DevPrivateType, PRIVATE_LAST value or public third-party DDX callback is added. A missing provider means legacy SDR. Registration or allocation failure must not fail screen initialization.

#### Wire protocol: separate extension and two-phase FD transfer

Do not alter the legacy Composite extension's NameWindowPixmap request or silently change its returned pixmap semantics. Add a separate versioned X extension associated with the compositor/color-management contract. A provisional name such as XlibreColorManagement is only a placeholder; extension name, opcode allocation and protocol source location remain open.

Prefer a two-phase handoff so asynchronous events do not need to carry file descriptors:

1. QueryVersion / QueryCapabilities: negotiate the protocol version and report the complete per-screen handoff capabilities, common working-space identifier, supported buffer formats/modifiers, maximum dimensions/planes and synchronization mode. Do not advertise a feature based only on extension strings or isolated EGL support.
2. AcquireCompositor / SelectWindows: establish one authorized compositor client for a screen and select the redirected windows whose transformed generations it will consume. The v1 policy should be exclusive per screen; the exact relationship to Composite redirection ownership and the existing compositor-manager selection must be reviewed before freezing.
3. BufferReady event: notify the compositor that a new immutable generation is available. The event carries only ordinary X protocol data: screen/window identity, connection epoch, monotonically increasing generation, dimensions and a working-space/format profile identifier. It carries no FD. Events may be coalesced; the compositor should acquire the newest generation.
4. AcquireBuffer request/reply: the compositor requests one specific (screen, window, epoch, generation). The reply describes FourCC, modifier, dimensions, plane count, per-plane stride/offset and producer synchronization. The server transfers plane FDs in a fixed documented order, followed by the producer-fence FD, using Xtrans FD passing associated with the reply. A successful acquisition creates the compositor lease.
5. ReleaseBuffer request: the compositor identifies the exact screen/window/epoch/generation and returns either one release-fence FD covering all submitted GPU reads, or an explicit NO_USE release with no FD if it submitted no GPU read. No missing release, timeout or connection close is interpreted as completion.
6. BufferInvalidated / StreamError events: report window destruction/unredirect, capability loss, transform failure or stream shutdown. A newer BufferReady does not revoke a generation already acquired; acquired generations remain leased until their matching release or safe quarantine/teardown.

The exact X wire layout is deliberately not fixed here. In particular, variable-length plane arrays, maximum plane count, FD ordering, request FD-count validation, byte order, padding and error codes require a protocol review and generated-client-library feasibility check.

#### FD transport and publication rules

- V1 should require a local client and a transport with XTRANS_SEND_FDS, matching the existing DRI3 model. If the build or active connection cannot pass FDs, the extension reports the handoff unsupported and keeps legacy Composite behavior. Do not invent a fallback that sends a Pixmap XID for an opaque FP16 buffer.
- For FD-bearing requests, validate the request flags/count and call SetReqFds() before consuming descriptors. Read exactly the declared number with ReadFdFromClient(); close every received FD on every error path.
- For replies, send duplicated plane FDs and the producer fence with WriteFdToClient() before the reply body, following the established DRI3 pattern. Document exact order and ownership. The receiving process owns its received descriptors; the server retains its own backend allocation reference.
- A partial FD send is a failed publication. Do not mark the generation reusable or assume the client received none. Quarantine/destroy the server allocation without reusing its storage; close all FDs still owned by the server and terminate the broken stream/connection as required by the transport's failure semantics.
- Once an AcquireBuffer reply is successfully published, the buffer is immutable and leased. A generation superseded before acquisition may be discarded; a stale AcquireBuffer must return a defined stale-generation result and let the compositor request the newest generation.
- Release validation binds the request to the owning compositor client, screen, epoch, window and generation. Reject stale epochs, wrong windows, unknown generations, duplicate releases and mismatched FD counts without decrementing references twice.
- The compositor must return a release fence covering all GPU queues/contexts that read the buffer. NO_USE is valid only when no GPU read was submitted. A CPU reference drop or client disconnect is not a release fence.

#### Security and lifecycle constraints

Only the authorized compositor client may acquire or release buffers. The server validates window access and ownership before publishing a descriptor; a client-supplied FD or generation number never establishes ownership. The exact authorization rule (exclusive extension claim, Composite redirect owner, compositor-manager selection, or a combination) remains an open security review item.

On compositor disconnect, invalidate the connection epoch and stop new publication. Do not recycle leased allocations. Mark them orphaned/quarantined and drop the server's own references only through a safe backend teardown path; kernel references held by the client/driver may outlive the X connection. A new compositor receives a new epoch, and delayed releases from the old epoch are rejected.

#### Remaining protocol/API gates

Before freezing the ABI, review: extension naming and opcode allocation; compositor authority and Composite redirect integration; multi-screen/Xinerama semantics; Xtrans FD passing and XCB client-library support; max plane count and variable descriptor encoding; stale-event coalescing and backpressure; exact NO_USE semantics; failure behavior after partial FD send; per-window Color Description association; and security/resource access checks. Also verify the selected format/modifier and both native-fence directions with a real compositor.

Source review at d96a26a11ca6ddc53050f4a96dd0becee9858077 confirms the server-side Composite and DRI3 mechanics described above, but does not yet verify client-library FD reception, transport behavior on every local transport, or compositor interoperability. No Xserver source code has been changed. This remains a design proposal and does not authorize implementation.

### 30.13 XCB file-descriptor transport and generated-binding contract

X11Libre/mirror.fdo.libxcb master was inspected at `aa7f3256060451ad65a38feeccf792f44181a4e0`. The following implementation facts are confirmed in `src/xcb_out.c`, `src/xcb_in.c`, `src/xcbext.h`, `src/xcbint.h` and `src/c_client.py`: 

- Outgoing requests support `xcb_send_request_with_fds()` / `xcb_send_request_with_fds64()`. The implementation queues descriptors and sends them with the request using `sendmsg()`/`SCM_RIGHTS` when built with `HAVE_SENDMSG`.
- Incoming replies support descriptor reception. `read_packet()` only interprets attached descriptors when the matching pending request was marked `XCB_REQUEST_REPLY_FDS`; it obtains the descriptor count from the reply's `pad0` byte, then stores received descriptors after the reply bytes in the allocated reply buffer.
- `xcb_get_reply_fds()` returns the pointer to that appended descriptor array. Generated reply accessors are emitted by `c_client.py` when the protocol reply contains one or more `<fd>` fields. The generated accessor uses `sizeof(reply) + 4 * reply->length` to locate the array.
- `c_client.py` automatically marks the request with `XCB_REQUEST_REPLY_FDS` when the reply contains FD fields, and emits the reply-FD accessor. Request-side `<fd>` fields generate calls to `xcb_send_request_with_fds()`.
- XCB does not own received reply FDs: the generated API documentation explicitly requires the caller to close them before freeing the reply. Conversely, for outgoing requests XCB takes ownership of supplied FDs and closes them eventually.
- The current libxcb implementation defines `XCB_MAX_PASS_FD` as 16. This is an implementation limit, not a protocol-wide X11 constant. FD passing is conditional on `HAVE_SENDMSG`; platforms/builds without it cannot implement this transport path.

#### Consequences for the proposed extension

1. The extension protocol description (xcb-proto XML) must declare the request-side release fence as an `<fd>` field and the reply-side DMA-BUF descriptors and producer fence as `<fd>` fields. Do not rely on hand-written raw XCB calls that omit the generated reply-FD flag.
2. The AcquireBuffer reply must put the total number of attached FDs in the first reply pad byte (`pad0`, conventionally exposed in the server reply structure as `nfd`). It must equal the actual number of descriptors sent. XCB uses this byte to know how many ancillary FDs belong to the reply; the reply's ordinary payload length does not encode the FD count.
3. The generated reply accessor returns an FD array stored immediately after the ordinary reply payload. The compositor must consume or duplicate the FDs as needed and close every received FD before freeing the reply object. It must not call `free()` on the returned FD-array pointer.
4. The generated ReleaseBuffer wrapper should pass its fence through `xcb_send_request_with_fds()`. The caller must treat the supplied FD as transferred to XCB after the call, following the documented XCB ownership rule. The server calls `SetReqFds()` with the request-declared count before reading the FDs and validates the count against the NO_USE/fence mode.
5. Keep the v1 FD count small. A provisional limit is at most four DMA-BUF plane-object FDs plus one producer fence FD (five FDs in an AcquireBuffer reply), and at most one release-fence FD in a ReleaseBuffer request. Plane records must identify which object FD backs each plane, so multi-plane layouts can share one underlying DMA-BUF object without requiring one FD per plane. This stays below the current libxcb limit of 16 without turning that implementation detail into the wire ABI.
6. The transport is only available when both the X server's Xtrans path and the compositor's XCB build support FD passing. The server must reject/disable the color-managed handoff when its active transport cannot pass FDs. Client-side support cannot be inferred solely from the server's QueryCapabilities response: `HAVE_SENDMSG` is a client-library build property. The compositor integration must require an FD-capable libxcb build (or another explicitly tested XCB transport implementation) and fail closed if descriptor reception/sending is unavailable.
7. A reply with FDs must only be requested through a generated binding that marks `XCB_REQUEST_REPLY_FDS`. If a client issues a raw request without that flag, libxcb will not associate the ancillary descriptors with the reply; unexpected leftover FDs can make the connection fail. This is another reason to ship the protocol XML and generated client binding together.

#### Protocol sketch refinement

- `AcquireBuffer` reply: ordinary payload includes epoch, window, generation, dimensions, format, modifier, plane count, object count and per-plane `(object_index, stride, offset)` records. The reply `nfd`/`pad0` byte equals `object_count + 1`; FDs are ordered as object FDs `[0..object_count-1]`, then the producer-fence FD last.
- `ReleaseBuffer` request: explicit mode `FENCED` or `NO_USE`; `FENCED` carries exactly one `<fd>`, `NO_USE` carries zero. The server validates mode, declared FD count and actual received descriptors before changing lease state.
- V1 limits `plane_count` to 1..4 and `object_count` to 1..4, with each plane's `object_index < object_count`. A malformed descriptor, unsupported modifier or FD-count mismatch rejects the acquisition and closes all server-owned duplicates; no buffer is published as leased.

These are proposed v1 limits and wire semantics, not frozen protocol ABI. They should be checked against target compositors and the actual xcb-proto schema/generator before implementation.

#### Verification limits

Source review confirms libxcb's generic request/reply FD machinery and generated-binding support. It does not yet verify a concrete Xlibre color-management XML schema, generated client library, runtime transport on every supported platform, or compositor interoperability. The current XCB source's `HAVE_SENDMSG` conditional means FD support must remain an explicit runtime/build prerequisite. No Xserver source code has been changed.

### 30.14 Compositor authority and Composite redirect ownership

Xserver master was inspected at `9f1d28b59b6af78033b7f0d0c170935308de046f`, including `Xext/composite/compext.c`, `compalloc.c` and `compint.h`.

#### Existing Composite ownership model

- `CompWindowRec` stores a per-window linked list of `CompClientWindowRec` registrations. Each registration carries a resource XID and update mode; the owning client is encoded by the resource's client ID.
- `compRedirectWindow()` rejects a second `CompositeRedirectManual` registration for the same window with `BadAccess`. It does not impose a single global Composite owner per screen.
- Multiple `CompositeRedirectAutomatic` registrations can coexist on one window. Therefore automatic redirection does not identify one unambiguous compositor consumer.
- `compRedirectSubwindows()` registers each existing child through `compRedirectWindow()` and records a separate parent-level subwindows resource. Newly created children are subsequently redirected for each registered subwindows client.
- Client-owned redirect resources are freed through the Composite resource destructors and `compFreeClientWindow()` / `compFreeClientSubwindows()`; the per-window registration is removed when the resource is freed.

Consequently, a screen-wide compositor owner cannot be inferred merely from the fact that a client has Composite access, has named a window pixmap, or that a window is redirected. Nor should the new extension treat automatic redirection as an exclusive lease.

#### Proposed v1 authority model

1. Add an explicit `AcquireCompositor(screen)` operation to the new color-management extension. It claims the color-managed compositor role exclusively for that X client on that screen. A second client receives `BadAccess`/a defined already-owned result. The claim is tied to a client-owned X resource so normal client teardown releases the claim automatically.
2. A successful screen claim alone does not grant access to arbitrary windows. `SubscribeWindow` and every `AcquireBuffer` must additionally verify that the same client is the `CompositeRedirectManual` owner of that exact window.
3. Implement the owner check through a small Composite-private query helper over the existing per-window registration list. Do not duplicate or mutate Composite's ownership records in the HDR extension, and do not change legacy Composite wire behavior.
4. V1 accepts only manual redirection by the claimed compositor. Automatic redirection, windows manually redirected by another client, unredirected windows and windows on a different screen are not eligible for the color-managed stream. They continue to use existing Composite behavior.
5. The `_NET_WM_CM_Sn` selection convention may be used by compositor software for discovery, but it is not the server's authorization primitive. The extension's client-owned claim plus the per-window Composite manual-owner check is the server-enforced authority.
6. On manual unredirect, redirect-owner resource destruction, window destruction or screen teardown, revoke that window's stream and stop new buffer acquisitions. Already published generations remain leased until correctly released or quarantined under the existing disconnect/teardown rules.
7. If the compositor disconnects, its screen claim is released by resource cleanup, but this does not release outstanding physical buffer leases. A replacement compositor receives a new connection epoch; delayed releases from the old client are rejected.

#### Why screen claim and per-window owner check are both needed

The screen claim prevents two different clients from simultaneously acting as the HDR compositor even if they redirect disjoint sets of windows. The per-window check prevents the claiming client from acquiring buffers for windows that it does not own through Composite manual redirection. This is intentionally stricter than the legacy Composite API and applies only after explicit color-management negotiation.

#### Open compatibility questions

- PanoramiX/Xinerama maps logical root/window identities across physical screens; the exact scope of `AcquireCompositor` (logical screen versus underlying ScreenRec) must be designed with the existing PanoramiX request translation.
- Some compositors may use automatic redirection or a mixed strategy. V1 should report those windows unsupported rather than guessing ownership. Supporting them later requires an explicit, unambiguous consumer authorization model.
- The exact Composite-private helper location and lifecycle callback ordering need a source-level patch design and tests. Do not expose a new public DDX callback or change `ScreenRec`.

This authority model is a proposal, not owner-approved protocol ABI. No Xserver source code has been changed.

### 30.15 PanoramiX/Xinerama scope for v1

Xserver master `9f1d28b59b6af78033b7f0d0c170935308de046f` was inspected in `Xext/composite/compext.c` and `Xext/panoramiX/panoramiX.c`.

Composite has an explicit PanoramiX path when `compositeUseXinerama` is active. RedirectWindow, RedirectSubwindows and their unredirect counterparts translate the logical window resource to each underlying screen and invoke the single-screen operation for each. `CompositeNameWindowPixmap` does not return one physical pixmap: it creates a `PanoramiXRes` whose per-screen entries each hold a reference to that screen's current window pixmap.

This differs from the ordinary multi-output RandR case. Multiple RandR outputs driven by one ScreenRec still consume a common output-independent transformed window buffer. PanoramiX/Xinerama instead fans one logical window operation out across multiple underlying ScreenRecs and returns a logical pixmap resource representing several physical pixmaps.

#### Proposed v1 policy

- Define `AcquireCompositor(screen)` against one ordinary X server ScreenRec. Separate independent X screens can have separate compositor claims.
- For an ordinary ScreenRec with multiple RandR outputs, keep one per-window transformed buffer in the common linear BT.2020 working space. Do not split it by output; the final output path handles each output independently.
- If the Composite PanoramiX/Xinerama multi-screen path is active for the screen, report the color-managed per-window handoff unsupported for v1. Keep the existing Composite path fully operational and do not partially transform only some physical screen copies.
- Do not infer that Xinerama is supported merely because a single logical root/window XID exists. A future protocol version may define one logical generation containing an ordered set of per-ScreenRec buffer descriptors, each with its own physical lifetime and release fence, but this requires a separate aggregate lease model.
- The v1 capability result must make the unsupported PanoramiX state explicit, so the compositor can fall back to its existing legacy Composite behavior without treating it as a fatal server error.

This is a conservative compatibility proposal, not an owner-approved permanent exclusion. Reconsider Xinerama only with a defined multi-screen generation/lease bundle and tests for partial acquisition failure, per-screen hotplug, teardown and release ordering.

### 30.16 Provisional v1 request/reply and event matrix

The following field-level matrix is the next refinement of the proposed extension. It is intentionally not an X wire layout: opcodes, exact field widths, padding, xcb-proto XML syntax and extension error numbers remain unfrozen.

| Operation | Inputs | Successful result | Failure / lifecycle semantics |
|---|---|---|---|
| `QueryVersion` | Client major/minor version | Negotiated major/minor version | Reject unsupported major; minor negotiation follows the DRI3-style highest-common-version rule only if explicitly adopted |
| `QueryCapabilities` | Screen identifier | Working-space ID; end-to-end capability bits; accepted FourCC/modifier pairs; max dimensions; max plane/object counts; producer/release synchronization support | Must not advertise FP16 handoff unless transform, export, import, and both fence directions are operational on this screen |
| `AcquireCompositor` | Screen identifier | Exclusive claim plus new connection epoch | Existing owner returns already-owned/BadAccess; claim resource is automatically released on client teardown |
| `ReleaseCompositor` | Screen and epoch | Claim released; stream stops accepting new subscriptions/acquisitions | Outstanding leases are not implicitly released and remain quarantined until safe completion |
| `SubscribeWindow` | Window and epoch | Stream subscription; server begins publishing BufferReady events for transformed generations | Require same client to own Composite manual redirection for this window; automatic redirect is unsupported in v1 |
| `UnsubscribeWindow` | Window and epoch | No new BufferReady events; unacquired generations may be discarded | Already acquired generations remain leased until matching ReleaseBuffer or safe quarantine |
| `AcquireBuffer` | Window, epoch and exact generation from BufferReady | Descriptor payload plus DMA-BUF object FDs and producer-fence FD | `NOT_READY` if transform incomplete; `STALE` if generation was superseded before acquisition; `UNSUPPORTED` if no compatible descriptor; failed/partial FD send quarantines storage |
| `ReleaseBuffer` | Window, epoch, generation and `FENCED` or `NO_USE` mode; one FD only for `FENCED` | Reply confirms validation and that the release wait was queued (`QUEUED`) | Invalid/stale/duplicate release rejected; fence-import failure quarantines the allocation and reports backend failure; it is not reusable merely because request arrived |

#### Events

- `BufferReady(window, epoch, generation, width, height, working_space_id)`: announces one immutable generation is available. Events may be coalesced; the compositor should acquire the newest generation and handle `STALE` by waiting for or requesting the newest announcement.
- `BufferInvalidated(window, epoch, generation, reason)`: the generation is no longer available for a new acquisition (e.g. superseded before lease, window destroyed or stream revoked). It does not revoke a generation already acquired.
- `StreamError(window, epoch, status)`: reports transform/backend failure or capability loss. It does not implicitly release outstanding leases.

#### Descriptor payload

An `AcquireBuffer` success reply should carry: `epoch`, `generation`, `width`, `height`, `fourcc`, `modifier`, `plane_count`, `object_count`, `working_space_id`, and per-plane `object_index`, `stride`, and `offset`. Attached FDs are ordered as DMA-BUF objects followed by the producer fence. The first reply pad byte (`nfd`) equals `object_count + 1`. V1 limits remain at most four planes and four object FDs.

#### Status and error separation

Use core X errors for malformed XIDs, invalid values, authorization failures and allocation errors where their semantics fit (`BadWindow`, `BadValue`, `BadAccess`, `BadAlloc`). Use explicit extension status values for normal asynchronous states (`NOT_READY`, `STALE`, `UNSUPPORTED`, `BACKEND_FAILED`, `QUEUED`, `QUARANTINED`) rather than treating expected frame races as fatal X protocol errors. The exact mapping must be checked against X server request-dispatch conventions and xcb-proto generated reply/error handling.

#### Invariants

- Every generation is identified by `(screen, client epoch, window, generation)`; generation numbers are monotonic within an epoch and never reused.
- A generation becomes leased only after the FD-bearing reply has been successfully published. A failed or partial send never creates a reusable allocation.
- A successful ReleaseBuffer reply means the release fence was accepted/imported and the wait was ordered before future writes; it does not mean the GPU is idle.
- `NO_USE` is valid only when the compositor submitted no GPU read for that acquired generation.
- A client must close all received FDs before freeing the reply object. XCB owns outgoing FDs after the generated request call.
- `BufferReady` events carry no FDs; every FD transfer is tied to a specific request/reply with generated bindings.

These request names, status names and fields are provisional design vocabulary only. A future step must translate this matrix into a real xcb-proto schema, generate bindings, compile them, and add round-trip tests before any server implementation.


## 30.17 — XCB protocol-schema mapping (draft, not wire-frozen)

This section translates the provisional matrix in 30.16 into xcb-proto-compatible structures. It is a schema design review, not a committed XML file and not implementation authorization.

### Verified generator/transport conventions

The current public xcb-proto mirror was inspected at `gitlab-freedesktop-mirrors/xcbproto:master`, commit `c70aba5cc6ae87757111dac737fc814b3605f0d4`. Its `src/dri3.xml` (blob `d681aae88abd834a5397fa20b4114e0fcae66413`) provides concrete precedents:

- A reply begins with a `CARD8 nfd` in the first reply data byte, followed by one or more `<fd>` / `<list type="fd">` fields.
- A request may carry a single `<fd>` or an FD list whose length is an earlier request field. DRI3 `PixmapFromBuffers` uses `<list type="fd">` with `num_buffers`.
- DRI3 `BuffersFromPixmap` uses a reply FD list whose length is `nfd`.
- `<required_start_align align="8"/>` is the established way to align requests/replies containing CARD64 values.
- The xcb-proto schema permits FD elements and FD lists in request/reply field sequences. The XML documentation explicitly describes FDs as out-of-band transport fields.

libxcb master was previously checked at `X11Libre/mirror.fdo.libxcb:aa7f3256060451ad65a38feeccf792f44181a4e0`: generated reply-FD requests are marked `XCB_REQUEST_REPLY_FDS`; the FD count is taken from reply byte `pad0`; generated accessors locate the appended FD array. Request-side FD lists use `xcb_send_request_with_fds()`. Received FDs are caller-owned; outgoing FDs are transferred to XCB ownership. FD support remains conditional on `HAVE_SENDMSG`.

### Proposed schema shape

- Define a new XID type (provisionally `CMCONTEXT`) for the compositor claim. The client allocates the XID and supplies it to `AcquireCompositor`; the server registers a resource owned by that client. The resource binds one ScreenRec and one server-generated connection epoch. Destroying the client/resource revokes the claim automatically.
- `AcquireCompositor` takes `screen: CARD32` and `context: CMCONTEXT`; its reply returns `epoch: CARD64`. A second live claim for the same ScreenRec returns `BadAccess`. Other requests carry the context XID, so the server resolves screen and epoch from the resource rather than trusting client-supplied screen/epoch values on every operation.
- `ReleaseCompositor` takes the context XID. It stops new publication but does not release outstanding buffer leases.
- `SubscribeWindow` and `UnsubscribeWindow` take context + WINDOW. Subscription is valid only if that same client currently owns Composite manual redirection for that exact window. Automatic redirection and PanoramiX/Xinerama multi-screen redirection remain unsupported in v1.
- `AcquireBuffer` takes context + WINDOW + generation (`CARD64`). Its reply always carries a status and an FD count. On a non-ready status the FD count is zero. On READY, the descriptor carries object_count DMA-BUF objects followed by exactly one producer-fence FD; therefore `nfd = object_count + 1`.
- `ReleaseBuffer` takes context + WINDOW + generation + release_mode + fd_count and an FD list of length fd_count. FENCED requires exactly one release-fence FD; NO_USE requires zero FDs and is legal only when the compositor submitted no GPU read for that lease. All other combinations are rejected.
- `QueryCapabilities` takes a ScreenRec index and returns only end-to-end usable capabilities, working-space ID, dimension limits, maximum plane/object counts and accepted FourCC/modifier pairs. A capability is not advertised merely because one isolated GL/EGL/GBM primitive exists.

### FD descriptor layout

For v1, retain the provisional limit of at most four DMA-BUF objects plus one producer fence. Do not equate plane count with FD count: multiple planes may refer to one DMA-BUF object.

The reply contains:
- `nfd: CARD8` as its first data byte;
- status and fixed descriptor header;
- `object_count`, `plane_count`, dimensions, FourCC and modifier;
- one plane record per plane: object_index, stride and offset;
- an FD list of length nfd, ordered as object FDs [0..object_count-1], then producer fence last.

Each plane record's object_index must be less than object_count. The server validates object_count (1..4), plane_count (1..4), dimensions, format/modifier pair, per-plane object index, stride/offset bounds and total descriptor size before sending. The client validates the same invariants before importing. FDs are not serialized as integer descriptor numbers in the ordinary X packet.

The release request carries either one declared FD (FENCED) or none (NO_USE). The server validates the declared fd_count against release_mode and consumes that many descriptors through the existing Xtrans FIFO. It cannot verify that no surplus ancillary FDs accompanied the request; see section 30.40.

### Alignment and event sizing

Any request/reply containing CARD64 fields must use explicit XCB start alignment where required by the generated layout. The variable format/modifier list needs a fixed, documented element layout and verified alignment; do not assume a C struct's native padding defines the wire representation.

The three proposed notifications (BufferReady, BufferInvalidated, StreamError) do not carry FDs. Their fields include context, window, epoch and generation; BufferReady additionally includes dimensions and working-space ID. That payload exceeds a traditional fixed 32-byte core event once the full correlation key is included. Use X Generic Events (XGE) for the notifications, or deliberately redesign a compact fixed-size event before freezing the schema. Do not truncate the epoch/generation or omit correlation fields merely to fit a core event.

### Status and failure rules

Use ordinary X errors for malformed resource IDs/values and access violations (for example BadWindow, BadValue, BadAccess, BadAlloc). Use extension reply statuses for asynchronous frame conditions: READY, NOT_READY, STALE, UNSUPPORTED and BACKEND_FAILED. ReleaseBuffer replies distinguish QUEUED (release fence accepted and GPU wait ordered before future writes) from QUARANTINED (the server cannot safely reuse the allocation). QUEUED does not mean the GPU is idle.

A transport that cannot pass FDs must report the handoff unsupported. Do not send a DMA-BUF descriptor with missing FDs, substitute integer FD values, silently use implicit synchronization, or fall back to CPU blocking waits. Remote/non-local X transports without a verified FD-passing path must not advertise this capability. Client-side libxcb must be built with FD passing support; the server cannot infer this from its own QueryCapabilities result.

### Draft XML fragments (illustrative only)

A reply carrying a variable number of FDs follows the DRI3 pattern:

```xml
<reply>
  <field type="CARD8" name="nfd"/>
  <field type="CARD8" name="status"/>
  <!-- fixed descriptor fields and plane list -->
  <list type="fd" name="fds">
    <fieldref>nfd</fieldref>
  </list>
</reply>
```

The release request's optional FD uses a counted list rather than conditional integer-FD encoding:

```xml
<field type="CARD8" name="release_mode"/>
<field type="CARD8" name="fd_count"/>
<pad bytes="2"/>
<list type="fd" name="release_fds">
  <fieldref>fd_count</fieldref>
</list>
```

Server validation enforces (FENCED, 1) or (NO_USE, 0). The XML generator exposes the FD list to XCB; the semantic pairing remains a server-side protocol invariant.

### Still open before a real XML file can be accepted

1. Final extension name, version policy, opcodes, enum values and exact field widths.
2. Exact fixed descriptor and plane-record wire sizes, CARD64 alignment and variable-list placement.
3. Whether QueryCapabilities uses a list of fixed FormatModifier records or a normalized format table; verify generated accessors and endian handling.
4. XGE event structure and event-mask/subscription semantics.
5. Exact mapping of each backend failure to a reply status versus an X error.
6. Confirm Xtrans server-side ancillary-FD receive/send support for every supported local transport and fail closed otherwise.
7. Validate schema with the actual xcb-proto `xcbgen`/libxcb generator, compile generated bindings, and run a real client/server FD round trip including zero-FD NO_USE, one-FD release, multi-object acquire, malformed counts, partial send failure and client disconnect.

No XML, generated binding, Xserver source, tests or runtime behavior were changed.


## 30.18 — Xtrans FD transport audit and strict FD-count validation

Current Xserver `master` was rechecked at `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89`. Relevant blobs:
- `Xext/dri3/dri3_request.c`: `9edb26e698926952e644ffa36ae5d2044794a6b8`
- `os/io.c`: `c2cc09135b321904ba881aced346dc3b0ee2c669`
- `os/Xtranssock.c`: `5ae47b6fed434eab208d7b14f5180514d0d45041`
- `dix/dixstruct_priv.h`: `8ac7e369bae6db06188330713aa0d86fa6cac33e`
- `include/dixstruct.h`: `ffe858ddcdbaec4c1da9e321d37bfc589e50bfb8`
- `include/meson.build` and generated server config expose `XTRANS_SEND_FDS`.

### Confirmed transport scope

- Meson enables `XTRANS_SEND_FDS` when `sys/socket.h` exposes `SCM_RIGHTS`.
- Xtrans socket transport tables wire real FD send/receive callbacks for `local` and `unix` domain sockets.
- TCP/INET/INET6 transports explicitly wire `_XSERVTransSocketSendFdInvalid()` and `_XSERVTransSocketRecvFdInvalid()`, which return `-1` with `EINVAL`.
- Therefore compile-time `XTRANS_SEND_FDS` or a generic “local client” classification is not sufficient proof that this particular connection can pass FDs. A loopback TCP connection is still on a transport whose FD callbacks are invalid.
- The HDR capability must be connection-specific as well as screen/backend-specific. QueryCapabilities/AcquireCompositor must not advertise or activate FD handoff unless the actual Xtrans connection supports both ancillary receive and send. Unsupported transport returns UNSUPPORTED and leaves legacy Composite untouched. A transport capability query/helper may be needed; do not infer from address alone.

### Confirmed server-side FD-count handling and a required strict check

- `ClientRec` contains `req_fds`. Xtrans queues ancillary FDs received with the request; `ReadFdFromClient()` decrements `req_fds` and obtains the next queued FD.
- Existing `SetReqFds(client, n)` only logs when a nonzero existing count differs, then overwrites `client->req_fds`. It is not a strict validation API.
- After request dispatch, `os/io.c` drains and closes any unused request FDs. Thus an extension must not rely on the generic cleanup to detect an over-supplied FD list.
- The current `client->req_fds` counter is not the actual received count; see the correction and request-boundary accounting requirement in section 30.19. A handler cannot validate excess ancillary FDs using this counter alone.
- This is a new extension-handler requirement; do not change legacy DRI3/SHM behavior as part of this design note.

### Newly discovered Xtrans reliability blocker

At `os/Xtranssock.c` around lines 1154–1233:
- `appendFd()` returns void.
- If allocation of its queue node fails, it closes the FD and returns, with a comment saying the connection should be marked broken.
- `_XSERVTransSocketSendFd()` calls `appendFd()` and unconditionally returns 0.
- Consequently, `WriteFdToClient()` can report success even when the FD was not queued because the transport's internal queue allocation failed. The same void helper is used when queuing received FDs.

This means the current return value of `WriteFdToClient()` is not a sufficient proof that the ancillary FD was successfully queued. A color-managed handoff must not be built on that assumption.

**Required prerequisite before claiming reliable HDR FD handoff:** repair or replace the Xtrans FD queue API so allocation/queue failures propagate to the caller, ownership of the FD is unambiguous on failure, and receive-side ancillary-FD queue failures break/fail the connection rather than silently losing descriptors. Add transport tests for successful transfer, queue-allocation failure, send failure, receive failure and cleanup. This is a correctness blocker, not merely a diagnostic improvement.

### XGE confirmation

The current xcb-proto `present.xml` uses `xge="true"` for variable-size notifications and CARD64 fields (with explicit start alignment where needed). The proposed BufferReady/BufferInvalidated/StreamError events can therefore use ordinary XGE event declarations; no special eventstruct is required. Their exact event fields and alignment still need generator validation.

No source code or tests were changed. No transport patch or implementation was authorized.


## 30.19 — Correction: ancillary FD counts are not currently request-scoped

A closer trace of `os/io.c`, `ReadFdFromClient()`, `dix/dixstruct_priv.h` and `os/Xtranssock.c` refines the strict-count proposal in 30.18:

- `ClientRec.req_fds` is a remaining-to-consume counter set by `SetReqFds()`; it is not the number of ancillary FDs actually received for the current request.
- Xtrans currently queues received FDs on the connection-level `recv_fds` list. The socket `recvmsg()` path appends descriptors as they arrive, but the queue does not retain an association with the byte offset / X request that carried each descriptor.
- `ReadFdFromClient()` decrements the expected counter and pops the next connection-queued FD. The post-dispatch cleanup drains only descriptors still counted as expected-but-unconsumed. It does not provide a reliable count of excess FDs supplied with a request.
- Therefore, the earlier wording suggesting that a request handler can compare `client->req_fds` with the declared `fd_count` was incorrect. That comparison cannot establish the actual ancillary count and must not be used as a security check.

**Required Xtrans design prerequisite:** incoming ancillary FDs need request-boundary accounting. Xtrans must preserve enough stream-position/batch information to associate each received FD with the X request bytes it accompanied, expose the exact count for the current request, reject or close excess FDs at that request boundary, and fail the connection/request on allocation or association failure. The extension handler can then validate declared count against the transport-reported actual count before consuming descriptors.

This strengthens the 30.18 blocker: reliable FD handoff requires both (a) send-side queue allocation/ownership errors to propagate and (b) receive-side ancillary FDs to be associated with exact request boundaries and counted. Merely adding extension-level checks around the current `req_fds` counter is insufficient.

No source code or tests were changed.


## 30.20 — FD marker byte offsets and output ordering

This follow-up closes an important gap in 30.19. It distinguishes (a) the stream position at which SCM_RIGHTS is attached, (b) the X request/reply boundary, and (c) the lifetime of the FD queue. The section is a source-backed design finding, not an implementation.

### Receive side: Linux AF_UNIX provides a usable marker boundary

Linux `unix(7)` documents SCM_RIGHTS as a barrier in a SOCK_STREAM byte stream. In its example, four ordinary bytes followed by one byte sent with ancillary data are returned by one `recvmsg()` as five bytes plus the ancillary data; the subsequent read receives the remaining bytes. Thus, for Linux AF_UNIX stream sockets, the byte carrying the ancillary data is the final byte returned by that `recvmsg()`.

This gives a workable v1 framing rule:

1. The client must attach the entire FD group to the **first byte of the FD-bearing X request**.
2. Xtrans records a monotonically increasing per-connection stream-byte offset for every received SCM_RIGHTS group. Under the verified Linux barrier semantics, the marker offset is `read_offset_before_call + recvmsg_returned_bytes - 1`.
3. The Xserver input layer already knows request start/end offsets while parsing its buffered stream. It validates that the FD marker offset equals the first byte of exactly one request and that the group's FD count matches that request's declared count.
4. FDs attached anywhere else (inside a request, at a non-FD request, duplicate groups for one request, or an unexpected extra group) are a protocol/transport error; close descriptors and fail the connection rather than allowing a later request to consume them.

This avoids trying to infer the actual FD count from `ClientRec.req_fds`. The latter remains only a consumer-side remaining count.

### Why Xtrans must expose offsets, not just a connection queue

At current Xserver master `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89`:
- `os/io.c:ReadRequestFromClient()` calls `_XSERVTransRead()` with the remaining input-buffer capacity, not just the current request's remaining length. One read may therefore bring in multiple pipelined requests.
- The parser retains surplus bytes in `ConnectionInput` and dispatches one request at a time.
- `os/Xtranssock.c` currently appends received descriptors to a connection-wide `recv_fds` list, with no stream offset or request association.

A new transport read result must preserve the marker byte offset (or return ordered FD batches with offsets) alongside the bytes. The Xserver input parser must compare those offsets with absolute request boundaries, including after buffer compaction, partial headers, BIG-REQUESTS headers, and pipelined requests. A plain FIFO FD queue cannot provide this invariant.

The Linux barrier behavior is documented by `unix(7)` (man-pages 6.17, 2026-02-08). Do not assume identical semantics on every AF_UNIX implementation: until equivalent behavior is verified by platform-specific tests, advertise the HDR FD handoff only on tested transport/platform combinations. In v1, a Linux AF_UNIX-only gate is safer than a generic `TRANS_LOCAL` gate.

### Receive-side truncation and allocation failures

The current `recvmsg()` path ignores `msg.msg_flags`. A strict implementation must:
- reject `MSG_CTRUNC` (the kernel may have truncated the ancillary data / FD list);
- validate each SCM_RIGHTS cmsg length before deriving the FD count;
- close every received FD if the cmsg is malformed, the queue allocation fails, or the request-boundary association fails;
- fail the connection/request rather than silently accepting a shortened list;
- size the control buffer using the platform's required `CMSG_SPACE()` convention and test the maximum supported FD group plus an over-limit group.

The current `appendFd()` failure path closes the individual FD but does not propagate failure or mark the connection broken. That must be fixed as part of the transport contract.

### Send side: both Xtrans and libxcb need byte-boundary ordering

**Xserver output:** `WriteFdToClient()` queues descriptors in Xtrans. The next `_XSERVTransSocketWrite()` sends all queued descriptors with the first byte of the next transport write. `FlushClient()` writes the entire current output buffer, which may already contain earlier replies/events. Therefore the next transport write's first byte is not necessarily the reply that logically owns the queued FD. If output is buffered, or multiple FD-bearing replies are queued before a flush, descriptors can be attached to the wrong reply.

The server-side API must bind each FD group to an explicit output-stream byte offset/reply segment. `FlushClient()` must write preceding bytes without those FDs, then use `sendmsg()` exactly when the designated first reply byte reaches the head of the stream. Partial writes and EAGAIN must preserve the pending boundary and ownership. An alternative is an atomic `dixWriteToClientWithFds()`-style operation that appends the reply bytes and FD group as one ordered output segment; it must still handle a preceding blocked output segment without blocking the server.

**libxcb client output:** current `mirror.fdo.libxcb:master` (`aa7f3256060451ad65a38feeccf792f44181a4e0`) was traced through `src/xcb_out.c` and `src/xcb_conn.c`:
- `send_fds()` appends descriptors to `c->out.out_fd` after `prepare_socket_request()`; that helper waits for an active writer but does not flush `c->out.queue`.
- `send_request()` can append the FD-bearing request to an already non-empty `c->out.queue` and return without sending it.
- When a later flush reaches `_xcb_conn_wait()`, `sendmsg()` uses the vector beginning with the existing `c->out.queue` bytes and attaches `out_fd` to the first byte of that vector.

This is a source-level request/FD boundary hazard when earlier requests remain buffered. Do not assume that generated `xcb_send_request_with_fds()` alone guarantees the ancillary data is attached to the start of its own request. Before adopting this API for HDR, either fix libxcb to flush/order preceding bytes atomically before staging the FD group, or add an explicit request-offset-aware output mechanism. Confirm with a minimal regression reproducer; do not rely on an undocumented caller-side `xcb_flush()` requirement.

### Required regression matrix

- Client: ordinary request buffered, then one FD-bearing request; verify FDs attach to the latter's first byte.
- Client: two consecutive FD-bearing requests with different FD counts, with and without intervening ordinary requests.
- Client: output queue full, partial send, EAGAIN, concurrent request threads and connection shutdown.
- Server receive: several ordinary requests followed by an FD request in one stream; FD marker at request start is correlated correctly after read-ahead.
- Server receive: partial request header/body, BIG-REQUESTS, multiple FD groups in pipelined requests, marker in the middle of a request, missing/extra group, duplicate group, count mismatch and `MSG_CTRUNC`.
- Server output: earlier reply/event already buffered, then FD-bearing reply; two FD-bearing replies before flush; partial write/EAGAIN; output buffer compaction; client disconnect.
- Fault injection: every FD queue allocation fails; all received/sent descriptor ownership paths close exactly once and the connection cannot continue with an ambiguous stream.
- Platform matrix: Linux AF_UNIX first; test other AF_UNIX implementations before enabling them. TCP/INET remain unsupported.

No source code, protocol XML, generated binding or tests were changed. No implementation was authorized.


## 30.21 — Proposed transport/API contract and implementation sequence

Based on sections 30.18–30.20, the HDR path must not use the current unqualified \`WriteFdToClient()\` / \`ReadFdFromClient()\` FIFO semantics. The following is the proposed internal contract for a future implementation. Names and C signatures are illustrative; this is not an ABI or code change.

### 1. Connection capability

Provide an internal per-connection capability query (for example \`_XSERVTransCanPassFds()\`) that checks the selected transport's actual send and receive operations. It must not infer support solely from \`XTRANS_SEND_FDS\`, \`TRANS_LOCAL\`, peer address text, or loopback IP. Initial HDR support should be gated to Linux AF_UNIX stream sockets until equivalent marker-boundary semantics are tested on other platforms.

### 2. Receive API: bytes plus ordered FD groups

Replace the internal FIFO-only receive contract for new users with an operation that preserves both stream bytes and FD-group positions. Conceptually:

\`\`\`c
struct XtransFdGroup {
    uint64_t marker_offset; /* absolute connection byte offset */
    unsigned int nfds;
    int *fds;
};

struct XtransReadResult {
    size_t nbytes;
    size_t ngroups;
    struct XtransFdGroup *groups;
};
\`\`\`

The transport owns descriptors until it successfully returns a group to the OS layer. On return, ownership transfers to the caller. If cmsg parsing, allocation, or offset association fails, close all received descriptors and fail the connection; never return a partial group as valid.

For Linux AF_UNIX, derive \`marker_offset\` from the documented stream barrier: \`read_stream_offset + recvmsg_returned_bytes - 1\`. Increment the stream offset by every positive byte count, whether or not ancillary data was present. Reject \`MSG_CTRUNC\`, malformed/unsupported cmsgs and zero-byte ancillary delivery. Validate the full SCM_RIGHTS group before exposing it.

The Xserver input layer records absolute request start/end offsets while parsing. It accepts a group only when its marker is exactly at the first byte of one FD-bearing request and its count matches the request's declared count. It rejects groups in request bodies, on requests that declare no FDs, duplicates, extras and missing groups. This validation is independent of the legacy \`ClientRec.req_fds\` remaining counter.

### 3. Send API: ordered output segments

Do not model outgoing FDs as “attach to the next transport write”. The output layer needs an ordered marker tied to the exact first byte of the reply/request segment that owns the descriptors. Conceptually, a private operation appends \`(reply bytes, FD group)\` as one ordered output segment, or stores an absolute output-stream marker in the per-client output queue.

When flushing:
- write all bytes before the marker without those FDs;
- call \`sendmsg()\` with the FD group when the marker byte is the first byte of the pending stream;
- on EAGAIN before any byte is sent, retain the group and its ownership;
- after a positive sendmsg result, the ancillary group has been transferred with the marker byte; retire the group and continue any partial byte remainder normally;
- on fatal failure or client teardown, close every still-owned local FD exactly once.

A new private DIX helper (for example \`dixWriteToClientWithFds()\`) is preferable to changing the public legacy \`WriteFdToClient()\` contract. Existing DRI3 callers and proprietary NVIDIA DDX must retain their current ABI and behavior. The new HDR extension alone uses the ordered helper until a deliberate, separately reviewed legacy transport fix is justified.

### 4. libxcb request-side prerequisite

The current libxcb source should be fixed or wrapped so an FD group cannot be attached to earlier buffered requests. The minimal safe strategy is to flush all prior queued bytes before staging the group, then atomically stage the group and append its own request while holding the connection's output serialization. Because a flush may release the I/O lock while waiting for a writer, the implementation must re-check and drain any bytes queued by another thread before committing the FD group; it must not leave a race window between the final drain and request append.

An alternative is a request-offset-aware FD marker in libxcb's output queue. Either approach must preserve current API FD ownership rules and handle partial writes, EAGAIN, concurrent writers, queue-full cases and shutdown. Do not document an application-side \`xcb_flush()\` requirement as a workaround unless the library contract explicitly adopts and tests it.

### 5. Scope and compatibility

- Keep these helpers private to Xserver OS/DIX internals and the paired in-tree libxcb implementation until the semantics and tests are stable.
- Do not add mandatory driver callbacks, change \`ScreenRec\`, alter \`PRIVATE_LAST\`, or require proprietary NVIDIA HDR support.
- Existing \`ReadFdFromClient()\` / \`WriteFdToClient()\` remain available for legacy DRI3 paths; any generic Xtrans repair must preserve their established ownership contract.
- No FD support, no verified stream-boundary support, queue allocation failure, truncation or any ambiguous state means HDR handoff unavailable for that connection. Legacy SDR/Composite behavior continues.

### 6. Implementation order once explicitly authorized

1. Build a small AF_UNIX stream reproducer for ancillary marker offsets, pipelined X requests, read-ahead, and multiple SCM_RIGHTS groups. Confirm Linux behavior and document platform assumptions.
2. Add Xtrans receive-side offset groups, strict cmsg/MSG_CTRUNC handling, allocation-failure propagation and transport tests.
3. Add output byte-marker ordering and a private DIX ordered-FD reply helper; test buffered earlier output, two replies, partial writes and EAGAIN.
4. Fix or coordinate libxcb request-side ordering and add a regression test with a prior buffered request before an FD-bearing request.
5. Add an X server/XCB round-trip extension test for valid, malformed and adversarial FD placement/count cases.
6. Only then freeze the HDR Composite XML schema and generated bindings against the proven transport contract.

No source code, protocol XML, generated binding or tests were changed. No implementation was authorized.


## 30.22 — Correction: recvmsg() byte count does not locate SCM_RIGHTS marker

The Linux AF_UNIX/SOCK_STREAM regression test added in X11Libre/xserver PR #4230
invalidates the marker-offset formula proposed in section 30.20.

The reproducer performs an ordinary `write("prior", 5)`, followed by
`sendmsg("Mtail", 5, SCM_RIGHTS)`. A single `recvmsg()` with a sufficiently
large iovec returns all ten bytes (`"priorMtail"`) together with the ancillary
FD record. Therefore `read_offset + recvmsg_returned_bytes - 1` identifies the
last byte returned (`l`), not the first byte of the FD-bearing request
(`M`). The ancillary record does not provide an offset within the returned
byte range.

**Supersedes the receive-side marker-offset derivation in section 30.20.**
Do not implement or rely on that formula. The test is now the executable
evidence for this correction; the earlier prose describing the SCM_RIGHTS
barrier was insufficient to derive a byte offset from a coalesced read.

The required contract remains unresolved: Xtrans must associate every
received FD group with the exact request boundary, but this cannot be inferred
from the current `recvmsg()` byte count alone. Investigate and test a framing
strategy that can unambiguously recover the marker position (including
read-ahead, partial requests, BIG-REQUESTS and pipelining), or use a transport
design that carries the association explicitly. Do not freeze the extension
wire ABI or advertise HDR FD handoff until this is proven.

PR #4230 currently contains the Linux socketpair regression test. PR #4231
currently rejects `MSG_CTRUNC`; it does not solve request-scoped marker
association or the separate `appendFd()` allocation-failure path.

No Xserver implementation or protocol XML is authorized by this correction.

## 30.23 — DRI3 compatibility review: FIFO FD association, not byte offsets

The existing DRI3 path materially changes the implementation recommendation in sections 30.20–30.21. Do not treat exact byte-offset recovery as a prerequisite for all FD passing, and do not replace the established Xtrans FIFO mechanism for legacy callers.

### What already works

Current Xserver master `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89` uses a connection-wide FIFO in `os/Xtranssock.c`:

- `_XSERVTransSocketRead()` receives ancillary data with `recvmsg()` and appends each received descriptor to `recv_fds`.
- DRI3 request handlers call `SetReqFds(client, N)` and then consume exactly the expected number of descriptors through `ReadFdFromClient()`. Examples include `proc_dri3_pixmap_from_buffer()`, `proc_dri3_pixmap_from_buffers()`, and `proc_dri3_fence_from_fd()`.
- For replies, DRI3 calls `WriteFdToClient()` immediately before emitting the corresponding reply. Xtrans queues the descriptor(s), then attaches the queued FIFO to the next socket write via `sendmsg()`.

This explains why the absence of an ancillary byte offset in a batched `recvmsg()` does not by itself break DRI3: the receiver consumes descriptors in stream/protocol order when it reaches a request that declares FDs. The protocol's per-request FD count and the ordered request/reply flow provide the association used by the established implementation.

### Limits and remaining risks

This is an established compatibility contract, not proof that every malformed or adversarial sequence is validated exactly:

- `ClientRec.req_fds` is an expected-to-consume counter, not a count of the descriptors received for that request. `SetReqFds()` currently logs a mismatch and overwrites the counter.
- Xtrans stores individual descriptors in a flat FIFO; it does not retain ancillary group boundaries or request offsets. A receive-side allocation failure currently closes the descriptor but does not fail the read.
- `appendFd()` returns void. On send queue allocation failure it closes the FD, while `_XSERVTransSocketSendFd()` still reports success. This violates the useful success/failure contract expected by callers.
- The server output path queues FDs before writing the reply. The normal `WriteToClient()` path flushes output, but if a previous flush left buffered bytes after EAGAIN, a later FD-bearing reply may share that pending output buffer. This needs a targeted backpressure test before claiming the legacy reply ordering is fully robust.

### Revised HDR direction

HDR should initially follow the same proven DRI3-style ordered FIFO model: declare the exact FD count in each request/reply, queue descriptors in order, consume them only from the corresponding handler, and preserve the existing `ReadFdFromClient()` / `WriteFdToClient()` behavior for legacy users.

Do not require per-byte marker offsets or introduce a second transport API unless a concrete HDR use case demonstrates that FIFO ordering is insufficient. Do add regression coverage for multiple adjacent FD-bearing requests, ordinary requests between them, read-ahead, mismatched counts, unexpected extra groups, and output backpressure. Keep any generic Xtrans hardening additive and compatibility-tested.

Sections 30.20–30.21 are superseded where they prescribe exact receive marker offsets as a universal requirement or propose replacing the legacy FIFO API. Section 30.22 remains correct only in its narrow statement that a coalesced `recvmsg()` byte count does not reveal the marker's exact byte offset.


## 30.24 — Xtrans FD queue allocation failure hardening (PR pending)

Xserver PR [#4232](https://github.com/X11Libre/xserver/pull/4232) proposes an additive repair for the existing FIFO implementation:

- `appendFd()` returns `-1` with `ENOMEM` when queue-node allocation fails and does not close the descriptor. This preserves caller ownership on a failed send-queue operation.
- `_XSERVTransSocketSendFd()` propagates the result instead of reporting success after a failed append.
- On receive-side append failure, Xtrans closes the descriptor that failed to queue, all remaining descriptors in that `recvmsg()` ancillary data, and all descriptors already queued for the connection; the read fails with the original `ENOMEM` rather than returning bytes with an incomplete FIFO.
- Linux unit tests use the real Xtrans local transport entry points and linker-wrapped `malloc()` to fail the first send append and the second append in a multi-FD receive. They check caller ownership on send failure, closure of every received FD (including a previously queued FD), and an empty receive FIFO after failure.

This is proposed, not merged or fully validated yet. PR #4232 is draft; no local Xserver build/test has been run. Initial exact-head workflow 45881893934 found a `-Wmissing-prototypes` error for `__wrap_malloc`; commit `f8d278e9711f3a3750d802cb5e5a7855ae514d9f` adds the missing prototype. A fresh exact-head CI run had not yet appeared at the last check. Check all build/test jobs on the corrected head before treating the fix as verified. It is separate from PR #4231's `MSG_CTRUNC` handling, and both modify `os/Xtranssock.c`; reconcile/rebase if both are accepted.


## 30.25 — Signed-Off-By CI permission diagnosis

The failing `Check Signed-Off-By` job on #4230, #4231 and #4232 is not simply an unrelated infrastructure failure. The action logs show it enumerated the PR commits and then failed with `Resource not accessible by integration`. Inspection of `live627/check-pr-signoff-action@v1` shows it reads PR metadata/commits and, when unsigned commits are found, posts a PR comment. The workflow currently grants only `contents: write`; the sign-off job lacks permission to create that comment.

Draft Xserver PR [#4233](https://github.com/X11Libre/xserver/pull/4233) grants `pull-requests: write` only to the sign-off job. Exact-head workflow run 45882365691 was queued at the last check. This should allow the action to report DCO violations correctly. The commits in the current draft PRs may themselves lack valid `Signed-off-by` trailers; do not merge until the repaired action runs and the actual DCO check passes. This workflow repair does not waive DCO.


## 30.26 — DCO sign-off applied to Xtrans follow-up PRs

The owner explicitly authorized applying their DCO sign-off to these contributions. The sign-off identity is verified from existing X11Libre/xserver commits:

`Signed-off-by: Enrico Weigelt, metux IT consult <info@metux.net>`

Replacement PRs #4234–#4237 each contain one consolidated commit with this trailer. Their Git trees were verified identical to the respective original PR heads, and each replacement commit has the same master parent `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89`. Original PRs #4230–#4233 remain open pending replacement CI and DCO verification. This records the sign-off authorization and publication, not a claim that CI or review has passed.


## 30.27 — Request-bounded receive candidate for HDR-only FIFO validation

**Status: design candidate; not an approved wire ABI or implementation authorization.** This section records the request-bounded alternative that supersedes the earlier exact-marker-offset proposal for the HDR receive path. It preserves the established connection-wide FD FIFO used by DRI3.

### Evidence and prerequisite

- The Linux AF_UNIX/SOCK_STREAM tests in Xserver PR #4230 show that a large recvmsg() may coalesce ordinary bytes preceding an FD-bearing sendmsg() with the entire FD-bearing payload. The returned byte count therefore cannot identify the ancillary marker's exact offset within that byte range; see section 30.22.
- Xserver PR #4232 adds a private _XSERVTransGetLastReadFdCount() candidate. It reports the number of descriptors received during the immediately preceding Xtrans read, resets on each read and clears on read failure. Its live test observes counts 0, 2, 1, 0 across an ordinary request, a two-FD first partial-header read, a second one-FD partial-header read and the body.
- The API is not merged yet. This candidate depends on that per-read signal and on the existing FIFO remaining ordered.

### Candidate receive rule

For negotiated HDR clients only, the server may disable request read-ahead and read exactly one request at a time:

1. Enable the mode only after a compositor-acquisition round-trip barrier. Refuse negotiation if bytes beyond the negotiation request are already buffered; already-read-ahead bytes cannot be unambiguously reassociated.
2. At the start of each request, reset a private per-connection request_read_index and request_fd_count.
3. In ReadRequestFromClient(), cap each positive transport read to the exact remaining bytes needed for the current parse stage (needed - gotnow), including the normal four-byte xReq header, the BIG-REQUESTS extended-length header when present, and the remaining request body. Do not read into the next request. The first read may cover the complete core header; it need not be reduced to one byte.
4. Immediately after each positive Xtrans read, obtain _XSERVTransGetLastReadFdCount(). A nonzero group is permitted only on the first positive read at the request boundary. Record that count; reject any later nonzero count during a partial header, BIG-REQUESTS header or body. A group on a request that does not declare FDs is also rejected.
5. EAGAIN and zero-byte reads do not advance request_read_index. Existing BIG-REQUESTS length parsing remains authoritative.
6. Once the full request is assembled, pass the recorded actual FD count to the request handler. The handler validates it against the request's declared fd_count before consuming the existing FIFO through the established ReadFdFromClient() ownership path. Missing, extra, duplicate or late groups fail closed.
7. Reset the per-request state only after the request has been validated and dispatched or rejected.

This relies on the receiver beginning exactly at the current request boundary and not reading ahead. The Linux AF_UNIX/SOCK_STREAM regression now also checks a recvmsg() buffer larger than two consecutive FD-bearing sendmsg() payloads: the first recvmsg() returns only the first sendmsg() payload and its ancillary group, and the next recvmsg() returns the second payload and group. Thus separate SCM_RIGHTS groups remain visible on separate reads even when the requested buffer is larger. Ordinary bytes preceding an FD-bearing sendmsg() can still coalesce with that sendmsg() payload; the no-read-ahead rule ensures those preceding bytes, if any, belong to the same current request. The association is request-level, not an inferred byte offset within the read. No extra one-byte probe is required.

### Scope and compatibility

- Apply the bounded-read mode only to the explicitly negotiated HDR client path.
- Keep ordinary clients and legacy DRI3 on the current read-ahead and FIFO behavior.
- Do not change the public Xtrans or DRI3 APIs for this candidate; the per-read getter remains private.
- Do not infer request-scoped grouping from the flat FIFO alone. The handler must compare the first-read count with the request-declared count before consuming descriptors.
- Output-side FD ordering remains a separate unresolved issue; this section does not authorize or solve it.

### Required tests

- Ordinary request followed by one FD-bearing request, both pipelined by the client.
- FD-bearing request whose header arrives in multiple partial reads; the FD group must appear only on the first positive read.
- A second FD group attached to a later partial header read must be rejected.
- FD group attached to a request body or a request declaring zero FDs must be rejected.
- BIG-REQUESTS header split across reads, with the FD group on the first request byte.
- Missing, extra and mismatched FD counts; multiple consecutive FD-bearing requests; ordinary requests between them.
- Negotiation barrier with and without pre-buffered bytes beyond the negotiation request.
- EAGAIN between partial reads; no state advancement on EAGAIN or zero-byte reads.
- Regression proving legacy DRI3 and ordinary-client read-ahead behavior is unchanged.

No Xserver request-parser code, protocol XML, generated binding or libxcb code is changed by this design candidate. Owner approval is still required before implementation.


## 30.28 — Output-side FD association hazard in the current DIX/Xtrans path

**Status: confirmed source-level hazard; proposed repair not yet approved or implemented.** This section records a separate prerequisite for any HDR reply that carries SCM_RIGHTS. It does not change the legacy DRI3 contract.

### Current source behavior

Reviewed against `X11Libre/xserver:master` at `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89`, primarily `os/io.c`:

- `WriteFdToClient()` (around lines 489–499) only calls `_XSERVTransSendFd()`. It does not associate the queued descriptors with a particular reply byte offset or output-buffer segment.
- `dixWriteToClient()` appends reply bytes to the client's existing `ConnectionOutput` buffer and may then call `FlushClient()`.
- `FlushClient()` (around lines 939–1016) sends the output buffer from its current beginning through `_XSERVTransWrite()`. On EAGAIN it retains the unwritten suffix in `oc->output` and returns 0, not an error. On a successful flush it frees/recycles the output buffer and sets `oc->output = NULL`.
- Consequently, if earlier ordinary output remains buffered after EAGAIN, a later `WriteFdToClient()` followed by `WriteToClient()` can cause the queued FD group to be attached to the next transport write containing those earlier bytes, rather than to the first byte of the intended FD-bearing reply. This is a stream-ordering/association hazard, not a descriptor ownership issue.

### Required semantics for an HDR-specific send path

The HDR path must bind the FD group to the exact reply segment and preserve that association across short writes, EAGAIN, retry and teardown. It must not depend on “the next transport write” unless it has first proved that the next write begins with the intended reply and cannot be interleaved by callbacks or other output.

A possible minimal mitigation to investigate is:

1. Before staging any FD, attempt to flush all prior client output.
2. Treat the operation as BUSY/WOULD_BLOCK if any prior output remains pending after that flush. Do not queue or transfer the new FDs in that case.
3. Only after proving the old output queue is empty, stage the FD group and immediately append/flush the corresponding reply under a non-interleavable DIX operation.
4. Define what happens if allocation fails after the FD group is staged, if the transport returns EAGAIN before sending any reply byte, or if a short send transfers ancillary data with only a prefix of the reply.
5. On teardown/fatal failure, close every descriptor still owned by the server exactly once; on retry, never duplicate or lose the group.

This is only a candidate, not yet demonstrated safe. In particular, audit `FlushCallback` reentrancy, output-buffer allocation/resize paths, any intervening writes between FD staging and reply emission, and whether the transport API's ancillary ownership semantics are sufficient to resume after a partial send. A cleaner long-term design is an ordered output segment API that stores reply bytes and the FD group together and advances both as one queue entry.

### Required regression coverage

- Queue ordinary reply/event bytes, force a partial write followed by EAGAIN, then attempt an FD-bearing reply; verify the ordinary bytes arrive first without FDs.
- Retry after writable notification; verify the FD group is delivered exactly once with the first byte of the intended reply.
- Exercise EAGAIN before any reply byte is sent and after a positive short send.
- Exercise multiple adjacent FD-bearing replies with ordinary events between them.
- Force output-buffer allocation/resize failure after the send operation is prepared.
- Exercise client teardown with a queued-but-unsent group and verify each FD is closed exactly once.
- Exercise FlushCallback or any permitted reentrant output path to prove no unrelated bytes can slip between FD staging and reply emission.
- Verify the legacy DRI3 `WriteFdToClient()` path remains unchanged unless a separate compatibility fix is deliberately reviewed.

Do not claim the existing `FlushClient()` return value proves output drained: EAGAIN returns 0 while leaving `oc->output` and its pending byte count live. The implementation must inspect the queue state or use a stronger result contract. No HDR send helper, Xserver code or test was changed by this design note.


## 30.29 — Transport confirmation of next-write FD attachment

Follow-up source audit of `X11Libre/xserver:master` `os/Xtranssock.c` confirms the lower-level behavior behind section 30.28:

- `_XSERVTransSocketSendFd()` appends descriptors to the connection's `send_fds` list and returns success after calling `appendFd()`.
- `_XSERVTransSocketWrite()` checks that list and, when non-empty, builds one SCM_RIGHTS control message containing the queued descriptors and calls `sendmsg()` with the entire byte range passed by DIX.
- If `sendmsg()` returns a positive byte count, the queued descriptors are discarded from the send list even if the byte count is shorter than the requested reply. This is consistent with ancillary data being transferred with the first successfully sent byte; the remaining reply bytes continue later without resending the FDs.
- If `sendmsg()` fails with EAGAIN before sending bytes, the descriptors remain queued for the next transport write.
- The current `appendFd()` allocation failure path closes the FD but returns no error; `_XSERVTransSocketSendFd()` nevertheless returns 0. The proposed #4232 work is intended to repair this distinct queue-allocation contract.

Combined with DIX's retained output buffer, the failure mode is concrete: a queued FD group may be delivered with the first successfully written prefix of an older pending output buffer. If the first retry gets EAGAIN, the group remains queued and may attach on a later flush; if a later sendmsg succeeds with a short positive write, the group is consumed with that prefix, even if it is not the intended reply.

This further confirms that a “flush first, then queue FDs” mitigation must prove the old output is fully drained before staging the descriptors, and must ensure no other output can be emitted before the target reply. The long-term ordered-segment API remains the safer abstraction. This is source inspection only; no dynamic DIX regression or implementation change has been made.


## 30.30 — Existing Xserver reply call-site inventory for queued FDs

A current-master search for `WriteFdToClient()` found the following in-tree call sites outside the implementation itself:

- DRI3: `dri3_send_open_reply()`, `proc_dri3_buffer_from_pixmap()`, `proc_dri3_fd_from_fence()`, and `proc_dri3_buffers_from_pixmap()` in `Xext/dri3/dri3_request.c`.
- RandR leases: `ProcRRCreateLease()` in `Xext/randr/rrlease.c`.
- MIT-SHM FD passing: `ProcShmCreateSegment()` in `Xext/shm/shm.c`.

These handlers queue FDs before emitting their corresponding reply. This confirms that the generic next-write contract is relied upon by existing protocols, not just a hypothetical HDR extension. It does **not** by itself prove a user-visible failure under backpressure; the DIX output-buffer/EAGAIN regression still needs to demonstrate the association behavior. Do not silently change the legacy contract in the HDR work. Any generic repair requires its own compatibility review and tests for all existing call sites. HDR should use an explicitly ordered private helper until a generic fix is justified.


## 30.31 — Narrowed receive-side Xtrans prerequisites; outbound queue work deferred

The owner reviewed the scope of PRs #4231 and #4232 and requested that they contain only changes justified by the HDR FD design. The current split is:

### PR #4231 — general truncated-ancillary fail-closed fix

- Current head after rebase onto Xserver master `21d70661f216140a6080882b01d2d7bbf20191e4`: `4bb84c5e5fa9e9dc60a113d3c60149205a269fa7`.
- On `MSG_CTRUNC`, close every descriptor actually installed from the truncated control buffer and fail the transport read with `EMSGSIZE`.
- This is not needed for compliant HDR clients sending small, valid groups; it is a general Xtrans correctness/security hardening that prevents an incomplete ancillary group from entering the connection FIFO. Keep it as a separately justified generic fix, not as an HDR-specific architectural requirement.
- PR title/body now describe the actual behavior and regression rather than suggesting this is test-only.
- Exact-head CI run `46012395834` was queued at the last check; no local build/test or merge is claimed.

### PR #4232 — minimal receive-side HDR prerequisite

- Current head: `6ef3a93ef2a0b43d4fc9d77bf9342143d8d12a37`, stacked on #4231.
- Exposes the count of SCM_RIGHTS descriptors delivered by the immediately preceding Xtrans read, resetting it for each read. This is the signal needed by the request-bounded HDR receive candidate.
- Handles receive-queue allocation failure explicitly: fail the read, close previously queued descriptors and all remaining descriptors in the current ancillary group, clear the queue and reset the count.
- Adds the focused receive-count and receive-allocation-failure tests to Meson's unit source list and the unit runner. The malloc fault injector is now linked with `-Wl,-wrap,malloc`; the original broad PR version had the test file unregistered and its malloc wrapper inactive, so its earlier green CI run did not validate those tests.
- No `SendFds()` API, no atomic multi-FD send queue, no `WriteFdsToClient()`, and no DRI3 batch-send conversion remain in this PR.
- The existing outbound FD queue remains unchanged. Send-side allocation error propagation is deferred because the HDR receive-side design has not selected an outbound FD transport, and changing the existing DRI3 multi-FD reply path safely requires a separate atomicity/ownership design.
- Exact-head CI run `46013405746` was queued at the last check. No local build/test or merge is claimed.

### PR #4233 and current base

- Xserver master is now `21d70661f216140a6080882b01d2d7bbf20191e4` (the #4239 modesetting driver-order fix).
- Owner rebased #4233 onto this master. Exact head `d42037bb87537b3592a65eb897e0e08d430a04a2` changes only the `check-sign-off` job permission to `pull-requests: write`; the permission remains job-scoped. Exact-head run `46011658495` was queued at the last check.
- #4230 and #4240 still have their earlier base `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89` and need rebase/current-head CI refresh before merge consideration.
- All these PRs remain Draft/open/unmerged. Do not treat queued runs or prior-head green runs as current validation.


## 30.32 — #4232 unstacked from the generic MSG_CTRUNC fix

**Supersedes the #4232 parent/head relationship stated in section 30.31.** After deciding that #4231 is useful generic hardening but not a strict HDR prerequisite, #4232 was rebased directly onto current Xserver master so the two changes can be reviewed and merged independently.

- #4231 remains at `4bb84c5e5fa9e9dc60a113d3c60149205a269fa7`, based on master `21d70661f216140a6080882b01d2d7bbf20191e4`.
- #4232 is now at `466677ef815294c1a43f56a02def3b02e70c3217`, also based directly on the same master. Its diff contains only the per-read FD count, receive queue allocation failure handling and registered tests. It does not contain #4231's `MSG_CTRUNC` handling and has no dependency on #4231.
- #4232 exact-head Actions run `46013779628` was pending at the last check; #4231 run `46012395834` was queued.
- #4233 remains rebased to the same master at `d42037bb87537b3592a65eb897e0e08d430a04a2`; run `46011658495` queued.
- All remain Draft/open/unmerged. No local build/test is claimed.


## 30.33 — DIX treats Xtrans receive errors as fatal

Current Xserver master `21d70661f216140a6080882b01d2d7bbf20191e4` `os/io.c:ReadRequestFromClient()` converts only would-block errors into a normal not-ready/yield path. Any other negative `_XSERVTransRead()` result is returned as a fatal read error to request processing. Therefore #4231's `EMSGSIZE` and #4232's `ENOMEM` abort the client read path; the server does not continue parsing later requests while retaining a partial ancillary FD queue. This is source-level confirmation, not a local runtime test.


## 30.34 — Xserver C style, receive-queue cleanup and refreshed PR heads (2026-11-27)

Owner-wide Xserver C conventions are recorded in `decisions/2026-11-27--xserver-coding-style.md`: declare variables close to first use where practical; brace all control-flow bodies; keep function return type and name on the same line. Applied to newly added helper/test functions in #4231 and #4232.

Current Xserver master is `325ba5ebb80ed97bb5387ec7b6f69d38bc40f8bb` (includes #4233).

### PR #4231 — truncated SCM_RIGHTS

- Head: `6cd70b3a33f0b934f1dc492b158b3fa91ea0fa3e`; one signed-off commit, based directly on current master.
- In addition to closing descriptors installed from the truncated control buffer, the error path now discards and closes descriptors already present in the connection receive queue. This makes the failed read immediately fail-closed instead of depending solely on eventual connection teardown.
- Regression test now seeds a previously queued FD before sending 129 descriptors, then verifies both the prior queued FD and descriptors installed by the truncated recvmsg are closed.
- Exact-head Actions run `46022322395` was pending/queued at the latest poll.

### PR #4232 — receive count and allocation failure

- Head: `909a70fd4b4d03a29a60edeb24dd26cff290b31b`; one signed-off commit, based directly on current master and independent of #4231.
- `appendFd()` remains in the code only for the existing send queue call from `_XSERVTransSocketSendFd()`. The old receive-queue use is replaced by `appendRecvFd()`, whose distinct error contract lets the caller close the complete failed receive group and clear the whole queue without changing send-path ownership semantics.
- Added a regression test for the existing local Xtrans connection-close cleanup: a received FD intentionally left queued must be closed by `_XSERVTransClose()`.
- DIX request-boundary cleanup is separate: `ReadRequestFromClient()` drains any remaining `client->req_fds` through `ReadFdFromClient()` and closes them. This path is unchanged and was source-reviewed; the new Xtrans unit test covers connection teardown, not the DIX request-completion path.
- Exact-head Actions run `46022152207` was pending/queued at the latest poll.

Both PRs remain Draft/open/unmerged. CI is not green yet; no local build or test run is claimed.


## 30.35 — Refresh and review of remaining HDR/Xtrans PRs (2026-11-27)

Current Xserver master remains `325ba5ebb80ed97bb5387ec7b6f69d38bc40f8bb`. The two PRs previously based on the older `d439c01f...` have now been reconstructed as single-commit branches directly on current master:

- **#4230** head `ac72f4d7dcfdfc6a6e4d2922a28e2cc3db4e3cdb`, exact-head run `46023298662` pending. The Linux AF_UNIX framing test remains a separate kernel-behavior regression. Applied the Xserver C style rules to its new function definitions and braced the remaining loop body.
- **#4240** head `2019df16d73b7061a8fff8b2791803e5ec355bad`, exact-head run `46023127915` queued. EDID length-bound parsing, extension traversal guards, CTA data-block bounds, and DDC/modesetting size-aware parser integration are retained. Applied the C style rules to new/modified helper definitions and the modified CTA iteration loop; corrected the `xf86ParseEDID()` parameter documentation to refer to `pScreen`.

### Current exact-head CI

| PR | Head | Actions run | Latest observed state |
|---|---|---:|---|
| #4230 | `ac72f4d7...` | `46023298662` | pending |
| #4231 | `6cd70b3a...` | `46022322395` | queued/in progress |
| #4232 | `909a70fd...` | `46022152207` | queued/in progress |
| #4240 | `2019df16...` | `46023127915` | queued |

All four PRs remain Draft/open/unmerged. Do not rely on successful runs from superseded heads.

### #4240 review notes

- The new `rawDataLen` member is appended to the public `xf86Monitor` structure; existing member offsets remain unchanged, but this is an ABI-visible structure-size extension. The workflow's `abi-changes-check` is pending and must be inspected before treating the PR as ready.
- Size-aware parsing copies the supplied EDID bytes into the returned monitor allocation, allowing DDC and modesetting callers to free their input buffers safely.
- The legacy pointer-only `xf86InterpretEDID()` / `xf86InterpretEEDID()` contract remains explicitly documented as requiring storage for all advertised extensions; `rawDataLen == 0` preserves that legacy behavior.
- DIX/Xtrans and EDID changes have not been locally built or run in this session. CI remains the current validation source.


## 30.36 — #4231 regression-test correction after CI failure (2026-11-27)

- #4231 exact head is now `6e7a8004d053534578e5d976b4e91d45c395b3c5`, based on current master `325ba5ebb80ed97bb5387ec7b6f69d38bc40f8bb`.
- Previous exact-head run `46022322395` exposed one real unit-test failure: `test/xtrans-fd-trunc.c:send_fds()` used the full 129-FD control-buffer length even when sending the one-FD seed message. The unused trailing control bytes could be interpreted as another malformed cmsghdr, so `sendmsg()` failed.
- Fixed the helper to set `msg_controllen = CMSG_SPACE(count * sizeof(int))` for each message. The 129-FD test still uses the full control buffer; the prior-FD seed now uses the correct one-FD control length.
- New exact-head Actions runs `46023742549` and `46023735465` were pending at the latest poll. The old run's Ubuntu unit failure is superseded by this correction; do not treat the new head as green until its own CI completes.
- #4232 run `46022152207` continued with Ubuntu, Hurd and other jobs in progress; #4240 run `46023127915` still had ABI/build jobs queued. #4230 run `46023298662` remained queued/in progress.


## 30.37 — Owner priority decision: keep Xtrans follow-up low priority (2026-11-27)

The owner explicitly redirected the active work back to HDR and limited Xserver-core changes to those demonstrably required by HDR.

- The exact SCM_RIGHTS marker-offset idea from §30.20 is invalid: a coalesced `recvmsg()` byte count cannot identify the marker's byte position; §30.22 remains authoritative.
- The request-bounded receive approach in §30.27 is only a candidate. It is not approved for implementation and must not trigger general Xtrans/DIX refactoring ahead of a concrete HDR protocol requirement.
- Keep #4230 (Linux transport behavior tests), #4231 (generic `MSG_CTRUNC` hardening) and #4232 (per-read FD count / receive-queue allocation handling) as separate low-priority work. Do not merge or expand them as part of the HDR implementation merely because they may be useful.
- Preserve the existing DRI3 FIFO behavior. Revisit request-bounded receive validation only when the finalized HDR request schema proves that the existing FIFO/counting contract is insufficient. Any future design note must explicitly state that exact byte offsets are not recoverable from a coalesced `recvmsg()` return count.
- Output-side FD ordering is still a separate unresolved issue. Do not implement HDR FD-bearing replies until their ordering/ownership contract is necessary and proven; do not change legacy DRI3 behavior as collateral work.

### Active HDR work

The bounded, length-aware EDID/CTA parser integration in PR #4240 is the current Stage-0 core prerequisite: HDR sink metadata must not be read from truncated or malformed EDID extension buffers. It remains read-only capability discovery; it does not enable output mode selection, KMS metadata signaling, a client protocol, or rendering.

PR #4240 was rebased onto current Xserver master `9b99e420eab37f57ac69a733d809782ed99791fe` as one signed-off commit, head `865d56ccb91e7c202f6a4b8930a1e9493c52fe74`. The diff was verified to contain exactly the six intended files: `hw/xfree86/ddc/ddc.c`, `hw/xfree86/ddc/interpret_edid.c`, `hw/xfree86/drivers/video/modesetting/drmmode_display.c`, `include/edid.h`, `include/xf86DDC.h`, and `test/ddc-tests.c`. The two new exact-head Actions runs, `46045249263` and `46045246277`, were queued at this checkpoint. No merge or local build/test is claimed.

Next: poll those exact-head runs, review any failures, and keep the PR Draft until the owner decides otherwise. After Stage 0, continue design work on output capability/mode policy and the already owner-approved linear BT.2020/D65 working-space semantics. Do not implement open RandR, wire-ABI, compositor-handoff or rendering decisions by assumption. In particular, Stage-1 output policy remains an owner decision gate.


## 30.38 — Modesetting output-property audit for Stage 1 (2026-11-27)

Reviewed current `X11Libre/xserver:master` at `9b99e420eab37f57ac69a733d809782ed99791fe`, primarily `hw/xfree86/drivers/video/modesetting/drmmode_display.c`.

### Confirmed current behavior

- `drmmode_output_create_resources()` exposes DRM connector range and enum properties as RandR output properties.
- `drmmode_property_ignore()` discards every `DRM_MODE_PROP_BLOB` property. Therefore the connector's `HDR_OUTPUT_METADATA` blob is not exposed through this generic property path.
- The generic RandR setter `drmmode_output_set_property()` applies range/enum values through `drmModeConnectorSetProperty()`; it does not construct an atomic request, does not include related connector/CRTC state in one transaction, and currently ignores the ioctl's return value before reporting success.
- The dedicated atomic connector-property table in `drmmode_output_init()` currently contains only `CRTC_ID`. `connector_add_prop()` and the existing atomic modeset path provide a suitable internal mechanism, but no `Colorspace`, `max bpc` or `HDR_OUTPUT_METADATA` entry is registered or committed.
- The driver already has property-blob creation and atomic-commit patterns for mode blobs and CRTC CTM. Those are implementation precedents, not HDR support.

### Consequence

The current modesetting driver does not provide a complete HDR output configuration/signaling path. A generic RandR property being visible is not proof that the corresponding atomic-only DRM property is applied successfully. In particular, HDR output metadata must be represented as a DRM property blob and committed atomically with the relevant connector/CRTC state; it must not be confused with the sink's EDID metadata.

### Candidate implementation boundary (not yet authorized)

Keep this work in the modesetting DDX rather than changing generic Xserver core APIs:

1. Discover the connector properties by name and validate their DRM property type/enum values/ranges at connector initialization.
2. Keep explicit per-output requested state for colorspace and max-bpc; keep final-frame HDR metadata as a distinct, compositor-controlled value, not copied from EDID.
3. Build the HDR metadata blob and add it, together with the selected colorspace/max-bpc and existing connector/CRTC properties, to one atomic request. Handle blob lifetime across commit, failure and connector hotplug.
4. On TEST_ONLY/commit failure, preserve the last valid configuration and expose/report failure; never report RandR success when the KMS operation failed.
5. Keep unsupported properties absent and preserve the existing SDR configuration. Do not set HDR metadata merely because the sink advertises HDR capability.

### Owner decision gate

The RandR output-configuration model and the API that supplies final composed-frame metadata remain open under §9.2/§9.3. Before implementation, the owner must select whether output colorspace/max-bpc are configured through explicit RandR properties or a versioned color-management request, and how the compositor supplies final-frame metadata. No code or property ABI is changed by this audit.

## 30.39 — Atomic output-property integration points (2026-11-27)

Follow-up source audit against `X11Libre/xserver:master` at
`ba6a3b9ede108bf3538cf7657446d2371b89221b`, focused on the existing RandR
output-property and modesetting atomic-commit paths. This is source evidence
and design guidance only; no implementation or output-property ABI is
authorized here.

### Verified current behavior

- `drmmode_property_ignore()` discards every `DRM_MODE_PROP_BLOB`, so the
  generic RandR property path cannot expose `HDR_OUTPUT_METADATA`.
- `drmmode_output_create_resources()` exports generic DRM range and enum
  properties as RandR properties. `drmmode_output_set_property()` applies
  those values with `drmModeConnectorSetProperty()`, ignores the ioctl return
  value, and reports success. This is not a transactional atomic modeset path.
- `drmmode_output_get_property()` currently returns success without reading
  back a value; the generic property cache is therefore not a reliable source
  of effective KMS state.
- The atomic connector-property table in `drmmode_output_init()` currently
  registers only `CRTC_ID`. The `connector_add_prop()` helper and
  `drmmode_crtc_set_mode()` already provide an atomic request path that
  includes connector, CRTC and primary-plane state, including TEST_ONLY
  validation before a real modeset commit.
- Separate atomic transactions also exist for DPMS (`drmmode_set_dpms()`)
  and output disable (`drmmode_output_disable()`). They currently add
  connector `CRTC_ID` and CRTC/plane state, not colorspace, max-bpc or HDR
  metadata.
- CRTC CTM is currently applied through `drmModeObjectSetProperty()` in
  `drmmode_set_ctm()`, separately from the modeset transaction. This is a
  precedent for existing color controls, but not a sufficient model for
  transactionally switching an HDR output mode and its metadata.

### Design consequences

1. Do not expose the DRM `HDR_OUTPUT_METADATA` blob through the existing
   generic RandR DRM-property loop. It needs typed validation, blob creation
   and explicit lifetime handling.
2. If the owner selects RandR as the user-facing output-configuration API,
   stage requested colorspace/max-bpc state in the modesetting DDX and apply
   it through the same atomic request as the relevant connector/CRTC/plane
   state. Do not use the current generic `drmModeConnectorSetProperty()`
   setter as the HDR implementation.
3. Treat the final-frame metadata blob as separate state from sink EDID
   capabilities and from source-window Color Descriptions. It must be supplied
   by the selected composition/output policy, validated, and committed with
   the matching output mode.
4. Define explicit clearing behavior when leaving HDR, disabling an output,
   losing the metadata source, or hot-unplugging. In particular, an old
   `HDR_OUTPUT_METADATA` blob must not remain attached after switching back
   to SDR merely because a later atomic request omitted that property.
5. A failed TEST_ONLY or real commit must leave the previous effective state
   intact and must not report RandR success. Requested state and committed
   state therefore need to be distinguishable; do not update the public
   property value before a successful commit.
6. Every atomic path that can change connector/CRTC association or disable an
   output must preserve or deliberately clear the staged color properties.
   Cover normal modesets, DPMS, output disable, hotplug/reprobe, and cloned
   outputs. Connector properties are per output, while multiple connectors
   may share one CRTC.

### Required tests before implementation

- Property discovery with absent, wrongly typed, immutable, or unsupported
  Colorspace/max-bpc/HDR metadata properties.
- TEST_ONLY rejection and real atomic-commit failure, with requested and
  committed state remaining consistent.
- HDR-to-SDR transition clears the metadata blob; output disable and hotplug
  do not retain stale blob IDs or property values.
- DPMS and ordinary mode changes preserve the selected state when appropriate.
- Cloned outputs with different sink capabilities do not accidentally share
  an invalid output transform or metadata state.
- Blob creation/destruction and replacement under success, failure and
  teardown, with no premature destruction while a commit may still reference
  the blob.
- Legacy generic RandR properties and existing SDR modesetting behavior remain
  unchanged when the HDR feature is absent or not negotiated.

### Owner decision gate remains open

The user-facing output configuration model (RandR properties versus a
versioned color-management request) and the authority/source for final composed
frame metadata are still unresolved. This audit narrows the internal
modesetting integration point but does not choose either API. No Xserver code
or RandR property ABI was changed.


## 30.40 — ReleaseBuffer receive semantics follow the existing DRI3 FIFO (2026-11-28)

This section resolves the receive-side conflict between the provisional strict-count wording in §§30.17–30.21 and the owner priority decision in §30.37. It does not authorize Xtrans/DIX refactoring.

- HDR v1 uses the existing connection-level Xtrans receive-FD FIFO and the established DRI3/SHM request-handler pattern. A FENCED ReleaseBuffer declares one FD and calls SetReqFds(client, 1) before ReadFdFromClient(); NO_USE declares zero and consumes none. The request's fd_count exists to describe the XCB list-of-FD field and to validate the mode/count pair.
- ClientRec.req_fds is an expected-to-consume counter, not a count of descriptors actually received for the current X request. The current FIFO does not retain request association, so the handler cannot prove that the peer sent exactly the declared number, nor reliably reject surplus descriptors at that request boundary. Do not describe fd_count as actual transport validation or as a security boundary.
- The v1 contract therefore follows the existing DRI3 trust model: a conforming local compositor sends exactly the declared FD group. The server validates the declared mode/count pair, consumes the expected descriptors, and closes any expected-but-unconsumed descriptors through normal request cleanup. This does not add protection against a malicious or malformed peer that injects surplus ancillary FDs; such a peer can desynchronize its own connection-level FIFO. The compositor claim/authorization model remains a separate security gate.
- Do not implement request-bounded receive, marker-offset accounting, or generic Xtrans changes for HDR now. The marker-offset inference described in §30.20 is invalid for coalesced reads; §30.22 and §30.37 remain authoritative. If strict per-request surplus-FD rejection later becomes a requirement, it needs a separately approved transport design and dedicated regression coverage before the HDR protocol may claim that guarantee.
- This receive-side decision does not resolve the separate send-side ordering hazard in §§30.28–30.30. Do not implement AcquireBuffer FD-bearing replies until their output ordering and ownership are proven; do not change legacy DRI3 behavior as collateral work.

No Xserver source, Xtrans behavior, XCB XML, generated binding, or wire ABI was changed by this clarification.


## 30.41 — HDR uses the established DRI FD transport model (owner decision, 2026-11-28)

Owner decision: HDR FD transport must follow the existing DRI3 model exactly. DRI has been field-tested for a long time; do not introduce HDR-specific transport safeguards, stricter framing, extra queue layers, request-bounded reads, per-request FD accounting, output-buffer barriers, or special EAGAIN/partial-write handling that DRI does not already use.

- Server-to-client and client-to-server transfers use the same Xtrans connection-level FD queues and the same DIX APIs/patterns as DRI3 (`WriteFdToClient()` / `ReadFdFromClient()` with the request handler's `SetReqFds()` expectation).
- HDR must preserve DRI's ordering, ownership, cleanup and trust assumptions. Do not invent a separate HDR FD transport or claim stronger guarantees than DRI provides.
- The source-level send-path observations recorded during the 2026-11-28 audit are not an HDR-specific blocker. They describe the shared established DRI/Xtrans path. Since HDR is required to use that path unchanged, they do not justify adding extra HDR measures or delaying HDR on a separate transport redesign.
- Do not modify Xtrans/DIX for HDR merely to strengthen FD framing. Any future generic transport change would need its own demonstrated DRI/Xtrans bug, owner approval and compatibility review, independent of HDR.
- Functional HDR tests should exercise the same ordinary FD transfer contract used by DRI3. They must not impose additional transport guarantees beyond the existing DRI model.

No Xserver transport code, XCB XML, generated binding, or separate HDR FD mechanism is authorized by this decision.

## 30.42 — Go-only protocol testbed in go-x11proto (owner direction, 2026-11-28)

`X11Libre/go-x11proto` is the initial client/test-program testbed for HDR protocol work. All test programs and test harnesses in this testbed are to be written in Go. XCB / xcb-proto work is explicitly deferred for now.

- Prototype and validate the HDR wire protocol and client-facing test programs in Go first. Keep protocol definitions and test programs in the Go repository; do not create or modify xcb-proto XML or generated libxcb bindings as part of this phase.
- For FD-bearing operations, the Go testbed must exercise the same Unix-domain `SCM_RIGHTS` semantics and DRI-style association: descriptors are sent with the first bytes of the corresponding X request/reply and consumed in FIFO order through the established connection-level model. Do not add stricter framing or special recovery semantics that the Xserver DRI path does not provide.
- The current `go-x11proto` master implementation uses `net.Conn` and ordinary `Read`/`Write`; the 2026-11-28 source inspection found no existing `ReadMsgUnix` / `WriteMsgUnix` or `SCM_RIGHTS` implementation. FD support is therefore a testbed prerequisite to implement and test in Go, not an already available capability.
- The workspace `go-x11proto` skill currently documents `staging` as the development branch, but that branch was absent from the repository's live refs on 2026-11-28. The observed live branch is `master` at `e2c8cbf10b6d402978ed5d31ea6b9af3993e353e`. Before making code changes, establish a dedicated work branch from the verified live base rather than assuming the stale `staging` ref exists.

No Go implementation or test program was changed by this specification update.
## 30.43 — Owner decision: HDR uses the established DRI3 FD contract; Go testbed (2026-11-28)

The owner explicitly selected the existing, field-tested DRI3 FD-passing behavior for HDR. This supersedes any contrary candidate or recommendation in §30.41 and any earlier wording that made an HDR-specific send/receive hardening step a prerequisite.

- HDR uses the same connection-level Xtrans FD FIFO and the same DIX APIs as DRI3: `SetReqFds()` / `ReadFdFromClient()` for incoming FDs, and `WriteFdToClient()` immediately before the corresponding reply for outgoing FDs. Multi-FD buffer layouts follow the established DRI3 ordering convention.
- Do not add HDR-only request-bounded parsing, per-read FD accounting, output-buffer draining, special flush/retry logic, or a parallel FD transport. Do not modify generic Xtrans/DIX or legacy DRI3 behavior for HDR. The source-level scenario discussed in §30.41 is not an HDR blocker; the owner considers the existing DRI3 contract sufficiently field-tested and directs HDR to use it as-is.
- Do not create additional transport-hardening tests solely for HDR that are not part of the established DRI3 contract. HDR tests should verify the HDR protocol's correct use of the standard FD APIs and normal end-to-end buffer/fence behavior, not impose a stronger transport guarantee than DRI3 provides.
- XCB/xcbproto work is deferred. The protocol experiment and client/test programs will use `X11Libre/go-x11proto`; all prototype and test-program code is Go. The Go library currently has no SCM_RIGHTS support in `proto/core/X11Conn`, so the testbed needs a Go-native FD API compatible with the standard DRI3 send/receive model before it can exercise FD-bearing HDR operations.
- The Go testbed is not a change to the X11 wire contract by itself. Final extension opcodes, request/reply layouts and version negotiation remain subject to the HDR protocol design and owner review. No xcbproto XML or libxcb binding is to be created at this stage.

Implementation boundary: use the existing DRI3 Xserver call pattern; build Go client-side protocol support and executable/integration tests in go-x11proto. Keep Xserver-core changes limited to code demonstrably required for HDR beyond the already established DRI3 APIs.
## 30.44 — Present-to-KMS output metadata integration audit (2026-11-29)

Source audit against `X11Libre/xserver:master` at
`ba6a3b9ede108bf3538cf7657446d2371b89221b`. This records verified integration
points and a design recommendation only. It does not select the public output
configuration API or freeze a protocol/API.

### Verified presentation path

- The modesetting Present hook `ms_present_flip()` in
  `hw/xfree86/drivers/video/modesetting/present.c` calls
  `ms_do_pageflip()` for a real pixmap flip. The Present request serial is
  consumed by the Present core before this DDX hook; the DDX pageflip callback
  receives its internal event ID, not the original client serial.
- `ms_do_pageflip()` in `pageflip.c` queues one flip for each active CRTC.
  `do_queue_flip_on_crtc()` calls `drmmode_crtc_flip()`.
- In atomic mode, `drmmode_crtc_flip()` currently creates an atomic request,
  adds the primary-plane properties through `plane_add_props()`, and commits
  that request with `DRM_MODE_ATOMIC_NONBLOCK`. It does not currently add
  connector colorspace, max-bpc or HDR metadata properties.
- The existing `connector_add_prop()` helper can add a connector property to
  an atomic request. The atomic modeset path already uses it for connector
  state, so the page-flip request is a concrete place where the matching
  connector color state and HDR metadata could be committed with the new
  framebuffer.
- TearFree needs separate handling in the same design: Present may enqueue a
  fake flip with a NULL pixmap. The later physical flip is performed by
  `ms_do_tearfree_flip()`, which also reaches `do_queue_flip_on_crtc()`.
  Metadata must therefore follow the actual physical flip, not be consumed
  merely when the fake Present event is queued.

### Design consequences

1. Keep persistent per-output requested colorspace and max-bpc separate from
   per-frame HDR metadata. Sink EDID capability is neither of these.
2. Apply connector colorspace, max-bpc and the matching HDR metadata blob in
   the same atomic request as the framebuffer/plane state for the physical
   presentation. Do not update metadata in a separate ioctl before or after
   the flip.
3. A compositor metadata update must be associated with the exact Present
   operation/frame. A mutable per-output “latest metadata” slot is unsafe:
   queued or asynchronous flips could otherwise pick up metadata belonging to
   a later frame. A candidate is a new extension request keyed by the
   compositor client, window and Present serial, with Present-core plumbing
   that captures the immutable metadata into the scheduled flip state. An
   alternative is a new extension operation that submits metadata and the
   presentation as one server-side operation. Neither wire/API option is
   selected yet.
4. The captured metadata must survive the multi-CRTC fan-out and TearFree
   deferral. It must be applied on each physical CRTC commit to the connector
   set actually attached to that CRTC. Clone outputs may share one framebuffer
   while retaining per-connector colorspace/max-bpc properties.
5. The same staged output state must be preserved or explicitly cleared by
   ordinary modesets, DPMS, output disable, unflip and hotplug paths, as
   already required by §30.39. A failed atomic commit must not publish the
   new metadata as effective state.

### Remaining validation

Before implementation, trace the Present-core scheduling object from
`present_pixmap()` through flip completion/abort and confirm where a
client/serial-keyed metadata record can be attached without changing the
legacy Present wire ABI. Test normal page flips, queued flips, multi-CRTC
extended desktop, clone outputs, TearFree real/fake flips, unflip, DPMS and
hotplug. Verify DRM blob lifetime across nonblocking commits and abort paths.

The owner has since approved the output-configuration API direction and
final-frame metadata authority (see decisions/2026-11-30--hdr-versioned-output-configuration-api.md,
decisions/2026-12-01--hdr-final-frame-metadata-authority.md and §30.45).
The exact request ABI, metadata/frame token association and mixed SDR/HDR
aggregation policy remain open. No Xserver source code, RandR property ABI,
Present wire ABI or HDR extension wire ABI was changed by this audit.


## 30.45 — Owner decision: final composed-frame metadata authority (2026-12-01)

The owner approved the responsibility split recorded in
decisions/2026-12-01--hdr-final-frame-metadata-authority.md:

- With an explicitly negotiated color-managed compositor, that compositor
  supplies metadata describing the final composed frame.
- The Xserver validates the metadata and owns the KMS submission, associating
  the metadata atomically with the exact physical framebuffer presentation.
- Without that compositor contract, the Xserver supplies metadata only when
  its own output path owns and can determine the final frame semantics. It
  must not infer frame metadata from EDID sink capabilities or an arbitrary
  source window; if semantics cannot be established, use safe non-HDR
  signaling/fallback.
- Dynamic metadata is deferred from v1.

This does not decide the mixed SDR/HDR aggregation or tone-mapping policy,
the exact public request/API, compositor authorization model, frame token or
Present association mechanism, or wire ABI. In particular, it does not
authorize a mutable per-output “latest metadata” slot.

The metadata captured for a frame must follow the actual physical presentation:
queued flips, multi-CRTC fan-out, clone outputs and TearFree fake-to-physical
flip deferral. The KMS metadata blob must be committed atomically with the
framebuffer/plane state for that physical presentation. Failed validation or
atomic commit must not publish the new metadata as effective state.

This is a design decision only. No Present-core, modesetting-DDX, KMS or
protocol implementation is authorized by it.


## 30.46 — Owner-approved one-shot Present companion request direction (2026-12-01)

**Status: owner-approved API direction only; exact wire ABI and implementation remain open.**

### Decision

Use a separate Color Management extension request to associate final composed-frame metadata with a following Present request. Do not change the existing Present wire protocol.

The conceptual operation name is `AttachPresentFrameMetadata` (descriptive only; no extension name, opcode, request layout, field encoding or error number is assigned).

The companion request direction is:

- identify the target Window;
- identify the exact `CARD32` Present serial of the following `PresentPixmap`;
- carry a bounded, typed v1 static final-frame metadata value;
- derive the sending Client on the server side;
- arm one pending record, consumed exactly once by the matching Present request.

The matching `PresentPixmap` must match both Window and serial. A mismatch must fail closed; it must not silently present with stale or misassociated metadata, and the pending record is discarded. A second companion request while one is armed is rejected. Clear pending state on client disconnect and ensure it cannot survive destruction/reuse of the target Window resource. If the matching Present request fails validation or cannot be scheduled, release the consumed metadata rather than retaining it for a later request.

This is a one-shot association, not a mutable per-output “latest metadata” slot. Once consumed, immutable metadata is attached to the server's unique internal Present event/frame identity, not retained in a long-lived map keyed by the client serial. The client serial is only the wire-level pairing key.

The metadata describes the complete final composed output frame after the negotiated compositor's spatial composition and compositor-owned tone/gamut mapping. It is not per-window source metadata, sink capability data, or partial-damage-only metadata. The sending client must hold the negotiated color-managed compositor role; the exact negotiation and authorization mechanism remain open.

### Present-core capture and DDX handoff

The natural ownership point is the existing `present_vblank` object, which already captures the Present serial, Window, Pixmap, fences and scheduling state. On successful pairing, it owns immutable metadata until the presentation is completed or safely retired.

Present's unique server-side 64-bit `event_id` is the lifetime key for internal lookup and DDX handoff. Do not use the client-supplied 32-bit serial as a driver/KMS lifetime key.

Do not casually append a callback to driver-facing `present_screen_info`: current `present_screen_init()` copies the whole structure, and older out-of-tree drivers must not be over-read. Prefer an internal copy-out accessor keyed by server `event_id`, with explicit bounded value and ownership semantics; header placement and visibility require review.

### v1 physical-presentation boundary

Apply the separately owner-approved v1 constraints from §§30.50–30.51:

1. Metadata-bearing Present is direct-flip only. Copy-only and TearFree fake-flip paths are skipped before any copy or fake-flip registration.
2. Exactly one active CRTC is required and rechecked immediately before KMS submission. Clone connectors sharing that CRTC may be eligible only when one atomic commit applies the common framebuffer and metadata consistently.
3. Atomic KMS is mandatory. The metadata blob and framebuffer/plane state are committed in the same atomic request.
4. A synchronous validation/submission failure must take Present's existing Skip/Idle path; it must never fall through to an untagged copy.
5. A later DDX queue-abort callback is not proof that KMS rejected or did not complete the flip. Do not report Skip/Idle or release the pixmap/metadata/blob from that callback until a safe queue-retirement/reconciliation protocol proves scanout has retired.
6. Ordinary non-metadata Present, copy and TearFree behavior remains unchanged.

### Scope deliberately not decided

This approval fixes the API *direction*, not its complete ABI or all semantics. The following remain open:

- extension name, opcode, version negotiation and exact request/reply layout;
- exact metadata fields, representation, numeric units, bounds and validation rules;
- compositor-role negotiation and authorization;
- precise error codes and behavior for duplicate, mismatched, expired or destroyed-resource associations;
- whether additional output/configuration generation tokens are required to reject stale metadata after modeset/hotplug;
- the internal accessor's final placement and ownership/refcount API;
- DDX queue retirement/reconciliation for accepted flips whose userspace event bookkeeping is cancelled;
- mixed SDR/HDR aggregation and behavior when the compositor cannot provide valid final-frame metadata.

Dynamic metadata remains deferred from v1.

### Required tests

- Raw Go XTS: correct Window/serial pairing; mismatched Window or serial; missing companion; duplicate armed request; one-shot consumption; serial wrap/reuse; client disconnect; Window destruction/XID reuse; both client byte orders.
- Present-core tests: immutable metadata ownership through queueing, acquire-fence wait, flip-ready queue, completion, synchronous rejection, failed scheduling and Window destruction.
- modesetting tests: exactly-one-CRTC gate and commit-time recheck; clone connectors; direct atomic success; non-atomic KMS rejection; synchronous atomic-commit failure with Skip/no copy; accepted flip completion exactly once; explicit queue cancellation and screen close without premature pixmap/blob release.
- Verify ordinary non-metadata Present/copy/TearFree behavior remains unchanged.
- End-to-end HDR XTS remains gated by `XTS_HDR=1` and requires a genuinely HDR-capable server. Do not invent a wire test before the request ABI is specified.

This owner-approved direction supersedes the earlier unapproved proposal wording in this section. It does not approve the exact wire ABI or authorize Xserver implementation.

## 30.47 — Present event lookup and TearFree generation/failure audit (2026-12-01)

Source audit against `X11Libre/xserver:master` at
`ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`. This refines §30.46 using
the current Present core and modesetting implementation. It is source evidence
and a design constraint, not implementation authorization.

### Present-core event lookup: an important callback-context detail

- `present_scmd_event_id` assigns a unique server-side 64-bit `event_id`
  before the new `present_vblank` is queued. The vblank retains Window,
  Pixmap, client serial, fences, scheduling state and the event ID until its
  completion/destruction path.
- For a direct flip, `present_execute()` puts the vblank on
  `present_flip_queue` before calling the DDX `flip` hook. A lookup that
  scans the normal Present queues can find it in that case.
- The TearFree fake-flip path is different. `present_execute()` first removes
  the vblank from its queue, performs `present_execute_copy()`, and then calls
  the DDX `flip` hook with a NULL pixmap. Only after that callback succeeds
  does it reinsert the vblank on `present_exec_queue`. Therefore, an accessor
  that merely searches `present_exec_queue` and `present_flip_queue` will
  fail precisely for the TearFree callback where the metadata is needed.
- A low-impact accessor can remain outside the driver-facing
  `present_screen_info` ABI, but its lookup contract must include the vblank
  currently executing the synchronous DDX flip callback. One candidate is a
  private, temporarily scoped `executing_vblank` pointer in
  `present_screen_priv`, set/restored around both direct and fake
  `present_flip()` calls. The accessor validates the supplied `event_id` and
  copies the bounded immutable metadata into caller-owned storage; it must not
  return a pointer whose lifetime ends when the callback returns.
- The DDX can then retain its own copy in `ms_present_vblank_event` and pass
  the value into the relevant flip state. The Present vblank remains the
  authoritative owner until completion/abort/destruction. This avoids a new
  callback field in `present_screen_info` and avoids a long-lived lookup map.

### TearFree queue eligibility and coalescing

The current TearFree FIFO stores completion events, not frame metadata. The
metadata selection behavior below is a proposed extension of the observed
generation rules:

- `ms_tearfree_dri_flip()` appends a fake Present event to the reference
  CRTC's `dri_flip_list` and snapshots `trf->flip_seq` into
  `flip->tearfree_seq`.
- A zero `tearfree_seq` means the fake Present arrived while no physical
  TearFree flip was pending and is eligible for the next physical flip.
  A nonzero value means a physical flip was already pending; that Present is
  deferred.
- On successful physical completion, `ms_tearfree_dri_notify()` walks the
  FIFO in order: zero-sequence entries are removed and notified, while
  nonzero entries are reset to zero and deferred to the following physical
  flip. Consequently, one physical flip can retire multiple FIFO entries.
- The candidate metadata for a physical TearFree commit is the last FIFO
  entry in the eligible zero-sequence group at the moment the physical flip
  is prepared. Earlier eligible Presents have been coalesced into that
  resulting screen image. This is valid only because each metadata value
  describes the complete final composed frame after its Present update, not
  merely that request's partial damage region. The metadata must be snapshotted
  before the atomic commit; the later notification loop is a completion
  mechanism, not the commit-selection point.
- The current implementation registers a fake Present event only on the
  reference CRTC, while physical TearFree flips are driven independently per
  CRTC by the modesetting block handler. The existing FIFO therefore does not
  itself provide a per-CRTC metadata association for every physical TearFree
  commit. That association needs an explicit design if TearFree is retained
  for multi-CRTC HDR output.

### TearFree failure path is not metadata-safe today

This is a concrete blocker for treating the current TearFree fallback as a
successful HDR presentation:

- `ms_tearfree_dri_abort_all()` deliberately invokes the normal completion
  handler for every queued fake Present event, including when a TearFree
  physical flip is aborted or no longer possible. The existing rationale is
  that the pixel updates have already been blitted.
- `ms_do_tearfree_flip()` calls that routine if queue-entry allocation fails.
  If queuing the physical flip fails, its abort path also reaches
  `ms_tearfree_flip_abort()`, which clears `flip_seq` and calls
  `ms_tearfree_dri_abort_all()`.
- In either failure case, `ms_do_tearfree_flip()` falls back to
  `drmmode_copy_damage()` into the current front buffer
  (`buf[idx ^ 1]`) without a framebuffer page flip. The driver block handler
  then dispatches the damage. This fallback can update the scanned-out image
  without an atomic framebuffer/metadata transaction, while the existing
  fake Present event is still completed normally.
- The same abort-all completion is used when a CRTC becomes inactive. Thus a
  Present completion notification on this path is not evidence that the
  corresponding metadata was committed with a physical frame.
- For v1, a metadata-bearing Present must not be allowed to silently traverse
  this path. Merely choosing the latest eligible FIFO entry is insufficient.
  A valid design must either prevent this fallback for metadata-bearing
  presentations and report a non-success/skip outcome, or provide a separately
  specified safe transition to non-HDR signaling before any untagged content
  can be treated as the effective output frame. The current code does neither.
  Because the fallback writes damage into the current front buffer, the exact
  recovery/rollback semantics need design work; this is not solved by changing
  the completion callback alone.

### Additional KMS and multi-CRTC constraints

- The current `drmmode_crtc_flip()` can include HDR metadata in the same
  transaction only on its atomic-modesetting path. The legacy path calls
  `drmModePageFlip()`, which cannot include connector HDR metadata. A
  metadata-bearing direct flip therefore requires an atomic KMS path or a
  separately defined safe fallback.
- `ms_do_pageflip()` submits independent commits to each active CRTC. If a
  later CRTC fails after earlier CRTC commits were queued, the existing
  error path drops its local reference but does not roll back those already
  submitted commits. Partial multi-CRTC success is therefore a real existing
  behavior, not merely a theoretical race. The v1 policy must define whether
  HDR metadata-bearing presentation is restricted to a single CRTC, requires
  a preflight/coordination strategy, or has an explicit partial-failure
  recovery policy.
- Clone connectors on one CRTC can share the same per-frame metadata value,
  but extended-desktop CRTCs can commit independently. A single global
  Present completion event does not prove that every CRTC has committed the
  same frame metadata.

### Design consequences and gates

1. Keep the one-shot `(Client, Window, Present-Serial)` pairing and attach
   immutable metadata to `present_vblank`; use the server `event_id` only
   after that pairing.
2. If the additive accessor is pursued, make it valid during the synchronous
   DDX callback for both direct and fake flips, including the temporarily
   unlinked fake-flip vblank. Prefer copy-out into DDX-owned storage over
   borrowed pointers/refcount coupling.
3. Treat the TearFree zero/nonzero sequence rule as the eligibility boundary;
   select the last eligible metadata before physical commit. Do not select
   metadata from completion callbacks.
4. Do not claim TearFree metadata correctness until the abort/fallback path,
   per-CRTC association and full-frame coalescing semantics have an explicit
   design. Current normal completion notifications on fallback are not proof
   of a KMS metadata commit.
5. Define the v1 policy for non-atomic KMS and partial multi-CRTC failure
   before implementation. No metadata-bearing presentation may fall back to
   an untagged copy while HDR signaling remains effective.

### Required focused tests

- Present accessor returns the correct metadata during a direct-flip callback
  and during the TearFree fake-flip callback while the vblank is temporarily
  absent from both global queues; it rejects a mismatched/stale event ID.
- Metadata copy-out remains valid after the Present vblank is destroyed, and
  all ownership is released on completion, abort and scheduling failure.
- TearFree FIFO: multiple eligible entries coalesce and select the last
  eligible metadata; entries appended while a flip is pending are deferred
  exactly one generation.
- TearFree queue-allocation failure, physical commit failure/abort and CRTC
  disable must never report a successful metadata-bearing physical commit or
  leave stale HDR signaling active.
- Direct multi-CRTC: force a later CRTC commit to fail after an earlier one
  succeeds and verify the selected v1 policy; cover clone connectors
  separately from extended-desktop CRTCs.
- Non-atomic KMS must reject metadata-bearing flip submission rather than
  silently using `drmModePageFlip()`.

No Xserver source, Present wire ABI, driver-facing `present_screen_info`
layout, HDR extension ABI or implementation was changed by this audit.


## 30.48 — Candidate fail-closed v1 Present eligibility policy (2026-12-01)

This is a conservative implementation-boundary proposal derived from §30.47.
It is **not yet an owner decision** and does not authorize implementation.

### Existing Present-core skip mechanism

The current Present core already has a suitable non-copy completion path:

- `present_vblank_scrap()` signals the pixmap idle/release synchronization,
  drops the vblank's pixmap reference, and clears its pixmap/flip state.
- `present_execute_post()` reports `PresentCompleteModeSkip` when the
  vblank no longer has a pixmap.
- These helpers can be used before copying or after a failed direct flip, so
  the client receives an ordinary Present completion/idle lifecycle without
  presenting the frame through an untagged copy.

### Conservative v1 candidate

Require every metadata-bearing Present to use a direct pageflip:

1. If the scheduled `present_vblank` is not eligible for a direct flip
   (`vblank->flip == FALSE`), scrap it and complete it as
   `PresentCompleteModeSkip` **before** `present_execute_copy()`. This
   excludes ordinary copy and the TearFree fake-flip path from metadata-bearing
   v1 presentations.
2. If the DDX direct-flip callback rejects the request or the KMS submission
   fails, do not fall through to `present_execute_copy()`. Scrap the vblank
   and report `PresentCompleteModeSkip`; release the metadata without making
   it effective.
3. In the modesetting DDX, reject a metadata-bearing direct flip when
   `ms->atomic_modeset` is false. The legacy `drmModePageFlip()` path cannot
   commit connector HDR metadata atomically with the framebuffer.
4. Keep TearFree enabled for ordinary content, but do not claim metadata-bearing
   Present support through TearFree in v1. The compositor can still submit a
   metadata-bearing frame when the existing direct-flip eligibility checks
   pass; otherwise it receives a skipped completion and may choose its own
   fallback policy.
5. Keep the existing multi-CRTC partial-success question separate. A failed
   later CRTC may follow an already queued successful CRTC commit. At minimum,
   the Present request must not be retried as an untagged copy. The owner must
   decide whether v1 accepts independently consistent per-CRTC outcomes with
   an overall skipped completion, or restricts metadata-bearing Present to a
   single CRTC until coordinated multi-CRTC semantics are available.

This boundary deliberately gives up TearFree metadata presentation initially
rather than claiming correctness for the current abort/fallback behavior. It
also reuses Present's existing skip/idle semantics instead of inventing a new
completion mode or changing the Present wire ABI.

### Direct-flip eligibility and coverage

The current modesetting direct-flip check is restrictive: pageflipping and
glamor must be available; the server must own the VT; no DRI2 flip, pending
modeset, visible sprites or rotated CRTC may block it; the window and pixmap
must match screen bounds; and the buffer format/modifier must be supported by
all active CRTCs. The metadata-bearing path must not bypass these checks.

Focused tests should verify:
- metadata-bearing copy-only/TearFree requests are skipped before any pixel
  copy or fake-flip registration;
- direct-flip callback rejection and non-atomic KMS produce Skip plus normal
  Idle/release signaling, with no copy fallback;
- atomic direct-flip success commits metadata with each submitted CRTC frame;
- partial multi-CRTC failure follows the explicitly selected v1 policy and
  never falls back to an untagged copy;
- ordinary non-metadata Present copy/TearFree behavior remains unchanged.

No owner decision, Xserver source change, Present wire ABI change or HDR
extension ABI change is made by this proposal.


## 30.49 — Multi-CRTC Present fan-out failure semantics (source audit, 2026-12-01)

Source audit against `X11Libre/xserver:master` at
`ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`. This expands the multi-CRTC
validation item in §30.44. It records current behavior and design options;
it does not authorize an implementation or choose the v1 policy.

### Verified current behavior

- `ms_do_pageflip()` imports one shared framebuffer and independently queues
  a flip for each enabled CRTC. Each CRTC goes through
  `queue_flip_on_crtc()` / `do_queue_flip_on_crtc()`; each
  `drmmode_crtc_flip()` makes its own atomic commit (or legacy page-flip
  ioctl). There is no single atomic transaction covering all active CRTCs.
- `queue_flip_on_crtc()` increments the shared `flipdata->flip_count`
  before submitting that CRTC's flip. If a later CRTC submission fails,
  `ms_do_pageflip()` enters `error_undo`. When earlier submissions are still
  outstanding, this path drops only its local reference and returns FALSE;
  it does not cancel already-submitted CRTC commits.
- `ms_pageflip_handler()` invokes the extension completion callback when the
  last outstanding reference completes. It records the timestamp only for the
  reference CRTC. `ms_pageflip_abort()` invokes the abort callback only when
  its event is the last outstanding reference. Consequently, a fan-out with
  both successful and failed CRTC submissions can still reach the normal
  completion callback from the successful subset. If the reference CRTC was
  the failed submission but a secondary CRTC succeeds, the stored reference
  timestamp remains zero.
- The Present core interprets a FALSE return from the DDX flip hook as a
  failed flip and proceeds through its copy fallback. Thus a failure after
  one or more CRTC commits were already queued is not an all-or-nothing
  failure: queued commits may still land while Present also takes the copy
  path. A metadata-bearing path must not treat this as a harmless rollback.
- The atomic path in `drmmode_crtc_flip()` allocates and commits one atomic
  request per CRTC. It does not currently combine the active CRTCs into one
  DRM atomic transaction.

### Consequences for metadata-bearing Present

Framebuffer state and the matching connector metadata can be atomic *per
CRTC*, but current fan-out is not atomic across CRTCs. If a later per-CRTC
submission fails, previously queued commits cannot be assumed to disappear.
Returning FALSE to Present after partial submission can therefore trigger a
copy fallback while an earlier metadata-bearing physical flip is still live.
Conversely, treating every partial fan-out as success needs explicit
completion/timestamp semantics, especially when the reference CRTC is the
one that failed.

This is separate from the TearFree fake-flip/abort fallback already recorded
in §30.44. Both paths must fail closed for metadata-bearing frames unless
their physical-presentation semantics are explicitly defined.

### Policy options — owner decision required

1. **Single-active-CRTC v1 gate.** Reject metadata-bearing Present unless the
   target configuration has exactly one active CRTC. This avoids partial
   multi-CRTC fan-out in v1, at the cost of disabling the feature on extended
   desktop and other multi-CRTC configurations until a later version.
2. **Independent per-CRTC outcomes.** Treat each CRTC's framebuffer plus
   connector metadata as its own atomic presentation. A successful CRTC may
   advance while a failed CRTC retains its previous frame and metadata. The
   DDX must not return FALSE into Present's copy fallback after any commit has
   been submitted; reference-CRTC failure and completion timestamps need
   defined handling. This preserves multi-monitor operation but requires
   explicit partial-success semantics and regression coverage.
3. **One multi-CRTC atomic transaction.** Refactor submission so all relevant
   CRTC/plane/connector state is committed in one DRM atomic request. This
   offers an all-or-nothing KMS transaction where supported, but requires
   proving event delivery, async behavior, blob lifetime and compatibility
   with the existing page-flip/TearFree machinery. No such mechanism was
   established by this audit.

**Owner decision (2026-12-01): option 1 is selected for v1.** Metadata-bearing
Present is restricted to exactly one active CRTC. See §30.50 and
`decisions/2026-12-01--hdr-single-crtc-present-v1.md`. This is a v1
eligibility boundary; it does not authorize implementation by itself.

### Required tests once a policy is selected

- Multiple active CRTCs with the reference CRTC first and last in configuration
  order; inject failure before the first submission and after one or more
  successful submissions.
- Verify that no metadata-bearing request can fall through to an untagged copy
  after a physical commit has already been submitted.
- Verify framebuffer and connector metadata remain paired on every CRTC that
  does commit; failed CRTCs retain their previous effective state.
- Verify Present completion mode, event lifetime, reference timestamp and
  client serial behavior for full success, partial success and total failure.
- Exercise cloned connectors sharing one CRTC separately from extended desktop
  with independent CRTCs.

No Xserver source, Present wire ABI, DRM atomic behavior, or HDR protocol ABI
was changed by this audit.


## 30.50 — Owner decision: single-active-CRTC metadata Present v1 (2026-12-01)

The owner selected the single-active-CRTC policy from §30.49 for the first
metadata-bearing Present implementation.

### Normative v1 boundary

- A metadata-bearing Present is eligible only when the target output
  configuration has **exactly one active CRTC**.
- Reject/skip the request before submitting any CRTC flip when more than one
  CRTC is active. Do not begin a multi-CRTC fan-out and do not attempt to
  recover partial submission.
- Revalidate the active-CRTC condition at commit time so a topology change
  between initial request validation and KMS submission cannot open a
  multi-CRTC path.
- The restriction is on active CRTCs, not connector count. Multiple cloned
  connectors sharing the one active CRTC may be eligible, provided the common
  atomic commit can apply the same framebuffer and metadata consistently to
  all of them.
- Extended-desktop configurations with independently active CRTCs are not
  supported for metadata-bearing Present in v1.

### Other fail-closed v1 requirements retained

1. Metadata-bearing Present must use the existing eligible direct-flip path.
   Copy-only and TearFree fake-flip paths are not supported for metadata-bearing
   Present in v1; skip them before any pixel copy or fake-flip registration.
2. Metadata-bearing direct flips require atomic KMS. Reject them when only the
   legacy non-atomic `drmModePageFlip()` path is available.
3. If direct-flip validation, DDX submission or the single-CRTC atomic commit
   fails, do not fall through to an untagged copy. Release the metadata and
   complete through Present's existing Skip/Idle lifecycle, without making
   the rejected metadata effective.
4. Preserve ordinary non-metadata Present, copy and TearFree behavior.

The single-CRTC restriction removes the partial multi-CRTC submission case
identified in §30.49 from v1. It does not solve TearFree metadata association,
which remains deferred, and does not change the separate requirement that
framebuffer/plane state and HDR metadata be committed atomically.

### Required focused tests

- One active CRTC: metadata-bearing direct atomic flip succeeds with matching
  framebuffer and connector metadata.
- More than one active CRTC: skip before any CRTC submission, including cases
  where the reference CRTC is first or last in configuration order.
- Multiple cloned connectors on one CRTC: allowed only when one atomic commit
  applies the common metadata consistently.
- Topology changes between validation and submission: commit-time recheck
  rejects a now-multi-CRTC configuration.
- Direct-flip ineligibility, DDX rejection, atomic commit failure and
  non-atomic KMS: Skip/Idle/release behavior, no copy fallback and no metadata
  becoming effective.
- TearFree/copy-only requests: skip before copy or fake-flip registration.
- Ordinary non-metadata Present copy/TearFree behavior remains unchanged.

The durable decision is recorded in
`decisions/2026-12-01--hdr-single-crtc-present-v1.md`. This policy decision
does not approve a wire ABI, driver-facing ABI change or implementation patch.


## 30.51 — Present v1 implementation touchpoints and remaining lifecycle blocker (source audit, 2026-12-01)

This section translates the owner-approved §30.50 policy into a bounded
implementation plan. It is not an implementation authorization and does not
freeze the client wire API.

### Verified Present-core control flow

- `Xext/present/present_vblank.c:present_vblank_init()` decides
  `vblank->flip` from the generic flip checks. A copy request or any failed
  flip eligibility check leaves it false.
- `Xext/present/present_scmd.c:present_execute()` waits for acquire/wait
  fences, then attempts a direct flip when `vblank->flip` is true. If the
  DDX callback returns FALSE, the core clears the flip state and currently
  proceeds to `present_execute_copy()`; it may then issue the NULL-pixmap
  TearFree fake flip. Thus a metadata-bearing request needs two Skip gates:
  before the copy path when it was never flip-eligible, and immediately after
  a direct-flip callback rejects it.
- `Xext/present/present_vblank.c:present_vblank_scrap()` already signals the
  DRI3 release syncobj or ordinary Present Idle notification, drops the pixmap
  reference, and clears `vblank->pixmap`. `present_execute_post()` then
  selects `PresentCompleteModeSkip` when the pixmap is NULL. This is the
  existing core mechanism to reuse; no new wire completion mode is needed.
- The Skip gates should run after `present_execute_wait()` has allowed acquire
  synchronization to complete, and after the vblank has been unlinked from the
  execution/window queues, but before any call to `present_execute_copy()`,
  any NULL-pixmap fake flip, or any DDX KMS submission.
- A successful direct flip follows `present_flip_notify()`, which transfers
  pixmap/fence ownership from the vblank to screen-private flip state and
  reports `PresentCompleteModeFlip`. Metadata ownership must have a separate
  DDX-owned lifetime; the vblank can be destroyed during this callback.

### Verified modesetting active-CRTC control flow

- `hw/xfree86/drivers/video/modesetting/vblank.c:xf86_crtc_on()` defines an
  active CRTC as `crtc->enabled && dpms_mode == DPMSModeOn`.
- `present.c:ms_present_check_unflip()` already counts active CRTCs using
  `xf86_crtc_on()`, but currently accepts any nonzero count. It also checks
  rotation and format/modifier compatibility across active CRTCs. This
  eligibility check runs before Present execution and does not distinguish
  metadata-bearing requests.
- `present.c:ms_present_flip()` is the synchronous DDX flip callback. Once
  Present can identify metadata-bearing vblanks through an internal
  copy-out accessor, this is the right place to reject a non-single-CRTC
  request before allocating/submitting a pageflip.
- `pageflip.c:ms_do_pageflip()` later iterates all active CRTCs and submits
  each independently. For a race-resistant gate, pass an internal
  `require_single_crtc` flag from the metadata-bearing Present call and
  re-count immediately before the loop submits any CRTC. Require exactly one
  active CRTC and require it to be the requested/reference CRTC. Keep DRI2,
  ordinary Present and unflip callers on the existing unrestricted path.
- The preflight must happen before the first `queue_flip_on_crtc()` call.
  A failure after a first submission would reintroduce the partial-fan-out
  condition this decision is intended to remove.

### Bounded implementation shape

1. Add immutable per-vblank metadata storage internally to Present. Do not
   extend the driver-facing `present_screen_info` structure. Define an
   internal copy-out accessor keyed by the server `event_id`; expose only the
   bounded metadata value, never a borrowed vblank pointer.
2. Keep the one-shot client/window/Present-serial association in the
   protocol-facing layer. It must resolve to the immutable metadata before
   the Present vblank can execute; exact request fields remain a separate
   protocol decision.
3. In `present_execute()`, if metadata is attached and `vblank->flip` is
   false, scrap and post Skip before any copy. If the direct DDX flip callback
   returns false, do the same immediately rather than falling through to
   copy/TearFree. Ordinary non-metadata requests retain the current flow.
4. In `ms_present_flip()`, copy metadata into DDX-owned event/flip state,
   require atomic modesetting, and reject if the active-CRTC count is not
   exactly one or the requested CRTC is not that active CRTC.
5. Carry the metadata through the single-CRTC pageflip state into the same
   `drmModeAtomicReq` that commits the framebuffer/plane. For a clone
   configuration, include every attached connector's HDR metadata property
   in that same CRTC atomic request and require a common valid value.
6. Retain the metadata/blob until normal DRM completion or a separately
   specified queue-retirement/reconciliation path proves that scanout no longer
   references it. A DDX queue abort alone is not sufficient. Keep ordinary
   Present/DRI2 pageflip call sites unchanged by defaulting the new internal
   gate off.

### Abort-path audit: why an unconditional Present Skip callback is unsafe

The first audit identified that `ms_present_flip_abort()` only frees its
DDX event object. A deeper trace of the DRM queue changes the proposed remedy:
**calling a new Present abort/Skip API directly from this callback would be
unsafe without first changing the DDX queue lifecycle.**

Verified details:

- `ms_do_pageflip()` holds a local `flipdata` reference while submitting
  per-CRTC pageflips. A synchronous queue/commit failure invokes
  `ms_drm_abort_seq()` while that local reference is still held; therefore
  `ms_pageflip_abort()` does not invoke the final DDX abort callback. The
  caller then receives FALSE and the Present core still owns its vblank. This
  is the correct place for a future metadata-bearing synchronous failure to
  take the early Skip path.
- After successful submission, the local reference is dropped. A later
  `ms_pageflip_abort()` can invoke `ms_present_flip_abort()`.
- Unlike vblank requests, pageflip queue entries do not set
  `ms_drm_queue.kernel_queued` (that flag is set by
  `ms_queue_vblank_internal()`). Consequently `ms_drm_abort_one()` removes a
  pageflip queue entry and invokes its abort callback immediately.
- Such an abort can happen during `ms_drm_abort_scrn()` at screen close, or
  through explicit queue cancellation. It is a cancellation of DDX event
  bookkeeping, **not proof that an already accepted KMS pageflip did not
  happen**. The kernel may already have accepted the atomic/pageflip request
  and may still change scanout even though the userspace event is discarded.
- Therefore the abort callback cannot safely release the Present pixmap,
  signal Idle/release, report Skip, or destroy metadata/blob state merely
  because it ran. Doing so could release a buffer still used for scanout or
  claim a non-presentation when the physical flip actually occurred.

### Revised implementation boundary

1. A synchronous failure returned by `ms_present_flip()` is a definite
   rejection from the caller's point of view. For metadata-bearing requests,
   Present core must Skip immediately instead of entering copy/TearFree
   fallback. This path does not need an asynchronous abort callback.
2. A successfully accepted metadata-bearing flip is completed only by the
   actual DRM completion event, which follows the existing
   `present_event_notify()` / Present Flip path.
3. An asynchronous DDX queue abort is an **indeterminate physical outcome**
   until the implementation has a safe retirement/reconciliation mechanism.
   It must not be translated directly into Present Skip. Metadata and
   framebuffer lifetime must remain protected until scanout is known to have
   retired or the device/screen teardown has made the resource lifetime safe.
4. Before metadata-bearing flips are enabled, design a DDX queue retirement
   protocol that distinguishes:
   - rejection before KMS accepts the request;
   - accepted request with normal DRM completion;
   - accepted request whose userspace event bookkeeping is cancelled while
     KMS may still complete it; and
   - screen/device teardown.
   The protocol must specify when the Present vblank, pixmap reference,
   metadata object/blob and DDX event can each be retired.
5. Keep the existing generic Present abort callback behavior unchanged until
   this queue lifecycle is solved. Do not add a generic
   `present_event_abort()` API that assumes an abort proves no presentation.

Required regressions now include synchronous submission failure (Skip, no
copy fallback), successful accepted flip (Flip exactly once), explicit queue
cancellation, screen close with an accepted pageflip, and proof that no
pixmap/metadata/blob is released while it may still be scanned out.

### Required focused tests

- Metadata-bearing copy request and flip-ineligible request: Skip/Idle after
  acquire synchronization, with no copy, fake flip or KMS submission.
- Metadata-bearing direct flip rejected by the DDX: Skip/Idle and no copy
  fallback.
- One active CRTC: atomic framebuffer plus metadata commit succeeds.
- More than one active CRTC: rejected before the first CRTC submission;
  inject a second-CRTC topology/configuration and verify no partial queueing.
- One CRTC with cloned connectors: all attached connector metadata properties
  are included in the same atomic request and agree.
- Non-atomic KMS: reject before calling the legacy `drmModePageFlip()` path.
- Synchronous atomic-commit failure and asynchronous DRM abort: exactly-once
  Idle/release, Skip semantics, no metadata leak, and no stale effective
  metadata.
- Ordinary non-metadata Present, DRI2, copy and TearFree regressions remain
  unchanged.

No Xserver source, Present wire ABI, driver-facing structure layout or HDR
extension ABI was changed by this audit.


## 30.52 — Accepted pageflip queue retirement and screen-generation lifetime (source audit, 2026-12-01)

Source audit against `X11Libre/xserver:master` at
`ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`. This deepens the queue-abort
blocker in §30.51. It is an audit and design constraint, not an implementation
authorization.

### Verified current queue behavior

- The internal `ms_drm_queue` record in
  `hw/xfree86/drivers/video/modesetting/driver.h` has `kernel_queued` and
  `aborted` flags. `ms_drm_abort_one()` in `vblank.c` removes and frees a
  non-kernel-queued entry immediately after calling its abort callback. For a
  kernel-queued entry, it calls the abort callback, marks the entry aborted,
  and leaves the queue record in place until the DRM event arrives.
- The vblank path explicitly sets `kernel_queued` through
  `ms_drm_set_seq_queued()` after successful `drmCrtcQueueSequence()` or
  `drmWaitVBlank()` queueing.
- The pageflip path allocates the same queue record in
  `queue_flip_on_crtc()`, then calls `do_queue_flip_on_crtc()`. A successful
  `drmmode_crtc_flip()` returns from the retry loop, but no corresponding
  operation marks that queue entry `kernel_queued`. Therefore the shared
  queue currently treats an accepted pageflip like a userspace-only pending
  entry when it is aborted.
- Consequently, `ms_drm_abort_scrn()` during `ms_vblank_close_screen()`
  can remove the pageflip queue entry and call `ms_pageflip_abort()`
  immediately, even though a prior nonblocking atomic commit/pageflip ioctl
  may already have been accepted by KMS. The callback drops the per-CRTC
  flip reference and may invoke the extension abort handler when it is the
  last reference.
- The normal DRM event handler removes a matching queue entry and calls its
  completion handler only when it is not marked aborted. For an aborted,
  kernel-queued entry, the record is retired on the later DRM event without
  invoking the normal completion handler.
- `ms_vblank_close_screen()` aborts this screen's queue entries; it does not
  first drain accepted pageflip events. The static queue is reinitialized by
  `ms_vblank_screen_init()` on the next server generation. The source comment
  explains that the DRM fd is not closed and outstanding kernel events cannot
  simply be drained as part of the old generation's normal screen lifetime.
- `ms_drain_drm_events()` exists and blocks until the global queue becomes
  empty, but it is not the close-screen retirement mechanism. It must not be
  treated as a general solution without accounting for unrelated vblank
  entries, disabled CRTCs and lost/device-error event delivery.
- The normal pageflip completion path removes the old framebuffer only after
  the final CRTC event. The abort path does not run that old-FB retirement
  logic. Separately, `drmmode_free_bos()` removes the current framebuffer
  handle and drops GBM BO references during modesetting screen close. A
  metadata implementation must explicitly account for both accepted in-flight
  commits and the framebuffer/metadata state that remains current scanout.

### Consequences

The queue needs two distinct lifetimes that the current pageflip abort path
collapses:

1. **Logical Present/client event lifetime:** the client-facing completion may
   be cancelled because the window, client or screen generation is going
   away.
2. **Physical KMS submission/scanout lifetime:** once a nonblocking commit has
   been accepted, the kernel may still apply it and later emit its event. Its
   framebuffer and metadata must remain correctly referenced, and the newly
   scanned-out frame remains current until a later physical commit replaces
   it or a teardown operation proves it is no longer scanned out.

Cancelling the logical event must not free the physical submission record or
cause an early Present Skip/Idle. Conversely, receiving the pageflip event
proves that this commit completed; it does not mean that the newly committed
frame is already safe to release. It becomes releasable only when a later
physical presentation or a proven disable/replace transition retires it.

### Candidate queue-retirement model for review

A safe design likely needs an explicit distinction between:
- failure before KMS accepts the commit (safe synchronous rejection);
- accepted commit awaiting its DRM event;
- accepted commit whose client/Present event was cancelled;
- completed commit whose framebuffer/metadata is now the current scanout state;
- a later commit/disable that retires the prior scanout state; and
- device/screen-generation teardown where event delivery or screen objects may no longer be available.

Candidate mechanics, to be proven against all existing callers before coding:

1. Mark a pageflip queue entry as kernel-accepted only after
   `drmmode_crtc_flip()` returns success. The existing `kernel_queued`
   flag may be reusable, but its queue ordering/MSC assumptions must be
   checked before sharing the vblank helper.
2. Separate logical cancellation notification from final physical-record
   retirement. An optional queue retirement callback (or equivalent state
   machine) may be needed so an aborted accepted entry can suppress the
   client completion while still releasing its DDX-owned references when the
   DRM event is finally consumed.
3. Keep the newly committed framebuffer/metadata as per-CRTC current-scanout
   state after the completion event. Retire the previous state only at the
   next confirmed commit/disable transition. The queue record for one event
   must not be mistaken for the lifetime of the currently scanned-out frame.
4. Screen close/server regeneration must either transfer accepted records to
   a device/entity-lifetime owner that survives the screen generation, or
   establish a bounded teardown sequence that replaces/disables scanout and
   confirms retirement before freeing client/GBM/blob state. Do not blindly
   reinitialize away accepted queue records.
5. Define behavior for a lost DRM event, device unplug, fd teardown and
   failure to commit the safe replacement. No unbounded wait, guessed
   completion, early Idle or unsafe resource free is acceptable.

This candidate is not yet a selected implementation design. In particular,
merely setting `kernel_queued` for pageflips is insufficient: the existing
aborted-event path deliberately skips the normal handler, so the accepted
physical record still needs a retirement callback/state owner, and current
scanout lifetime extends beyond the event.

### Required regressions before metadata Present can ship

- Abort an accepted pageflip through explicit queue cancellation; verify client
  completion is suppressed as intended but physical references remain until
  the DRM event is consumed.
- Close/recreate the screen generation with an accepted pageflip; verify no
  accepted queue record is lost and no pixmap/FB/blob is released while it may
  be scanned out.
- Complete one accepted flip, then submit a second; verify the first frame's
  resources are retired only after the second commit completes.
- Replace/disable scanout during teardown; verify old frame and metadata are
  retired only after the replacement is known to have taken effect.
- Inject missing/lost DRM event and device-error cases; verify the policy does
  not hang indefinitely or free potentially active resources.
- Preserve existing vblank, DRI2, ordinary Present, shared-pixmap and TearFree
  queue semantics.

No Xserver code or ABI change was made by this audit.


## 30.53 — Kernel atomic-state references vs userspace Present lifetime (source audit, 2026-12-01)

A complementary audit of `torvalds/linux:master` at
`19cc08c1a6a650f8e54c0461ff198be6448f425d` refines the resource-lifetime
language in §§30.51–30.52. This is generic DRM-core source evidence; the target
kernel/driver support matrix must still be checked before implementation.

### Verified DRM-core reference ownership

- The generic connector atomic property handler for
  `HDR_OUTPUT_METADATA` uses `drm_property_replace_blob_from_id()` to update
  `drm_connector_state::hdr_output_metadata`.
- `drm_property_replace_blob_from_id()` looks up and references the blob;
  `drm_property_replace_blob()` takes a state-owned reference and releases
  the prior state's reference. The active connector state therefore owns the
  HDR metadata blob independently of the userspace blob ID.
- `drm_mode_destroyblob_ioctl()` drops the userspace file's blob reference.
  It does not destroy a blob still referenced by an active connector state.
  Consequently, after a successful atomic commit has installed the property,
  the userspace blob ID need not itself remain allocated merely to keep the
  metadata active. The KMS connector state retains the blob until a later
  state replaces or clears it.
- `drm_atomic_set_fb_for_plane()` uses `drm_framebuffer_assign()` to
  reference the framebuffer in plane state. Atomic state lifetime documentation
  describes the new object states becoming active after the state swap and
  the prior states being destroyed only after commit-state references retire.
  The active plane state therefore owns a kernel framebuffer reference for the
  current scanout.
- `drm_crtc_commit_wait()` distinguishes hardware programming completion
  (`hw_done`) from flip completion (`flip_done`). A nonblocking atomic
  commit's successful return is acceptance, not proof that the new frame has
  already reached scanout.

### Corrected lifetime distinction

Do not conflate three different objects:

1. **Userspace blob handle:** the DRM blob ID created by
   `drmModeCreatePropertyBlob()`. Once the atomic connector state has taken
   its reference on a successful commit, the handle can be destroyed without
   clearing the active property.
2. **Kernel active connector/plane state:** owns references to the HDR blob
   and framebuffer for as long as that state is active. The previous state's
   references retire as the atomic commit machinery completes and releases
   the old state.
3. **Xserver Present/client buffer ownership:** independent of kernel object
   references. The client must not receive Present Idle/release for a pixmap
   while it may still be scanned out or written by KMS. The DRM pageflip event
   indicates the new frame became current; a later confirmed replacement is
   what retires that frame for client reuse.

Thus the v1 DDX does not necessarily need to retain the userspace blob ID for
the entire scanout interval. It does need correct metadata values/effective
configuration bookkeeping where required, and it must retain the Present
pixmap/client ownership until the existing Present lifecycle proves reuse is
safe. The kernel's connector/plane state owns the actual KMS blob/framebuffer
references.

### Consequences for queue-retirement design

- The queue-retirement problem remains real: an accepted pageflip whose
  userspace event is cancelled must still be reconciled with the physical
  commit and Present buffer ownership.
- The accepted event record must survive until its DRM event or a proven
  teardown/reconciliation outcome. It may suppress logical client completion,
  but must not lose the physical transition.
- On the pageflip event, transition the tracked current-scanout identity to
  the newly committed frame. Do not release that new frame's Present pixmap
  merely because its own flip event arrived.
- On the next confirmed replacement/disable, retire the previous current
  frame and allow its Present release/Idle path exactly once.
- Destroying the userspace blob ID after successful commit is compatible with
  the kernel's state-owned blob reference, but this does not authorize dropping
  the Present/client buffer reference or forgetting which metadata is effective.

This refines the candidate model in §30.52; it does not eliminate the need for
a DDX event-retirement state machine. No Xserver code or ABI change was made.


## 30.54 — Candidate v1 static final-frame metadata value (proposal, 2026-12-01)

**Status: technical proposal for owner review. No metadata field schema or wire
encoding is approved by this section.**

The one-shot association direction in §30.46 is approved. The next protocol
design task is to define the bounded static metadata value carried by that
request. A conservative candidate is to support only the CTA-861 static
metadata Type 1 payload that maps to DRM/KMS `HDR_OUTPUT_METADATA`, without
exposing the Linux DRM structure or its ABI directly to clients.

### Candidate semantic fields

The v1 value would contain:

- EOTF: traditional SDR gamma, traditional HDR gamma, SMPTE ST 2084 (PQ), or
  BT.2100 HLG.
- Static metadata descriptor: Type 1 only in v1.
- Mastering-display RGB primaries: three CIE 1931 xy coordinate pairs.
- Mastering-display white point: one CIE 1931 xy coordinate pair.
- Maximum mastering-display luminance.
- Minimum mastering-display luminance.
- Maximum Content Light Level (MaxCLL).
- Maximum Frame-Average Light Level (MaxFALL).

These describe the mastering/content metadata for the complete final composed
frame. They are not sink capabilities, selected output primaries, source-window
metadata or per-window metadata.

### Candidate numeric representation

To avoid floating-point wire values, NaN handling and unnecessary conversion
rounding, use unsigned fixed-point fields with semantics matching the current
DRM UAPI `struct hdr_metadata_infoframe`:

| Field | Candidate representation |
|---|---|
| Each CIE 1931 x/y coordinate | CARD16, units of 1/50000 (0xC350 = 1.0) |
| Maximum mastering luminance | CARD16, cd/m² |
| Minimum mastering luminance | CARD16, 0.0001 cd/m² |
| MaxCLL | CARD16, cd/m² |
| MaxFALL | CARD16, cd/m² |
| EOTF | Extension-defined enum, not raw DRM numeric constants |
| Metadata descriptor | Extension-defined enum; Type 1 only in v1 |

The mapping is grounded in Linux UAPI
`include/uapi/drm/drm_mode.h` at
`torvalds/linux:master` `19cc08c1a6a650f8e54c0461ff198be6448f425d`.
The X extension must define its own stable field order, enum values, validation
and wire encoding; it must not copy `struct hdr_metadata_infoframe` or
`struct hdr_output_metadata` as a public ABI.

### Validation questions still open

Before freezing the value schema, decide:
- Whether zero values mean “unspecified” for mastering luminance, MaxCLL and
  MaxFALL, and how the protocol distinguishes unknown from a measured zero.
- Whether mastering chromaticities must be within [0, 1] and whether additional
  physical/consistency checks are required.
- Whether minimum mastering luminance must be less than or equal to maximum
  mastering luminance, and whether MaxFALL must be less than or equal to
  MaxCLL. Do not impose cross-field constraints without confirming the CTA
  semantics and real-world content.
- Whether the metadata EOTF must exactly match the persistent output
  configuration EOTF (recommended: yes; reject mismatch before KMS submission).
- How output configuration changes between companion request and matching
  Present are detected. A configuration-generation token may be needed so
  metadata cannot be consumed against a different output mode/EOTF generation.
- Whether Type 1 is the only supported static descriptor for the whole v1
  extension version (recommended: yes).

The extension should reject unsupported descriptor/EOTF values and malformed
or out-of-range values before arming pending state. Dynamic metadata remains
out of v1.

### Why this candidate is conservative

- It represents the standard static metadata already understood by DRM/KMS
  and HDMI InfoFrame paths.
- It is fixed-size and bounded; no variable-length arrays, nested TLVs or
  client-provided DRM property IDs are needed.
- It is independent of the Linux structure layout and can remain stable if
  internal kernel structures evolve.
- It allows the server to construct the DRM metadata blob from validated
  extension-owned fields and commit it with the matching framebuffer.

### Required tests once approved

- Every supported EOTF and the single Type 1 descriptor; reject reserved values.
- Boundary chromaticity and luminance values; reject out-of-range coordinates.
- Zero/unspecified semantics and every approved cross-field validation rule.
- EOTF mismatch against the committed output configuration.
- Output configuration generation change between companion request and
  Present consumption.
- Both client byte orders and exact fixed request-size validation.
- Round-trip mapping to/from the DRM UAPI representation without loss.

No wire ABI, metadata encoding, Xserver source or KMS behavior is changed by
this proposal.


## 30.55 — Pageflip queue-generation ownership and physical retirement model (source audit, 2026-12-01)

This follow-up checks the concrete queue implementation against §§30.51–30.53.
It is an audit and candidate design for owner review, not implementation
authorization.

### Additional verified failure details

Against `X11Libre/xserver:master` at
`ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`:

- `queue_flip_on_crtc()` allocates an `ms_drm_queue` entry and submits the
  pageflip through `drmmode_crtc_flip()`. On success it returns
  `QUEUE_FLIP_SUCCESS`, but unlike `ms_queue_vblank_internal()`, the pageflip
  path never marks the queue entry `kernel_queued`.
- Therefore `ms_drm_abort_one()` currently treats even a KMS-accepted pageflip
  as a userspace-only entry: it removes/frees the queue record and invokes
  `ms_pageflip_abort()`. The later kernel event then has no matching sequence
  record. This is stronger than merely losing the normal completion callback.
- Marking the entry `kernel_queued` is necessary but insufficient. The
  existing abort path still invokes `ms_pageflip_abort()` immediately, which
  drops/frees the per-CRTC pageflip payload and can invoke the logical
  extension abort callback. The queue record is retained with `aborted` set,
  and the event handler later frees that record without invoking the normal
  handler. A separate physical-retirement action and payload lifetime are
  therefore required.
- `ms_vblank_screen_init()` unconditionally calls
  `xorg_list_init(&ms_drm_queue)` on every ScreenInit/server generation.
  Any kernel-accepted queue entries left over from the previous generation
  are consequently detached from the static list. Merely marking pageflips
  `kernel_queued` does not solve generation rollover.
- `modesettingEnt` already owns the shared DRM fd and its `fd_ref` across
  multiple heads; `FreeScreen()` closes that fd only when the final reference
  is dropped. Its current fields are limited to fd/refcount, wakeup registration
  and assigned-CRTC bookkeeping; it does not yet own DRM queue or scanout
  retirement state. This makes the entity a plausible lifetime anchor, but its
  allocation/free path and interactions with Zaphod/shared-entity screens
  still need to be traced before relying on it.
- `CloseScreen()` calls `ms_vblank_close_screen()` and then
  `drmmode_free_bos()`; the latter removes the current userspace FB ID and
  releases GBM BO references, while the DRM fd remains owned by the entity
  until `FreeScreen()`. Thus the Screen-close lifetime and DRM-fd lifetime
  are observably different.
- `ms_drm_socket_handler()` is registered with a `ScreenPtr` closure and
  resolves the per-screen modesetting state to dispatch DRM events. The next
  generation re-registers the fd handler. Any entity-owned retirement design
  must explicitly bridge this callback context without dereferencing a dead
  Screen generation.
- `ms_drm_sequence_handler()` uses the queued entry's `xf86CrtcPtr` to
  convert the event MSC and to preserve per-CRTC event ordering; it later
  accesses that CRTC's private state to update `next_msc`. A queue entry that
  survives a generation must not blindly retain pointers into screen-generation
  objects unless their lifetime is explicitly guaranteed.
- The ordinary completion path removes `flipdata->old_fb_id` after the final
  per-CRTC event. The abort path does not run that retirement. The current
  screen-close path also calls `drmmode_free_bos()`, which removes the current
  userspace FB ID and drops GBM BO references. Kernel atomic state may retain
  its own FB/blob references, but this does not replace Xserver's obligation to
  retain the Present/client pixmap ownership until scanout is no longer using
  it.
- `ms_drain_drm_events()` waits while the global queue is nonempty and blocks
  indefinitely; it is not a bounded, per-screen retirement protocol. It must
  not be introduced as an unconditional close-screen fix.

### Required ownership split

The implementation must distinguish three independently-lived records:

1. **Logical Present record:** owns the client-facing completion/Idle lifecycle
   and may be cancelled when the client, Window or Screen generation goes away.
2. **Accepted KMS submission record:** owns the DRM event identity, per-CRTC
   accepted-commit state and the references needed to reconcile the physical
   result. It must survive logical cancellation and Screen generation changes.
3. **Current scanout record:** owns the server-side buffer/pixmap lifetime and
   effective static metadata after the commit's DRM event has arrived. It
   remains current until a later confirmed replacement/disable transition.

The DRM pageflip event retires the *submission* record and confirms that its
new frame became current. It does not retire that new frame's current-scanout
record. At that event, the previous current-scanout record can be retired.
The next successful replacement/disable event retires the frame that was
previously current.

### Candidate entity-lifetime state model

A viable direction is an entity/device-lifetime owner for accepted physical
submissions and current-scanout state, separate from the Screen-generation
Present state. This is a candidate, not a selected implementation.

- Before the KMS ioctl succeeds, the request remains a cancellable
  userspace-pending submission. Failure here can synchronously reject and
  follow Present Skip without any physical-retirement record.
- Immediately after successful KMS acceptance, mark the queue entry accepted
  and transfer the physical references to the entity-lifetime owner. The
  operation must be ordered so no event can be dispatched between kernel
  acceptance and recording acceptance in the single-threaded server event
  loop.
- Screen/client cancellation marks only the logical Present side cancelled.
  It must not free the accepted physical record, pixmap/BO ownership, or
  metadata needed to reconcile the commit.
- When the DRM event arrives, the physical owner consumes it exactly once,
  updates the per-CRTC current-scanout record, retires the prior scanout
  record, and drops the submission-only references. It calls back into
  Present only if the matching logical record is still live.
- The event dispatcher and ordering logic must no longer depend on stale
  `ScreenPtr`, `ScrnInfoPtr` or `xf86CrtcPtr` values after generation
  teardown. Preserve the required per-CRTC MSC ordering using state whose
  lifetime is at least that of the DRM fd/entity, or define a narrowly scoped
  pageflip retirement path that does not dereference generation-owned objects.
  Do not weaken ordering for ordinary vblank/Present events.
- On Screen close, stop new metadata-bearing submissions and request a
  confirmed replacement/disable of any HDR scanout before releasing its
  server-side current-scanout references. The disable/replacement must itself
  be tracked as a physical commit.
- If the DRM event is lost or the device enters an unrecoverable error state,
  do not guess completion or wait forever. Quarantine the possibly active
  buffer/metadata references, mark metadata-bearing Present unavailable for
  that entity, and release the quarantine only when DRM-fd teardown or another
  independently proven kernel transition makes scanout impossible. The exact
  fd/entity teardown hook and bounded quarantine policy still need source
  verification.

### Questions that remain before implementation

- What is the actual lifetime of `modesettingEnt`, its DRM fd, and CRTC identity
  objects across server generations and Zaphod/shared-entity screens? The
  entity owner must not be assumed stable without tracing its allocation,
  refcount and close paths.
- Can the existing queue be split so ordinary vblank entries retain their
  current MSC ordering contract while accepted pageflip records move to a
  device/entity-owned retirement list?
- Should a pageflip queue entry have distinct logical-abort and physical-retire
  callbacks, or should the physical record own a nullable logical completion
  token? In either design, callback ordering and exactly-once behavior must be
  explicit.
- How are multiple accepted commits to the same CRTC serialized, and how is
  the previous current-scanout record selected if a later commit is accepted
  before an earlier event is dispatched?
- Which operation proves that a CRTC is disabled during teardown, and how is
  its completion tracked if the DRM event is missing?
- What bounded limit prevents an entity with lost events from accumulating
  unbounded quarantined metadata-bearing submissions?

### Required regressions before enabling metadata Present

- Accepted pageflip followed by Screen close before its event: the logical
  callback is cancelled once, the physical event record survives, and no
  pixmap/metadata reference is released early.
- ScreenInit of a new server generation does not detach old accepted
  submissions; their events are still consumed exactly once.
- Accepted flip A followed by accepted flip B on one CRTC: A becomes current
  on A's event and is retired only when B's event confirms replacement.
- Accepted flip whose logical Present record was destroyed: the physical
  event still updates current scanout and retires the prior frame without
  calling into the dead Present/Screen state.
- Screen close issues a tracked disable/replacement; resources are released
  only after its confirmed completion.
- Missing event/device error: no indefinite server wait, no early release, and
  metadata Present is disabled until a safe fd/entity teardown.
- Ordinary vblank, DRI2, non-metadata Present, copy and TearFree behavior
  remains unchanged.

No Xserver source, Present wire ABI, driver-facing ABI or HDR extension ABI
was changed by this audit.


## 30.56 — Screen-generation versus driver/entity object lifetime (source audit, 2026-12-01)

This follow-up narrows the lifetime question in §30.55. It is source evidence
and a design refinement, not implementation authorization.

### Verified object lifetimes

Against Xserver master `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`:

- `xf86CrtcCloseScreen()` in `hw/xfree86/modes/xf86Crtc.c` clears the
  generation-owned `randr_crtc` and `randr_output` pointers because the DIX
  resources have already been freed. It does not destroy the `xf86Crtc`
  objects or their driver-private records.
- The modesetting `CloseScreen()` calls `ms_vblank_close_screen()` and
  `drmmode_free_bos()`, but does not free `modesettingRec` or close the DRM
  fd. `FreeScreen()` later frees `modesettingRec` and decrements the shared
  entity fd reference; the DRM fd is closed only when that final entity
  reference reaches zero.
- `ms_setup_entity()` allocates `modesettingEntRec` in Xorg's entity-private
  storage. It is shared by the entity's heads and is not freed by the
  modesetting driver's `FreeScreen()` path.
- The DRM event handler is registered per server generation with the current
  `ScreenPtr` closure, while the per-`ScrnInfo` `modesettingRec` and
  `xf86Crtc` objects survive an ordinary server-generation ScreenClose/
  ScreenInit cycle. The old RandR pointers do not survive and must not be used.

### Design refinement

For a single screen, the existing `ScrnInfo`/modesetting/CRTC objects appear
to outlive the Screen generation; however, they do not necessarily outlive the
shared DRM fd when another head still owns an entity reference. Therefore the
physical-retirement owner should be attached to the shared entity/DRM-fd
lifetime, not merely to a `ScreenPtr` or one head's `modesettingRec`.

A practical split to investigate is:

- Keep the ordinary vblank queue's per-CRTC MSC ordering and logical callbacks
  unchanged.
- Give accepted pageflip entries an entity-owned physical record containing
  stable DRM CRTC identity, queue sequence, accepted/retired state, old/new FB
  identity, and references to the current/previous scanout resources.
- Do not let the physical record retain `ScreenPtr`, RandR resource pointers,
  or a callback that can enter a closed Screen generation.
- Let ScreenClose cancel the logical Present token and clear its callback.
  Keep the physical record in the entity queue until the DRM event or proven
  teardown consumes it.
- Rebind the DRM fd notification to the new generation's Screen as today, but
  dispatch old accepted pageflip records through the entity-owned state.
- Because multiple heads can share the fd and one head can be freed before the
  last entity reference closes, do not store a freed head's `xf86CrtcPtr` or
  `ScrnInfoPtr` in an entity-owned event record. Preserve the required
  per-CRTC ordering/conversion using stable CRTC-ID keyed state.

This is still a candidate architecture. The exact entity-private cleanup hook,
shared-CRTC/Zaphod ownership rules, and kernel-event ordering across heads need
verification before implementation. In particular, do not simply move the
existing queue list into `modesettingEntRec` while leaving its entries'
`crtc`, `scrn`, or callback pointers unchanged.

No Xserver source, Present wire ABI, driver-facing ABI or HDR extension ABI
was changed by this audit.



## 30.57 — RMFB semantics and pageflip MSC-ordering constraints (source audit, 2026-12-01)

This follow-up checks the ScreenClose framebuffer-removal path against the
accepted-pageflip queue model. It is source evidence and a design refinement,
not implementation authorization.

### Xserver ownership and FB-ID transition

Against `X11Libre/xserver:master` at
`ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`:

- `drmmode_free_bos()` removes `drmmode->fb_id` with
  `drmModeRmFB()`, immediately clears the userspace ID, destroys the front
  GBM BO, and destroys per-CRTC cursor and TearFree BOs. It does not check the
  RMFB return value.
- In the ordinary pageflip path, `flipdata->old_fb_id` is assigned the
  previous `drmmode->fb_id`; the new front BO is imported into a new
  `drmmode->fb_id`. The normal completion handler removes the old ID only
  after the final per-CRTC event. The abort handler does not retire it.
- Therefore ScreenClose's `drmmode->fb_id` and an outstanding flip's
  `old_fb_id` are different sides of the transition: the former is the newly
  imported target, while the latter is the prior framebuffer. Removing the
  current userspace ID during close does not itself reconcile the accepted
  flip's event record or retire its old framebuffer.
- The queue allocation records `crtc`, `scrn`, and callback data. A successful
  `drmmode_crtc_flip()` returns from `queue_flip_on_crtc()` without setting
  `kernel_queued`; ScreenClose can consequently take the immediate-abort path
  even after KMS accepted the submission.

### Linux RMFB is not a userspace-observable disable confirmation

Against `torvalds/linux:master` at
`19cc08c1a6a650f8e54c0461ff198be6448f425d`, in
`drivers/gpu/drm/drm_framebuffer.c`:

- `drm_mode_rmfb()` removes the FB from the file's userspace lookup list.
  When references remain, it invokes `drm_framebuffer_remove()` through a
  work item and flushes that work before returning.
- For atomic drivers, `drm_framebuffer_remove()` calls
  `atomic_remove_fb()`, which builds a state clearing planes using that FB
  (and may retry with CRTC disable on `-EINVAL`) and calls
  `drm_atomic_commit()`.
- Crucially, `drm_framebuffer_remove()` is void: a failure from
  `atomic_remove_fb()` is emitted as a kernel `WARN()` but is not propagated
  to `drm_mode_rmfb()`. The RMFB ioctl can therefore return success after the
  internal atomic removal failed.
- Even when internal removal succeeds, RMFB provides no pageflip event,
  sequence token, or userspace callback identifying when the display has
  stopped using that FB. The successful return proves removal of the userspace
  FB handle, not a DDX-consumable scanout-retirement event.

Consequently, do not use a successful `drmModeRmFB()` return as the proof
required to release an Xserver-owned Present pixmap or HDR scanout record.
RMFB remains useful for kernel cleanup, but the DDX needs its own explicit
accepted-commit/event retirement and error/quarantine policy. Do not infer that
RMFB always fails to disable scanout; the finding is that its return value is
not sufficient evidence for the DDX's lifetime decision.

### MSC ordering is part of the shared event queue contract

The same Xserver source audit confirms that:

- `ms_drm_sequence_handler()` locates the queued entry by sequence, converts
  the event's kernel frame counter through `ms_kernel_msc_to_crtc_msc()`,
  and then dispatches all expired entries for that CRTC in queue order.
- The conversion updates `msc_prev` and `msc_high` in
  `drmmode_crtc_private`; queued-MSC admission also updates
  `next_msc` there. The queue's `msc` and `kernel_queued` fields participate
  in selecting the next event.
- A physical pageflip retirement record cannot simply be moved to an
  entity-owned list and omitted from the shared event-ordering path. Doing so
  risks reordering later ordinary vblank/Present events relative to an older
  accepted pageflip.
- Stable CRTC ID is necessary but not sufficient: if the entity owns ordering
  across a head's lifetime, the MSC wrap/conversion and next-MSC state must
  also have a defined lifetime and owner keyed to that CRTC ID. Ordinary
  vblank callback dispatch may remain generation-bound, but the ordering
  placeholder for an accepted physical flip must remain visible until its
  event is consumed or a separately proven teardown path resolves it.

### Refined implementation constraints

1. Preserve an accepted pageflip's place in per-CRTC event ordering even after
   its logical Present callback is cancelled.
2. On event consumption, update physical scanout state and retire the prior
   frame independently of whether the logical callback remains live.
3. Treat ScreenClose's RMFB/BO cleanup as a cleanup request, not as the
   physical-retirement acknowledgement for an accepted pageflip.
4. Keep any possibly active resources quarantined if neither a corresponding
   DRM event nor a separately verified disable/teardown outcome is available.
5. Preserve existing non-metadata vblank, Present, DRI2 and TearFree ordering
   and callback behavior; do not solve the HDR case by weakening the shared
   queue's established ordering semantics.

No Xserver source, Present wire ABI, driver-facing ABI or HDR extension ABI
was changed by this audit.



## 30.58 — Entity-private lifetime and borrowed DRM-fd teardown (source audit, 2026-12-01)

This follow-up checks whether the proposed entity-owned retirement state can
use `modesettingEnt` lifetime and `fd_ref == 0` as its cleanup boundary.
It is a source audit, not implementation authorization.

Against `X11Libre/xserver:master` at
`ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`:

- `ms_setup_entity()` allocates `modesettingEntRec` in Xorg entity-private
  storage only when the slot is empty. The modesetting `FreeScreen()` path
  does not free this entity-private allocation.
- For the ordinary opened-device path, `ms_get_drm_master_fd()` stores the
  fd in `ms_ent->fd` and sets `fd_ref = 1`; subsequent heads reuse that fd
  and increment the reference count. The final `FreeScreen()` decrements the
  count and closes the fd for the ordinary PCI/opened-platform paths.
- For `XF86_PDEV_SERVER_FD`, the fd comes from the platform device's
  server-owned fd attribute. The final `FreeScreen()` deliberately skips
  `ms_close_hw()` for this case, then clears `ms_ent->fd`. The server remains
  the fd owner; `fd_ref == 0` is therefore not proof that the underlying DRM
  file has been closed or that kernel scanout state has been torn down.
- The entity-private allocation has no modesetting-owned destructor in this
  path. A future entity-owned physical queue must define both its logical
  retirement boundary and how state is reset when an owned fd is closed,
  without assuming that every final screen reference closes the kernel file.
- On borrowed/server-owned fd paths, unresolved accepted submissions and
  possibly active scanout resources may need to remain quarantined beyond
  `FreeScreen()`. Releasing them merely because `fd_ref` reached zero would
  be unsafe. The exact server/platform owner teardown notification is not yet
  identified.

### Consequences

1. Attach physical records to the entity-private owner only after defining
   fd identity and ownership mode explicitly.
2. Distinguish entity screen-reference count from actual DRM-file lifetime.
3. Clear or free physical state only on a verified owned-fd close, a proven
   replacement/disable, or another explicit owner teardown event.
4. For borrowed fds with no such notification, retain bounded/quarantined
   state rather than treating `FreeScreen()` as proof of kernel teardown.

No Xserver source, Present wire ABI, driver-facing ABI or HDR extension ABI
was changed by this audit.



## 30.59 — DRM event-dispatch context ownership (source audit, 2026-12-01)

This follow-up checks the callback context used to consume accepted events
after ScreenClose. It is source evidence and a design constraint, not
implementation authorization.

Against `X11Libre/xserver:master` at
`ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`:

- `drmEventContext` is currently stored in each `modesettingRec`, not in
  `modesettingEntRec`. ScreenInit initializes its version and handler
  functions; both the registered fd notifier and synchronous
  `ms_flush_drm_events()` / `ms_drain_drm_events()` resolve it through a
  `ScreenPtr`.
- The registered `SetNotifyFd()` closure is the Screen passed by the first
  head that registers a shared entity fd. Later heads increment
  `fd_wakeup_ref` but do not replace the closure. The close path only removes
  the notifier when the reference count reaches zero; it does not rebind the
  closure if the first registering Screen is closed while another head still
  holds a reference. Verify the Xorg close ordering/guarantees before relying
  on this being harmless for all shared-head lifecycles.
- The event-context fields are initialized to the same modesetting handlers
  for each Screen. The DRM fd is entity-shared, so an entity-owned event
  context is a plausible way to remove the Screen pointer from fd event
  dispatch. This alone is not sufficient: queue entries, physical callbacks,
  and MSC conversion state must also be generation-safe.
- Synchronous queue-flush helpers also take `ScreenPtr` and use
  `modesettingRec`; they cannot be used to drain entity-owned records after
  the originating head has been freed. Any replacement must preserve their
  existing behavior for live generation-bound callers while giving physical
  retirement an fd/entity-scoped dispatch path.

### Design constraints

1. Move the DRM event context and fd-notify closure to an owner whose lifetime
   matches the actual fd, not a Screen generation.
2. Keep synchronous event flushing for live Screen operations separate from
   any generation-independent physical retirement dispatcher.
3. Do not retain the first registering Screen as the implicit owner of a
   shared entity fd.
4. Verify shared-head close ordering and notifier reference semantics before
   implementation; do not assume that a refcount alone makes a Screen closure
   safe.

No Xserver source, Present wire ABI, driver-facing ABI or HDR extension ABI
was changed by this audit.



## 30.60 — Screen-generation lifetime and a simpler DRM event dispatcher (source audit, 2026-12-01)

This section corrects and narrows the earlier §30.59 event-context concern.
It distinguishes DIX ScreenClose/server regeneration from actual ScrnInfo
deletion and records a simpler candidate architecture. It is not
implementation authorization.

### The ScreenPtr notifier closure is not proven to dangle on ordinary reset

Against `X11Libre/xserver:master` at
`ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`:

- `xf86DeleteScreen()` invokes the driver's `FreeScreen()`, clears entity
  association, and frees `ScrnInfoRec`. Its in-tree call sites are in the
  pre-server bus/configuration matching path; the examined call path removes
  screens that have no matching configured Screen section.
- A normal server-generation reset invokes the DIX/DDX CloseScreen chain but
  does not invoke `xf86DeleteScreen()` or modesetting `FreeScreen()`.
  The `ScrnInfoRec`, `modesettingRec`, `xf86Crtc` objects and their
  driver-private CRTC state therefore remain allocated across that reset.
  `xf86CrtcCloseScreen()` clears RandR resource pointers only; it does not
  free the CRTC objects or their driver-private records.
- The modesetting fd notifier is registered once per shared entity per server
  generation. Additional heads only increment `fd_wakeup_ref`; the first
  head's Screen closure is retained until the last head unregisters it.
  During ordinary reset that Screen/ScrnInfo storage is still alive until
  the generation close sequence completes. The earlier claim that this
  closure necessarily becomes a dangling pointer when the first head closes
  was too strong and is not established by the inspected lifecycle.
- `SetNotifyFd()` replaces the stored callback/data when called again for
  the same fd; modesetting avoids that call for additional heads in the same
  generation. Its `HandleNotifyFd()` simply forwards the stored data to the
  callback.
- The per-Screen `drmEventContext` currently contains the same version and
  same three static callbacks for every modesetting Screen. The callbacks
  do not use context-specific private data. A process-static event context
  and a notifier callback that dispatches by fd (with no Screen closure)
  are therefore a simpler candidate than moving the context into
  `modesettingEntRec`.

The notifier closure may still deserve removal as cleanup hardening, but it
must not be described as a demonstrated ordinary-reset UAF. A separate
runtime path that deletes a Screen after event registration while another
head retains the fd has not been found in the examined in-tree lifecycle.

### Queue and CRTC state can survive ordinary server regeneration

- `ms_drm_queue` is already a process-static global queue. Its source comment
  explicitly says entries retain CRTC/Screen references so outstanding
  kernel events can be dealt with at server regeneration without closing the
  DRM fd.
- `ScrnInfoRec`, `modesettingRec`, `xf86Crtc`, and
  `drmmode_crtc_private_rec` persist over ordinary CloseScreen/server reset.
  In particular, `ms_kernel_msc_to_crtc_msc()` uses only
  `crtc->driver_private` to update `msc_prev` and `msc_high`; it does not
  need the cleared RandR CRTC resource pointer.
- Therefore, for the ordinary generation-reset problem, it may be possible
  to retain the existing `xf86CrtcPtr` and per-CRTC MSC conversion state in
  the global queue. An entity-owned stable-ID map is not yet justified solely
  to cross a server-generation boundary.
- The obstacle is instead the payload: `ms_crtc_pageflip` references
  `ms_flipdata`, which contains `ScreenPtr`, Present event callbacks and
  logical abort callbacks. `ms_pageflip_abort()` frees those references,
  and a later physical event must not dereference them.
- `ms_vblank_screen_init()` currently calls `xorg_list_init(&ms_drm_queue)`
  for every ScreenInit. Since the queue is process-global, this reinitializes
  it for every screen and every generation. A retained-physical-record design
  must initialize it once, not detach records on the next ScreenInit. This
  must be done with an explicit one-time initialization invariant and tests
  for multiple screens and repeated server generations.
- `ms_drm_abort_scrn()` runs at each screen close. Accepted records should
  have their logical side cancelled exactly once while remaining in the
  global queue for physical event ordering/retirement. Unaccepted queue
  requests may still be removed immediately.

### Revised candidate split

For the ordinary server-generation case, prefer the least invasive model:

1. Keep the existing process-global queue and its sequence/MSC ordering.
2. Keep the existing CRTC pointer and driver-private MSC wrap state while
   `ScrnInfoRec`/CRTC objects persist across reset.
3. Initialize the global queue once for process lifetime; never reset it in
   each ScreenInit.
4. Split each accepted pageflip's queue payload into:
   - a physical per-CRTC record containing only data needed to consume the
     DRM event, preserve queue ordering, and retire FB ownership; and
   - a logical Present/DRI completion object that can be cancelled/freed at
     CloseScreen and is never dereferenced by a later physical event.
5. On event consumption, always run physical retirement; run logical
   completion only if it remains live. Logical abort must not destroy the
   physical record.
6. Treat actual `FreeScreen()`/FD close as a separate terminal boundary.
   Before relying on it to release any retained state, prove that all
   records for that file description are either consumed or that the kernel
   teardown makes client pixmap reuse safe. Borrowed/server-owned FDs still
   require a separate owner-lifetime policy.

### Remaining open questions

- Confirm every `xf86DeleteScreen()` call site and whether any runtime
  reconfiguration path can invoke it after modesetting event registration.
- Determine whether an owned DRM fd close is sufficient for client pixmap
  reuse when a framebuffer remains active in kernel scanout state; do not
  equate file-handle closure with a confirmed display disable.
- Define physical multi-CRTC aggregation: the old FB may be retired only
  after every CRTC that accepted the new FB has physically completed the
  transition (or a confirmed teardown/disable supersedes it).
- Define partial-submit failure, lost-event quarantine, and how the
  current-scanout FB is represented after `drmmode_free_bos()` clears the
  userspace `fb_id`.

No Xserver source, Present wire ABI, driver-facing ABI or HDR extension ABI
was changed by this audit.



## 30.61 — Partial multi-CRTC flip submission and per-CRTC scanout ownership (source audit, 2026-12-01)

This audit follows the pageflip submission loop through
`drmmode_crtc_flip()`. It exposes an additional lifetime case that must be
handled before implementing the physical/logical payload split.

### Submission is per CRTC and can partially succeed

Against `X11Libre/xserver:master` at
`ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`:

- `ms_do_pageflip()` imports one new FB and then loops over enabled CRTCs,
  calling `queue_flip_on_crtc()` separately for each.
- `drmmode_crtc_flip()` submits an independent nonblocking
  `drmModeAtomicCommit()` in atomic mode, or an independent
  `drmModePageFlip()` in legacy mode. There is no single all-CRTC atomic
  transaction covering the loop.
- If a later CRTC submission fails after earlier CRTCs accepted the new FB,
  `do_queue_flip_on_crtc()` aborts only the failed CRTC's unaccepted queue
  entry. `ms_do_pageflip()` then follows `error_undo`; when accepted entries
  remain, it drops its local reference and returns while those accepted events
  are still pending.
- The accepted events eventually decrement the shared `flip_count`. The last
  completion calls the logical handler and removes the single
  `flipdata->old_fb_id`.
- Thus the current aggregate completion count describes only submitted
  per-CRTC events. It does not prove that every CRTC which was scanning the old
  FB has switched away from it. A CRTC whose submission failed may still be
  scanning the old FB when the last accepted CRTC event arrives.
- RMFB then attempts to remove the old FB from any remaining active plane
  usage, but as documented in §30.57 its return value is not a reliable
  userspace confirmation that this removal succeeded.

### One old_fb_id is not enough after a partial submission

A shared `drmmode->fb_id` is used as the target for each CRTC, and
`flipdata->old_fb_id` records the previously shared FB. Once one CRTC has
advanced and another has not, the actual current scanout diverges by CRTC.
A later flip's global `old_fb_id` is then not necessarily the actual previous
FB on every CRTC.

A physical retirement model must therefore represent scanout per CRTC, not
just count all events belonging to one logical flip:

- Track the currently scanned FB (or a conservative set of possible FBs) for
  each CRTC.
- On successful submission, record a pending transition for that CRTC.
- On its matching DRM event, commit that CRTC's current-FB transition and
  remove the CRTC from the prior FB's possible-scanout set.
- On submission failure, leave that CRTC's current scanout unchanged.
- Retire an FB only when no CRTC can still be scanning it, or when an explicit
  confirmed disable/teardown supersedes the reference.
- If the initial current FB cannot be established reliably, represent it as
  unknown/conservative rather than assuming that a global `fb_id` proves
  every CRTC has the same scanout state.

### Multi-CRTC physical/logical record split

A viable candidate is:

- A flip transaction object owns the new FB ID, the set of participating
  CRTC transitions, and the logical Present/DRI completion object.
- Each per-CRTC queue entry owns a physical transition record:
  stable-for-generation CRTC identity, prior/current FB association,
  target FB ID, accepted flag and completion state.
- The queue entry becomes physically accepted only after
  `drmmode_crtc_flip()` returns success. The Xserver event loop is
  single-threaded here; no DRM event callback is dispatched between ioctl
  success and setting the queue record accepted. The retry path may dispatch
  older events before the current ioctl succeeds, so acceptance must be
  recorded only after the successful return.
- ScreenClose cancels the transaction's logical callback once. It must not
  free accepted physical transition records.
- Event consumption always completes the physical transition and updates the
  per-CRTC current-FB map. It invokes the logical transaction callback only
  while that callback remains live.
- If an event never arrives, retain the transition and all possibly active FB
  ownership in quarantine; do not synthesize completion from timeout or RMFB.

The old FB may be retired once every CRTC that could still use it has either
completed a later transition away from it or undergone a separately confirmed
disable. This condition is stronger than “all events for the flip that
originally introduced the new FB have arrived.”

### Tests required before implementation is considered safe

Add regression coverage for at least:

1. All CRTCs accept and complete one flip: old FB retires only after the last
   per-CRTC event.
2. First CRTC accepts, second CRTC rejects: first CRTC advances, second
   remains on old FB; old FB is not retired.
3. A later flip succeeds on the previously failing CRTC: old FB retires only
   after that CRTC's completion.
4. Multiple flips overlap on different CRTCs and events arrive in different
   cross-CRTC orders; per-CRTC ordering and FB references remain correct.
5. ScreenClose occurs after partial acceptance; logical callback is cancelled
   once, while physical records survive and retire independently.
6. Missing event/device loss: no logical reuse or physical FB release is
   fabricated; resources remain quarantined until verified teardown.
7. Repeated server generations and multiple Screens: queue initialization
   occurs once and retained records remain reachable.

No Xserver source, Present wire ABI, driver-facing ABI or HDR extension ABI
was changed by this audit.



## 30.62 — Initial/current scanout FB is per-CRTC and path-dependent (source audit, 2026-12-01)

A follow-up of `drmmode_crtc_get_fb_id()` shows that even before a partial
pageflip failure, `drmmode->fb_id` is not a universal representation of the
FB scanned out by every CRTC.

Against `X11Libre/xserver:master` at
`ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`:

- `drmmode_crtc_get_fb_id()` selects a CRTC's framebuffer from several
  sources: a PRIME pixmap FB, the shared front FB for reverse PRIME, the
  TearFree buffer, a rotation FB, or the shared `drmmode->fb_id`.
- If the selected FB ID is zero, it imports `drmmode->front_bo` and stores
  the resulting ID in `drmmode->fb_id`.
- The ordinary `ms_do_pageflip()` path passes the shared
  `ms->drmmode.fb_id` to each CRTC, but mode-setting and other display paths
  can select the per-CRTC PRIME/TearFree/rotation FB instead.
- Consequently a correct current-scanout map must be initialized and updated
  from the FB actually committed for each CRTC, not seeded from one global
  `drmmode->fb_id` assumption.
- The map must also observe every operation that can replace or disable a
  CRTC's scanout, not just Present pageflips: successful modesets,
  DPMS/CRTC disable, TearFree flips and relevant PRIME/rotation transitions.
  Otherwise a non-Present transition can invalidate the retirement decision
  for an HDR-bearing frame.

### Refined tracking rule

Model per-CRTC scanout as an explicit state updated only by the successful
commit path that actually programs that CRTC:

`{crtc identity, current fb, pending target fb, transition token, completion state}`.

For asynchronous pageflips, transition completion comes from the matching DRM
event. For synchronous modesets/disable, use the actual commit result and
whatever completion guarantee the selected KMS API provides; do not treat a
request that merely started or a userspace FB-handle removal as equivalent.
Unknown initial state remains conservative until a successful modeset/query
establishes it.

This expands §30.61's per-CRTC map requirement: it must be shared by all
modesetting scanout-changing paths, or those paths must first be serialized
against HDR/Present and explicitly invalidate/quarantine the affected state.

No Xserver source, Present wire ABI, driver-facing ABI or HDR extension ABI
was changed by this audit.


## 30.63 — Initial primary-plane scanout query and atomic OUT_FENCE_PTR (source audit, 2026-12-01)

This audit checks two possible inputs to the per-CRTC physical-retirement model.
It is design evidence, not implementation authorization.

### Initial scanout can be queried from the primary plane

Linux DRM's GETPLANE UAPI returns both the plane's current `crtc_id` and
current `fb_id`. The kernel implementation reads these from the current
atomic plane state (or the legacy plane fields when no atomic state exists).
The existing modesetting driver already enumerates planes with
`drmModeGetPlane()` in `drmmode_crtc_create_planes()`, classifies primary
planes, prefers one already attached to the CRTC being initialized, and
retains its selected plane ID.

Consequences for a future scanout map:

- At initial discovery, query the selected primary plane's current state and
  seed that CRTC's current FB only when the returned `crtc_id` equals the
  target CRTC ID. A compatible fallback plane selected while no plane is
  currently attached is not evidence of current scanout; keep the state
  unknown in that case.
- Do not infer the current FB from `drmmode->fb_id` or
  `drmModeGetCrtc()->buffer_id`.
- Treat `fb_id == 0` as no framebuffer attached to that plane, not as a
  successful disable confirmation for other planes or the CRTC.
- This is a point-in-time baseline. All later successful modesets, plane
  changes, disables and pageflips must update/invalidate the map, and
  in-flight commits must be reconciled before using the snapshot.
- The driver currently frees the selected `drmModePlane` after retaining
  `plane_id`; it does not preserve the returned `fb_id` as scanout state.

References: Linux DRM UAPI `struct drm_mode_get_plane` documents
`crtc_id` as the current CRTC and `fb_id` as the current FB:
https://docs.kernel.org/6.11/gpu/drm-uapi.html
The kernel GETPLANE implementation reads those fields from current plane
state:
https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/drm_plane.c

### Atomic OUT_FENCE_PTR is an alternative per-CRTC flip-completion signal

The DRM KMS documentation specifies the optional CRTC `OUT_FENCE_PTR`
property. On a successful real atomic commit, userspace receives a sync-file
FD; its fence signals when all framebuffers included in that commit for that
CRTC have been scanned out. The documentation states that this is represented
internally by the same `drm_pending_vblank_event` mechanism used for normal
DRM flip events. The atomic commit `flip_done` completion is signalled at the
same time as the DRM event or out-fence.

Implications:

- OUT_FENCE_PTR is not a stronger hardware-completion guarantee than the
  matching pageflip event. It is an alternate handle for the same per-CRTC
  flip-completion boundary.
- It may still be useful as an independently pollable physical-retirement
  token: the sync-file FD can be owned by the physical record rather than
  relying exclusively on a Screen/Present callback payload. Its FD ownership,
  poll integration, error handling and close-generation lifetime would need
  explicit design.
- The property is optional and per CRTC. Probe it by name and use only when
  present; retain the existing DRM-event path as fallback. It applies only to
  atomic commits, not the legacy `drmModePageFlip()` path.
- A successful nonblocking atomic commit return still means accepted, not
  completed. An out-fence FD must not be treated as signalled at submission.
  Failed or TEST_ONLY commits do not provide a usable completion fence.
- A fence does not identify which old FB is current, solve partial multi-CRTC
  submission, or replace per-CRTC current-FB accounting. It only supplies the
  completion signal for that CRTC's accepted commit.

References: Linux DRM KMS documentation, Explicit Fencing Properties and
`drm_crtc_commit.flip_done`:
https://www.kernel.org/doc/html/next/gpu/drm-kms.html
https://kernel.org/doc/html/v6.9/gpu/drm-kms.html

### Updated candidate direction

Use GETPLANE as the initial per-CRTC primary-plane baseline where it yields an
unambiguous attached FB. Keep the existing pageflip event as the canonical
ordering/MSC notification path. Evaluate OUT_FENCE_PTR as an optional
generation-independent retirement token for accepted atomic submissions,
not as a replacement for the shared event queue or current-scanout map.
Legacy pageflips and drivers without OUT_FENCE_PTR continue to require event
retirement and conservative quarantine on unrecoverable event loss.

No Xserver source, Present wire ABI, driver-facing ABI or HDR extension ABI
was changed by this audit.


## 30.64 — Modesetting scanout-changing call-site inventory (source audit, 2026-12-01)

Against X11Libre/xserver master `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`,
the modesetting DDX has several independent ways to change the primary
scanout FB. This inventory is needed before adding per-CRTC current-FB state.

### FB selection

`drmmode_crtc_get_fb_id()` selects, in priority order:

1. a per-CRTC PRIME pixmap FB (or shared FB in reverse-PRIME mode);
2. the active TearFree back buffer;
3. a rotation FB;
4. the shared `drmmode->fb_id`.

If the selected FB ID is zero, it imports `front_bo` and uses the resulting
shared FB ID. Therefore every modeset/flip caller must record the FB actually
selected for that CRTC, not a global front-FB assumption.

### Operations that change scanout

- `drmmode_crtc_set_mode()`: atomic path submits a blocking atomic request
  containing the target CRTC's ACTIVE/MODE_ID and primary-plane FB_ID, and
  may also disable other CRTCs whose outputs are orphaned by the reassignment.
  Legacy path uses blocking `drmModeSetCrtc()`. A successful non-test commit
  is a synchronous transition boundary for every CRTC changed by that request;
  failed/test-only requests must not update scanout state.
- `drmmode_set_dpms()`: builds one atomic request spanning all CRTCs and
  unassigned connectors, and may program a selected FB when reactivating a
  CRTC that needs a modeset. Important: it currently calls
  `drmModeAtomicCommit()` without assigning/checking its return value, then
  updates DIX DPMS state regardless. A scanout tracker cannot treat this path
  as a confirmed transition until error handling is corrected or the actual
  result is otherwise represented.
- `drmmode_output_disable()` and `drmmode_crtc_disable()`: blocking atomic
  requests can detach a connector and/or disable a CRTC. Track the affected
  CRTC only after successful commit.
- `drmmode_crtc_flip()`: atomic path submits a nonblocking primary-plane FB
  change for one CRTC and returns acceptance; its matching event (or optional
  OUT_FENCE_PTR) is the completion boundary. Legacy path submits
  `drmModePageFlip()`; when source coordinates differ it first issues
  `drmModeSetPlane()` with the target FB, which is itself a scanout-changing
  operation and must not be hidden inside a later pageflip assumption.
- `drmmode_SharedPixmapFlip()`: submits `drmModePageFlip()` directly rather
  than using `drmmode_crtc_flip()`. It allocates a DRM queue sequence, but its
  physical submission and abort lifetime must be included in the same model.
- TearFree's actual KMS transition is `ms_do_tearfree_flip()`, which reaches
  `drmmode_crtc_flip()`; the separate `ms_tearfree_dri_flip()` records DRI
  notification against a TearFree flip and is not itself a KMS submission.
- `drmmode_set_mode_major()` drives mode, rotation and CRTC FB selection
  through `drmmode_crtc_set_mode()`; PRIME/rotation/TearFree state therefore
  changes the FB supplied to the common KMS operations above.

The source search found no other direct `drmModeAtomicCommit()`,
`drmModeSetCrtc()`, `drmModeSetPlane()` or `drmModePageFlip()` call sites
in the Xorg modesetting DDX files audited. The separate kdrive modesetting
backend has its own `drmModeSetCrtc()` use and is outside this Xorg DDX
retirement path.

### Design consequence

A tracker updated only from `ms_do_pageflip()` is incomplete. The likely
integration points are the common CRTC operations plus explicit handling for
the direct shared-PRIME pageflip path. Atomic requests affecting multiple
CRTCs must report every changed CRTC/FB transition, including implicit
orphan-CRTC disables. Blocking modesets/disable operations may establish
completion after successful return; nonblocking flips require their per-CRTC
completion event/fence. The DPMS path's ignored commit result is a concrete
obstacle to trustworthy transition accounting.

No source or ABI change was made.


## 30.65 — Synchronous KMS operation return is not a universal retirement token (source audit, 2026-12-01)

Sources inspected: X11Libre/xserver master
`ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`, Linux DRM source commit
`19cc08c1a6a650f8e54c0461ff198be6448f425d`.

### Atomic commit semantics

- `drmModeAtomicCommit()` without `DRM_MODE_ATOMIC_NONBLOCK` calls the
  kernel's blocking `drm_atomic_commit()`, which invokes the driver's
  `atomic_commit(..., nonblock=false)` callback. This is distinct from the
  nonblocking pageflip path used by `drmmode_crtc_flip()`.
- With the generic `drm_atomic_helper_commit()`, the blocking path runs
  `commit_tail()` inline. The default helper tail programs modeset disables,
  planes and enables, signals hardware-commit completion, waits for a VBlank
  on active CRTCs, then cleans up old planes/framebuffers.
- That wait is `drm_atomic_helper_wait_for_vblanks()`, not
  `drm_atomic_helper_wait_for_flip_done()`. It skips CRTCs for which
  `drm_crtc_vblank_get()` fails and logs (but does not propagate) a timeout
  after one second. Custom drivers may supply their own atomic commit/tail
  implementation.
- Therefore, a successful blocking atomic ioctl is evidence that the driver's
  blocking commit callback returned success, but it is not a portable,
  unconditional proof that every old framebuffer has passed a hardware
  scanout-retirement boundary. Do not turn it into such a guarantee without
  a driver-specific contract or an explicit completion fence.
- A successful `DRM_MODE_ATOMIC_TEST_ONLY` commit is validation only and
  never updates the scanout map.

### GETPLANE is state observation, not completion

Linux `drm_mode_getplane()` reads the current DRM software plane state
(`plane->state->crtc/fb`, or legacy `plane->crtc/fb`). For nonblocking
atomic commits, the software state is swapped before asynchronous hardware
commit work runs. Consequently, GETPLANE can report the new FB while the
old FB may still be physically scanned out. It is suitable for initial
state discovery and reconciliation when no transition is outstanding, but
not as a substitute for flip completion.

### Legacy SETPLANE special case in modesetting

In the legacy branch of `drmmode_crtc_flip()`, when source coordinates
change, Xserver first calls `drmModeSetPlane()` with the *target* FB, then
calls `drmModePageFlip()` with that same FB. The SETPLANE update is itself
scanout-changing; the subsequent pageflip event must not be assumed to be the
first point at which the FB became current. If SETPLANE succeeds and the
following PAGE_FLIP fails, the target may already have replaced the old FB.
This path needs explicit transition handling (or restructuring) before a
per-CRTC tracker can safely infer state from the pageflip event alone.

### Stronger completion evidence

- The DRM UAPI documents per-CRTC `OUT_FENCE_PTR` as a sync-file fence
  signalled when all framebuffers in that atomic commit for that CRTC have
  been scanned out. It is backed by the same pending-vblank-event machinery,
  but gives userspace a pollable FD and is the clearest generic atomic
  retirement token found in this audit.
- Use it for atomic transitions where the property exists, including
  blocking modeset/disable commits if the driver supports it; poll/retain the
  FD until signalled. It remains optional and does not cover legacy
  SETCRTC/SETPLANE/PAGE_FLIP ioctls.
- For atomic devices without OUT_FENCE_PTR and legacy devices, only treat
  a transition as retired where the actual driver/API path supplies a
  documented completion guarantee. Otherwise retain/quarantine the old FB
  ownership rather than guessing from ioctl success or GETPLANE state.
- The modesetting DPMS path currently discards the return from
  `drmModeAtomicCommit()`; this must be fixed before any success-based
  state accounting is attempted there.

### Updated direction

Per-CRTC state needs separate notions of (a) requested/accepted software
state, (b) physical scanout transition in flight, and (c) confirmed physical
completion. GETPLANE seeds state only in the absence of an in-flight
transition. Atomic OUT_FENCE_PTR is the preferred optional completion token;
existing DRM events remain the shared ordering/MSC mechanism and the legacy
fallback. Missing or unsupported completion evidence means conservative
retention, not a synthetic retirement.

No Xserver source, Present wire ABI, driver-facing ABI or HDR extension ABI
was changed.


## 30.66 — Per-CRTC transition state machine and legacy partial submission (design proposal, 2026-12-01)

This proposal follows §§30.61–30.65. It is an internal DDX lifetime model;
it does not alter Present or introduce a wire ABI.

### Per-CRTC state

Keep state per DRM CRTC identity, not per global `drmmode->fb_id`:

- `confirmed_fb`: last FB whose physical replacement/disable has a
  confirmed completion boundary; may be unknown.
- `possible_fb`: FBs that may still be scanned out because a transition
  was accepted but not confirmed, or because state was inherited/observed
  without a reliable baseline.
- ordered pending transition records: target FB, previous possible FB set,
  accepted stage, completion source, and physical resource ownership.
- Do not collapse this into one global `old_fb_id`; independent per-CRTC
  submission means partial success can leave CRTCs on different FBs.

An accepted transition moves its target into the possible set but does not
remove the prior FB. A confirmed per-CRTC completion makes the target the
confirmed FB and removes the old FB from that CRTC's possible set. A FB can
be retired only when no CRTC's possible set contains it and no outstanding
record owns it.

### Submission/completion split

Each KMS operation must report three distinct outcomes:
1. not submitted / rejected (no scanout state change);
2. accepted or synchronously applied, but physical retirement not yet
   confirmed;
3. physical completion confirmed by the operation's documented completion
   token.

For asynchronous pageflips, queue admission and successful ioctl acceptance
are separate from the event that completes the transition. Queue entries
must become `kernel_queued` only after successful submission. Logical
Present cancellation must not destroy the accepted physical record.

### Legacy SETPLANE then PAGE_FLIP

The existing legacy `drmmode_crtc_flip()` can successfully SETPLANE to the
target FB before PAGE_FLIP is attempted. If PAGE_FLIP then fails, the target
plane update has already been accepted/applied at the legacy API layer.
Therefore the current all-or-nothing return value hides a partial submission.
The operation must expose the SETPLANE stage separately, or be refactored so
the physical transition is represented before the subsequent PAGE_FLIP call.
Do not abort its physical record as if nothing happened merely because the
later PAGE_FLIP failed.

A successful SETPLANE/SETCRTC return is not promoted to a universal physical
retirement token: legacy driver callbacks do not provide the same portable
per-CRTC out-fence interface. Unless a driver-specific guarantee is
established, preserve the old FB in the possible set/quarantine.

### Atomic operations

For an atomic transition, probe the CRTC `OUT_FENCE_PTR` property. If
available, attach it to the same commit and retain the returned sync-file FD.
Its signal confirms that the commit's FBs have been scanned out for that
CRTC. The normal DRM event remains responsible for existing queue/MSC
ordering. A signalled fence can confirm physical retirement independently,
but must not cause the queue's MSC placeholder to be silently reordered or
discarded.

For an atomic commit without an out-fence, keep the transition unconfirmed
unless the actual DRM driver path has a documented completion guarantee.
A blocking ioctl return alone is not sufficient as a cross-driver contract.

### Multi-CRTC transaction

The logical flip transaction aggregates Present/DRI completion only. Each
CRTC queue entry independently owns its physical transition. If CRTC A
accepts and CRTC B rejects:
- A remains pending until A's completion token;
- B remains on its prior confirmed/possible FB;
- shared old FB remains live while B may scan it;
- aggregate logical abort/completion must not release A's physical record.

Later transitions on B can eventually remove the old FB from B's possible set.
This model also covers multiple flips with events arriving in different CRTC
orders.

### Open design boundary

The remaining difficult case is a legacy driver with no explicit retirement
token and a missing/lost pageflip event. The safe fallback is quarantine,
not a timeout-based release. The lifetime/cleanup policy for such quarantine,
including final DRM file close versus borrowed/server-owned FD, remains to be
specified before implementation.

No Xserver source change was made.



## 30.67 — DRM file release, event loss and quarantine boundary (source audit, 2026-12-01)

Sources inspected against Linux master
`19cc08c1a6a650f8e54c0461ff198be6448f425d`:
`drivers/gpu/drm/drm_file.c`,
`drivers/gpu/drm/drm_framebuffer.c`, and the DRM event helpers.

### Event lifetime when a DRM file is released

- `drm_file_free()` first calls `drm_events_release()`. Under
  `dev->event_lock`, that function unlinks every pending event from the
  closing file's pending list and sets each event's `file_priv = NULL`.
  Events already queued for userspace are removed and freed.
- A KMS operation already accepted by the driver is not thereby rolled back.
  When its completion later reaches `drm_send_event_helper()`, the helper
  still signals any kernel completion and attached DMA fence first. If
  `file_priv` is NULL, it then frees the event instead of adding it to a
  userspace event queue.
- Consequently, final release of the specific `struct file` ends the
  possibility of delivering its DRM events to userspace, but does not imply
  the physical operation was cancelled or that scanout has stopped. The
  driver/kernel completion path can still run after the userspace event
  recipient has gone away.
- `close(fd)` is not necessarily the final `struct file` release: duplicated
  descriptors and other retained references can keep the same open file
  alive. Distinguish closing the DDX's descriptor from actual DRM file
  release. Other independent DRM opens are a separate concept; they do not
  prevent this file's own `drm_file_free()`.

### What file release does to framebuffers

- `drm_file_free()` calls `drm_fb_release()` for modesetting devices.
  That function walks the closing file's framebuffer list. FBs with further
  references are passed to `drm_framebuffer_remove()`; a sole file reference
  is simply dropped.
- For atomic drivers, `drm_framebuffer_remove()` calls
  `atomic_remove_fb()`, which builds and submits a commit clearing planes
  that still reference the FB (and may retry by disabling the CRTC on
  `-EINVAL`). The work is flushed before `drm_fb_release()` returns.
- Crucially, `drm_framebuffer_remove()` is void. If `atomic_remove_fb()`
  fails, the core emits `WARN()` but does not propagate the failure through
  `drm_fb_release()` or the file-release operation. Thus file release
  attempts to remove that file's FBs from active use, but provides no
  userspace-observable success result proving that every plane was detached.
- The device-wide last-close path additionally calls
  `drm_client_dev_restore()`; this is restoration of an in-kernel DRM client,
  not a portable DDX-visible per-CRTC scanout-retirement event.
- A borrowed/server-owned FD is not released by modesetting `FreeScreen()`
  in the `XF86_PDEV_SERVER_FD` path. Its screen/entity reference count
  reaching zero is not evidence that the underlying DRM `struct file` was
  released. The DDX has no release notification merely because it stopped
  using the borrowed descriptor.

### Consequences for accepted pageflip records

1. **Actual DRM file release is an event-delivery terminal boundary, not a
   scanout-retirement boundary.** After the file is released, no future event
   can be delivered to that userspace file. An accepted KMS operation may
   nevertheless complete in the kernel; its event object is detached from
   userspace and freed at completion.
2. **An independently retained OUT_FENCE_PTR sync-file remains useful.**
   The fence is signalled by the kernel event-completion helper before it
   checks the now-NULL `file_priv`. If Xserver retains the returned sync-file
   FD, it can still observe completion after the originating DRM file's
   userspace event queue has been detached. Keep normal DRM queue ordering
   records until their ordering obligation is resolved; fence completion
   must not silently erase/reorder the MSC placeholder.
3. **Legacy pageflip events have no equivalent portable userspace token.**
   If the originating DRM file is released before its event is consumed and
   no independent completion fence exists, the physical event record becomes
   unobservable to Xserver. Do not synthesize completion from FD close,
   timeout, `fd_ref == 0`, RMFB success, or a later GETPLANE snapshot.
4. **Do not release client/Present ownership solely because the DRM file
   closed.** Kernel FB/GEM references may keep backing storage alive, but
   they do not preserve the Xserver/client ownership contract (for example,
   Present Idle/reuse). Atomic FB removal can fail without a result visible
   to the DDX. Keep unresolved scanout resources quarantined until a separate
   per-CRTC completion boundary or a documented device/driver teardown
   guarantee is established.
5. For a later server generation, a newly opened DRM file can re-establish
   current software plane state and submit a replacement/disable transaction
   with an OUT_FENCE_PTR where supported. GETPLANE alone is only a snapshot:
   it is not completion evidence for any transition still in flight. Any
   recovery design must reconcile unknown old FB IDs and all CRTCs before
   releasing quarantined client ownership.
6. For a borrowed/server-owned FD with no explicit owner close notification,
   quarantine cannot be released on `FreeScreen()`. It must remain owned by
   a process-lifetime/device-lifetime object, or be resolved through a
   separately specified owner callback/teardown contract. Do not invent a
   DDX-local inference that the server has closed it.

### Resulting policy proposal

Use three independent lifetimes:
- **DRM file/event recipient:** ends only when the actual `struct file`
  release is known; this terminates userspace event delivery for that file.
- **Physical KMS transition:** ends on its retained OUT_FENCE_PTR signal,
  a documented driver-specific completion token, or an explicitly verified
  device teardown boundary.
- **Client/X pixmap ownership:** ends only after all CRTCs that may scan the
  resource have crossed the relevant physical retirement boundary.

If the event recipient disappears before the physical transition is
confirmed, preserve the physical record and resource ownership in quarantine.
For atomic commits with a retained out-fence, continue polling that fence
even after DRM file release. For legacy/no-fence operations, require an
independent replacement/disable completion or keep the resource quarantined.
A final FD close alone is never sufficient proof of scanout retirement.

No Xserver source, Present wire ABI, driver-facing ABI or HDR extension ABI
was changed.



## 30.68 — Separate DRM event-recipient epochs from physical quarantine (design refinement, 2026-12-01)

Section §30.67 establishes that final release of a DRM `struct file` ends
userspace event delivery for that file, while accepted KMS operations may
still complete in the kernel. This suggests separating the live DRM event
ordering queue from the longer-lived physical retirement records.

### Candidate ownership split

- **Event-recipient epoch:** identify each actual DRM open-file lifetime
  (not merely the integer fd or Screen generation). Queue entries that depend
  on DRM events belong to that epoch. It owns event sequence matching,
  per-CRTC MSC ordering for that file, and generation-bound logical callbacks.
- **Physical transition record:** an accepted KMS transition belongs to the
  entity/device-lifetime physical tracker. It contains stable CRTC identity,
  target/possible FB state, retained OUT_FENCE_PTR fd when available, and
  client/BO ownership. It must not point at Screen, Present callbacks or
  generation-bound objects.
- A queue entry may reference a physical record while both are live, but
  their destruction conditions differ. Logical cancellation or event-epoch
  termination must not free a physical record that remains unconfirmed.

### When an event epoch is known to have ended

If the DDX can prove that the originating DRM `struct file` has been
released, no further DRM events can be delivered for that epoch. It can then:
- cancel all remaining epoch-bound logical callbacks exactly once;
- retire/remove that epoch's event-ordering placeholders, because no later
  event from that file can arrive to satisfy them;
- keep every accepted physical transition in the separate tracker until its
  own completion evidence arrives or it is quarantined.

This is not a timeout-based event recovery. It is valid only on verified
file-release evidence. Closing one descriptor is insufficient if another
reference may keep the same open file alive. A borrowed/server-owned fd with
no owner close notification cannot be declared a terminated epoch by
`FreeScreen()`.

### Completion and ordering details

- For atomic transitions with a retained OUT_FENCE_PTR sync-file, continue
  polling the fence after event-epoch termination. The fence can signal even
  though the DRM event helper will free the event rather than enqueue it for
  userspace. Physical retirement and event-order cleanup are therefore
  independent.
- For legacy/no-fence transitions, event-epoch termination removes the
  possibility of receiving the completion event but supplies no replacement
  physical token. Keep the physical record and client ownership quarantined.
- While the epoch remains live, a fence signal may confirm physical completion
  before its ordinary DRM event is dispatched. Do not remove/reorder the
  live MSC placeholder solely because the fence signalled. The event path (or
  explicit epoch termination) still owns event ordering.
- A new DRM open-file lifetime starts a new event epoch. It must not consume
  old-epoch event sequence values. Its per-CRTC MSC baseline and ordering
  initialization must be explicitly defined; device/CRTC scanout state remains
  in the physical tracker and is not reset merely because the event epoch
  changed.

### Open implementation questions

1. How to observe verified final `struct file` release for DDX-owned versus
   server-borrowed DRM descriptors without relying on an inaccurate entity
   screen refcount.
2. Whether the existing modesetting event queue can be minimally split into
   epoch-bound event-order records and entity-owned physical transition
   records, while retaining existing multi-head behavior.
3. How a reopened epoch initializes per-CRTC MSC conversion/admission state
   and reconciles its event sequence without confusing old and new queue IDs.
4. How legacy quarantined resources are ultimately resolved on device removal,
   driver unload, process exit or an explicit owner teardown callback.

This is a design proposal only. No Xserver source, Present wire ABI,
driver-facing ABI or HDR extension ABI was changed.



## 30.69 — Fenced replacement commit as conditional recovery barrier (design proposal, 2026-12-01)

A possible way to resolve an old accepted transition after its DRM event
recipient has disappeared is to submit a later atomic replacement on the same
CRTC from a new DRM file, with OUT_FENCE_PTR attached to that replacement.

### Kernel ordering evidence

Linux master
`19cc08c1a6a650f8e54c0461ff198be6448f425d` documents that atomic state
changes are sequenced per CRTC through `struct drm_crtc_commit`
(`Documentation/gpu/drm-kms.rst`). The current atomic helper implementation
tracks `flip_done`, prevents a nonblocking userspace commit from getting
ahead of an unfinished previous CRTC commit (`-EBUSY`), and waits for
previous commit dependencies in the helper worker. The dependency wait has a
10-second timeout and logs failure; it is not an unconditional proof that a
broken driver completed the old commit.
The CRTC OUT_FENCE signals at `flip_done`, i.e. when the new commit's
framebuffers have been scanned out.

### Conditional recovery sequence

For an atomic driver whose commit implementation correctly obeys the
per-CRTC commit-ordering contract:

1. Reopen/use a valid DRM file and determine the CRTC/primary-plane state.
2. Submit a replacement FB (or a deliberate disable) on the affected CRTC,
   with OUT_FENCE_PTR on that same commit.
3. If the driver rejects the commit as busy, do not release anything; retry
   only through a bounded, explicit recovery policy.
4. When the replacement commit's out-fence signals, the replacement frame
   has reached flip_done. Because commits on that CRTC are ordered, this can
   serve as a later physical boundary after prior accepted transitions.
5. Update the per-CRTC confirmed/possible FB state and release only resources
   that no other CRTC or transition can still reference.

This is a candidate recovery path for an old file whose event delivery ended
but whose kernel completion path still ran. It is not a generic answer to a
driver/hardware failure that prevents the earlier commit's flip_done from
completing. The helper dependency wait can time out; a driver that does not
implement the required per-CRTC sequencing cannot use this inference.

### Constraints and unresolved points

- The replacement commit must be on the same CRTC and must include a real
  replacement/disable of every plane that may still reference the old FB.
  A primary-plane-only update does not retire an old FB still used by another
  plane.
- Multi-CRTC recovery is per CRTC; do not treat one CRTC's fence as covering
  another CRTC.
- The new commit's out-fence is the physical boundary. A successful ioctl
  return or GETPLANE snapshot is not.
- Do not let the new file epoch's event sequence consume or reorder old-epoch
  entries. The fence is attached to the physical record; ordinary event queue
  bookkeeping remains separate.
- Need a safe replacement FB and a clear policy for disabled/unassigned CRTCs,
  PRIME/TearFree/rotation planes, and unknown initial state.
- Need to confirm the Xserver/libdrm property plumbing can create, retain and
  poll the out-fence FD without adding an unnecessary minimum libdrm version.

No implementation authorization or Xserver source change.



## 30.70 — Actual modesetting FD ownership and event-stream observability (source audit, 2026-12-01)

Sources inspected at X11Libre/xserver master
`ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`:
`hw/xfree86/drivers/video/modesetting/driver.c`,
`vblank.c`, and `hw/xfree86/common/xf86platformBus.c`.

### Four FD acquisition/lifetime cases

1. **Ordinary path open (`open()` / `seatd_libseat_open_graphics()`):**
   `ms_try_open()` obtains a descriptor owned by modesetting. It is shared
   across heads through `modesettingEntRec.fd` and `fd_ref`; the final
   `FreeScreen()` closes it via `ms_close_hw()`. This is a candidate
   DDX-owned event stream. The close proves final DRM `struct file` release
   only if no duplicate/other reference to that same open file was exported
   or retained elsewhere. The code review must trace any such duplication
   before using final close as a terminal epoch signal.

2. **PCI path (`drmOpen()`):**
   modesetting obtains and owns the libdrm descriptor; final `FreeScreen()`
   calls `drmClose()`. Same caveat: closing this descriptor is final only
   if no other reference to its open file remains.

3. **Global `xf86DRMMasterFd` path:**
   `get_passed_fd()` calls `dup(xf86DRMMasterFd)` and sets
   `ms->fd_passed = TRUE`. The DDX owns its duplicate descriptor, but
   `dup()` shares the same open file description / DRM `struct file` with
   the external owner. `FreeScreen()` can close the DDX descriptor in the
   ordinary non-server-FD path; that does not terminate the DRM event stream
   while the original or another duplicate remains open. This is not an
   exclusive DDX-owned event epoch.

4. **Platform `XF86_PDEV_SERVER_FD` path:**
   `ms_get_drm_master_fd()` directly assigns
   `xf86_platform_device_odev_attributes(...)->fd`; it does not duplicate
   it. modesetting advertises `SUPPORTS_SERVER_FDS`, so the platform bus
   retains ownership. `LeaveVT()` returns without dropping master.
   `FreeScreen()` deliberately does not close this descriptor, then clears
   `ms_ent->fd`. There is no DDX callback here that reports when the platform
   owner finally closes the descriptor. Entity `fd_ref == 0` is not a
   terminal event-stream signal.

### What can and cannot be observed

- An integer descriptor close is observable by the code performing it; final
  release of the underlying DRM `struct file` is not generally observable
  when other descriptors/references may exist.
- `dup()` does not create an independent DRM file/event queue. Events queued
  through one descriptor for that open file are associated with the same
  DRM file state when read through another duplicate.
- The platform-borrowed descriptor has no owner-close callback in the
  inspected modesetting/platform-bus path. Do not infer its end from
  `FreeScreen()`, `fd_ref`, `LeaveVT()`, or screen-generation reset.
- Therefore, define an event epoch using an explicit FD ownership contract:
  exclusive DDX-owned open file with no exported duplicates; or shared/
  borrowed owner-managed event stream whose lifetime is external and may be
  process/device lifetime. Do not claim kernel final release merely because
  the DDX dropped its descriptor.
- A future platform integration may add an explicit owner notification or
  reference API, but that is a separate cross-layer contract, not something
  modesetting can infer today.

### Implications for queue architecture

- The existing `ms_drm_queue` is process-global, but
  `ms_vblank_screen_init()` unconditionally reinitializes it on each
  ScreenInit. `ms_vblank_close_screen()` aborts records for a ScrnInfo;
  kernel-queued records remain as aborted entries. On a normal generation
  reset the DRM FD and `ScrnInfoRec` survive, so reinitializing the list
  loses those event matches while the kernel event recipient remains alive.
- The event sequence counter `ms_drm_seq` is process-global and should not
  be reset when a Screen generation changes. Queue initialization must be
  once-per-process (or once-per-explicit queue owner), not once per Screen.
- A queue entry currently stores `ScrnInfoPtr` and `xf86CrtcPtr`. The
  latter is used for per-CRTC MSC conversion/order state in
  `ms_drm_sequence_handler()`. If a borrowed/shared stream outlives actual
  Screen deletion, retaining this pointer is unsafe even though ordinary
  server regeneration preserves the underlying ScrnInfo/CRTC objects.
- Thus the minimal robust model is not just a global list with an init-once
  guard. It needs a stable event-stream owner and stable per-CRTC ordering
  state keyed by DRM CRTC ID, with generation-bound logical callbacks
  detached/cancelled before Screen/ScrnInfo destruction. The physical
  transition record remains independently entity/device-owned.
- On a verified exclusive DDX-owned stream close, its remaining event
  placeholders can be retired because no event can be delivered through
  that file. On shared/borrowed streams, do not retire placeholders or
  physical ownership until the external owner supplies a terminal-lifetime
  contract; absent that, use process/device-lifetime storage.

### No implementation yet

This is an audit/design refinement only. No Xserver source, Present wire ABI,
driver-facing ABI or HDR extension ABI was changed.



## 30.71 — Passed xf86DRMMasterFd descriptor accounting defect (source finding, 2026-12-01)

A concrete descriptor-accounting defect was found in
X11Libre/xserver master `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`:

- `ms_setup_entity()` allocates `modesettingEntRec` with
  `XNFcallocarray()`; `fd_ref` therefore starts at zero.
- In `ms_get_drm_master_fd()`, when `get_passed_fd()` succeeds,
  `ms->fd_passed` is set and the function returns immediately. It does not
  set `ms_ent->fd` or increment `ms_ent->fd_ref`.
- `FreeScreen()` nevertheless unconditionally decrements
  `ms_ent->fd_ref` for every `ms->fd > 0`, and closes the descriptor only
  when the resulting count is zero.
- For a fresh entity on this path, the count changes from 0 to -1, so the
  descriptor returned by `dup(xf86DRMMasterFd)` is not closed there.
- The DDX duplicate shares the external owner's DRM `struct file`; even a
  correct close of the duplicate would not prove final file release while the
  original remains open.

This is directly relevant to event-epoch ownership: the current code neither
accounts for the passed duplicate as an owned descriptor nor provides a
reliable final-release signal. It is also a likely standalone FD leak and
should be fixed with a narrowly scoped regression test.

Do not silently fold this into the HDR queue redesign. Before implementation,
decide the descriptor ownership model for passed FDs: track/close each
per-Screen duplicate independently, or make it part of an explicit refcounted
entity-owned descriptor record. Do not decrement the shared entity refcount
for a descriptor that was never registered there. Preserve the external
owner's original descriptor. A fix to descriptor accounting still does not
make the shared DRM file's final release observable.

Evidence:
- `driver.c`: `get_passed_fd()` duplicates `xf86DRMMasterFd`;
  `ms_get_drm_master_fd()` returns on that path before assigning
  `ms_ent->fd/fd_ref`; `FreeScreen()` decrements `fd_ref` unconditionally.
- `driver.h`: `modesettingEntRec.fd_ref` is an integer; it is zeroed by
  `XNFcallocarray()`.

No Xserver source change or ABI change.



## 30.72 — Runtime GPU hot-unplug invalidates the Screen-lifetime assumption (source audit, 2026-12-01)

A further audit found a live runtime Screen-deletion path that must be included
in the queue-lifetime design. The earlier conclusion that `xf86DeleteScreen()`
was only used before the server starts was incomplete.

### Confirmed runtime call chain

- `hw/xfree86/os-support/shared/drm_platform.c` handles platform DRM device
  removal and calls `xf86platformRemoveDevice(index)` for owned devices.
- `hw/xfree86/common/xf86platformBus.c::xf86platformRemoveDevice()` locates
  the associated GPU Screen, calls `dixScreenRaiseClose()`, then
  `RemoveGPUScreen()` and `xf86DeleteScreen()`.
- Modesetting `ScreenInit()` calls `ms_vblank_screen_init()`.
  Modesetting `CloseScreen()` calls `ms_vblank_close_screen()`.
- `xf86DeleteScreen()` invokes modesetting `FreeScreen()`, then frees the
  `ScrnInfoRec`.
- Thus a GPU Screen may be removed while the server and other Screens remain
  active. This is not just process exit or initial configuration cleanup.

### Two concrete queue/notifier hazards

1. **Global queue reset on dynamic ScreenInit.**
   `ms_vblank_screen_init()` unconditionally calls
   `xorg_list_init(&ms_drm_queue)`. Adding a hotplugged GPU Screen while
   another Screen has outstanding DRM events therefore detaches the existing
   process-global queue entries. The old kernel events can still be pending
   on their DRM file, but their sequence records have been lost. The queue
   must be initialized once per process/queue owner, not once per ScreenInit.

2. **Notifier closure can outlive the first Screen.**
   The first Screen for an entity calls
   `SetNotifyFd(ms->fd, ms_drm_socket_handler, X_NOTIFY_READ, screen)`.
   Additional Screens sharing that entity increment `fd_wakeup_ref` without
   replacing the closure. If the first Screen is hot-unplugged while another
   Screen still references the FD, `ms_vblank_close_screen()` decrements the
   refcount but does not call `RemoveNotifyFd()`. The notifier remains
   registered with `data == ScreenPtr` for the removed Screen. A later
   readiness callback dereferences that stale Screen to obtain ScrnInfo and
   the per-Screen event context. This is a concrete UAF risk for shared-entity
   hot-unplug.
   
   All per-Screen event contexts have the same version (4) and the same
   static vblank/pageflip/sequence callbacks. A process-global immutable
   `drmEventContext` and an FD-only notifier callback can remove the Screen
   closure entirely. If a context remains per FD, its owner must be stable
   across Screen removal.

### Queue record lifetime on hot-unplug

- `ms_vblank_close_screen()` calls `ms_drm_abort_scrn()`. Kernel-queued
  entries remain in the global list as aborted records so a later event can
  consume them; their logical abort callback runs during close.
- `xf86CrtcCloseScreen()` clears RandR resource pointers but does not destroy
  CRTC objects. The modesetting `FreeScreen()` path frees its
  `modesettingRec` and `ScrnInfoRec`; it does not explicitly destroy all
  `xf86Crtc` objects. Some CRTC storage may therefore remain allocated
  accidentally, but a queue design must not rely on leaked CRTC objects or
  driver-private state containing pointers into the freed modesetting record.
- A removed Screen's accepted event record must therefore contain only
  stable event-ordering state and a detached physical transition reference;
  it must not need the removed Screen, ScrnInfo, Present callbacks, or
  `modesettingRec`. Its logical callback is cancelled once during close.
- The physical transition remains owned by the entity/device tracker until a
  real completion boundary; the DRM event can still be consumed to satisfy
  the event-ordering side if the FD remains readable.

### Design consequences

- Queue initialization must be explicit and one-time; dynamic GPU Screen add
  must not reset other Screens' records.
- Event notifier callback/context must not close over a Screen whose lifetime
  can end independently of other users of the same FD.
- Event-order state needs stable ownership across Screen removal. At minimum,
  a detached record must carry CRTC identity and MSC conversion/order state;
  it must not dereference `xf86CrtcPtr` or `drmmode_crtc_private` after
  the Screen is destroyed.
- A shared/borrowed DRM FD may remain alive after one Screen is removed. Do
  not equate GPU Screen removal with DRM event-stream termination or physical
  scanout retirement.
- Add regression coverage for: hotplug-add while another Screen has pending
  queue records; remove the first notifier-owning Screen while a sibling
  shares the FD; consume the old accepted event after Screen removal; and
  remove/re-add the last Screen on a borrowed FD in the same server
  generation.

This supersedes the earlier narrower assumption that runtime Screen deletion
could be ignored. No Xserver source, Present wire ABI, driver-facing ABI or
HDR extension ABI was changed.



## 30.73 — Minimal event-queue architecture for dynamic GPU Screen removal (design proposal, 2026-12-01)

Based on §§30.70–30.72, the following is the smallest coherent ownership
split that handles ordinary regeneration and live platform GPU hot-unplug
without keeping generation-bound callbacks alive.

### Process-level event dispatch

- Initialize the process-global queue exactly once. A later ScreenInit,
  including a hotplugged GPU Screen, must never reinitialize/detach entries.
- Use one process-global immutable `drmEventContext` (version 4, same static
  handlers as current code) and register `SetNotifyFd()` with no Screen
  closure. The callback should dispatch `drmHandleEvent(fd, &context)`
  directly. This removes the first-Screen lifetime dependency for a shared
  entity FD.
- Keep the sequence allocator process-global and monotonic across Screen
  add/remove and server generations. Do not reset it with the list.

### Stable CRTC event-order state

Replace event-handler dependence on `xf86CrtcPtr` /
`drmmode_crtc_private_rec` with a stable event-order record owned by the
modesetting entity/device lifetime. Key it by device-instance identity plus
DRM CRTC ID (not CRTC ID alone). It holds at least:
- 32-bit MSC wrap state (`msc_prev`, `msc_high`);
- `next_msc` and pending queue-order state;
- whether a live Screen/CRTC is currently attached for scheduling new waits;
- an explicit device-instance generation so unplug/reprobe cannot accidentally
  reuse stale MSC state when the kernel recycles object IDs.

Each queue entry points to this stable state. While a Screen is live, a
separate non-owning pointer may identify its current `xf86CrtcPtr` for
submitting/rearming new vblank requests. During Screen close, cancel all
unsubmitted logical waits and clear that live pointer. A late accepted event
then updates/consumes the stable ordering state only; it must not dereference
the removed Screen, ScrnInfo, modesettingRec or Present callback.

If a new Screen attaches to the same still-live device instance and CRTC,
reattach the live CRTC pointer to the existing state. Existing accepted
events and new waits then share one MSC/order domain. If the device instance
has ended, create a new state generation; do not merge recycled CRTC IDs.

### Queue record split

A queue entry should carry independent references to:
- stable event-order state;
- optional generation-bound logical callback payload, cancelled exactly once
  at Screen close;
- optional entity/device-owned physical transition record.

Logical abort must not destroy the physical transition record. When the DRM
event arrives, the handler consumes the event-order entry and updates the
physical transition if still present; it invokes logical completion only if
that callback is still live. The physical record may outlive the queue entry
when its physical completion evidence is still missing.

### No-screen / lost-event cases

- If a Screen is removed while the shared FD remains active, keep the notifier
  and process old accepted events using the stable state. No new waits are
  submitted for a detached CRTC.
- If the last Screen goes away and the notifier is removed, retain event and
  physical records in the process-level owner. If a valid Screen/FD later
  reattaches to the same device instance, re-register and resume dispatch.
- If the originating event stream is actually lost or the device instance
  ends before the event is observed, retire event-order placeholders only
  when that stream's termination is known. Keep physical records quarantined
  unless a fence or separately documented physical boundary resolves them.
- No timeout, RMFB return, or Screen removal synthesizes completion.

### Implementation sequence and focused regression tests

1. Fix passed-FD descriptor accounting separately (see §30.71); do not mix
   ownership of a passed duplicate with entity-owned shared descriptors.
2. Make notifier callback/context process-stable and remove the Screen closure.
3. Make global queue initialization one-time; preserve sequence allocation.
4. Introduce stable per-device/per-CRTC event-order state and detach it from
   Screen-owned objects.
5. Split physical transition references from logical callback payloads.

Tests:
- Add a second GPU Screen while the first has queued kernel events; all old
  queue entries remain reachable.
- Remove the Screen that originally registered the shared-FD notifier while
  another Screen remains; subsequent FD readiness is handled without touching
  the removed Screen.
- Deliver an accepted pageflip/vblank event after its Screen was removed;
  MSC/order state updates, logical callback is not invoked, and physical
  ownership is retained/released only according to its independent evidence.
- Remove the last Screen, then reattach to the same still-live device instance;
  old event records remain coherent and notifier is registered again.
- Remove/reprobe a device with recycled CRTC IDs; the new device generation
  does not consume old queue state.
- Exercise ordinary server regeneration with pending events and multiple
  Screens; no queue reset or callback UAF occurs.

Proposal only. No Xserver source, Present wire ABI, driver-facing ABI or HDR
extension ABI was changed.



## 30.74 — Xorg entity-private storage is a viable device-lifetime owner (source audit, 2026-12-01)

A follow-up inspection of `xf86AllocateEntity()`,
`xf86ClaimPlatformSlot()`, `xf86UnclaimPlatformSlot()`, and
`xf86_remove_platform_device()` refines the stable-state proposal in §30.73.

- `xf86AllocateEntity()` monotonically increments `xf86NumEntities`,
  allocates a new `EntityRec`, and allocates its `entityPrivates` array.
  The inspected code has no entity-free/reuse path.
- `xf86UnclaimPlatformSlot()` clears the entity bus type to `BUS_NONE`;
  it does not free the `EntityRec` or its entity-private storage.
- `xf86_remove_platform_device()` frees the platform-device object and
  removes it from the platform-device array, but does not free the entity.
- A later platform reprobe calls `xf86AllocateEntity()` for a new entity
  index. The old entity-private storage remains distinct and process-lived.
- Modesetting `ms_setup_entity()` allocates `modesettingEntRec` only when
  that entity-private slot is empty. This is therefore a natural process-
  lifetime owner for per-device/per-entity event-order state and quarantine
  records that must survive GPU Screen removal.

### Refined ownership proposal

Use `modesettingEntRec` as the stable owner for:
- one shared descriptor/FD ownership record per entity;
- a per-CRTC state list keyed by DRM CRTC ID (entity index itself provides
  the device-instance identity; a new hotplug reprobe gets a new entity);
- stable MSC conversion/order state;
- accepted physical transition/quarantine records;
- event-stream state and lifecycle flags.

All Screens sharing the entity reference this owner. Queue entries refer to
stable per-CRTC state, not Screen-owned `xf86CrtcPtr` or
`drmmode_crtc_private_rec`. The current `ms_drm_queue` can remain a
process-global dispatch list, with each record linked to its entity-owned
state.

### Passed-FD accounting consequence

The global `xf86DRMMasterFd` path should acquire one duplicate per entity,
store it in `modesettingEntRec.fd`, record its ownership kind, and increment
the normal entity refcount. Further Screens reuse the same descriptor and
must inherit `fd_passed` semantics. The final entity reference closes only
the DDX-owned duplicate (plain `close()`, not the external original and not
a seatd close operation). The external owner's original remains untouched.
This fixes the §30.71 underflow/leak and ensures the notifier's FD does not
belong to a Screen that can be removed while a sibling still uses the entity.

A borrowed `XF86_PDEV_SERVER_FD` remains distinct: the entity record marks
it borrowed and does not close it. Its event/physical state remains in the
process-lifetime entity owner even after its last Screen detaches.

This makes a per-entity owner more direct than a separate global device map.
It does not prove final DRM `struct file` release for a duplicated passed FD
or borrowed server FD, and does not make FD close a scanout-retirement token.

No Xserver source, Present wire ABI, driver-facing ABI or HDR extension ABI
was changed.



## 30.75 — Event-stream lifetime must follow FD ownership kind (design correction, 2026-12-01)

The entity-private stable CRTC owner in §30.74 is appropriate, but the
proposed "last Screen closes the FD, therefore the event epoch ends" rule is
not valid for all modesetting acquisition paths. The queue/epoch model must
distinguish descriptor ownership from underlying DRM open-file lifetime.

### Four FD ownership kinds

Track the acquisition kind in `modesettingEntRec`, not only in the
Screen-private `modesettingRec`:

1. **DDX-opened descriptor** (`open()`, seatd graphics-open):
   modesetting owns the DRM file and its descriptor. The last Screen
   reference closes it using the matching close operation. Unless another
   reference was explicitly exported, this ends that DRM file's event stream.
2. **PCI/libdrm descriptor** (`drmOpen()`):
   modesetting owns it and closes it with `drmClose()` at final Screen
   reference. Apply the same no-exported-reference check.
3. **Passed global descriptor** (`dup(xf86DRMMasterFd)`):
   the duplicate and original share one underlying DRM `struct file`.
   Closing the DDX duplicate does not end the event stream while the original
   is open. Prefer keeping one duplicate in entity-private storage for the
   entity/process lifetime, even when its Screen refcount reaches zero. This
   both preserves the event reader for already accepted events and avoids
   treating descriptor close as stream termination. Do not close the
   external original.
4. **Borrowed `XF86_PDEV_SERVER_FD`**:
   the platform owner controls the descriptor. Store it in the entity record
   with borrowed ownership, never close it, and do not infer its final
   underlying-file release from Screen count or notifier removal. A platform
   device removal/reprobe creates a new entity identity in the inspected
   Xorg lifecycle, but an independent owner close without that lifecycle
   notification remains unobservable.

The current implementation does not register either passed or borrowed
descriptors in `modesettingEntRec.fd/fd_ref`: the passed path returns before
the registration at the end of `ms_get_drm_master_fd()`; the borrowed
platform path also falls through to that registration only for owned opens
and currently skips it only accidentally because no explicit ownership
branch exists. This causes incorrect refcounts and, for passed descriptors,
a duplicate leak. A single explicit entity-owned descriptor record is
required.

### Event-stream epochs

- A CRTC event-order state is stable for the entity/device instance, but
  pending DRM event matching belongs to an event stream (underlying DRM
  `struct file`), not merely to a Screen or integer FD.
- Passed and borrowed streams can outlive all Screens. Keep the stream owner
  and event queue state in the entity record; remove/re-add of a Screen on
  that entity must re-register the notifier and continue consuming old events.
- For DDX-opened/libdrm-owned streams, final descriptor close ends the stream
  only when no other references exist. The old stream epoch must be marked
  ended; its logical event placeholders cannot be allowed to block a new
  stream's MSC queue. Physical transition ownership must first be detached
  into the entity/device quarantine model. Do not simply free a queue entry
  that is still the only owner of an accepted transition.
- A new open after a closed owned stream is a new event epoch even if it is
  the same DRM device and reuses the same CRTC IDs. Keep its event matching
  and per-epoch pending-MSC ordering separate from the old epoch. Stable
  device-level CRTC identity/scanout ownership can remain entity-owned.
- For passed-FD duplicates retained in the entity, descriptor lifetime is
  intentionally longer than Screen references. Its event epoch remains live
  unless the external underlying file actually ends; the DDX cannot observe
  that while its own duplicate keeps the file alive.
- Borrowed-FD final release remains externally controlled. If there is no
  owner notification, keep event and physical records in process-lifetime
  quarantine rather than synthesizing stream end.

### Required data model refinement

Separate these objects:

- `modesettingEntRec`: process-lifetime device-instance owner; owns FD
  kind/descriptor, Screen refcount, notifier registration, per-CRTC stable
  MSC/scanout state, and the set of event-stream epochs.
- `ms_drm_event_epoch`: underlying DRM file/event-reader lifetime; contains
  epoch identity, active/dead status and per-CRTC pending-MSC bookkeeping.
  Passed/borrowed epochs can remain active at zero Screen refs.
- `ms_drm_crtc_state`: stable per-entity CRTC ID state (MSC wrap baseline,
  attached live CRTC pointer, scanout tracking).
- `ms_drm_queue` entry: sequence, epoch pointer, CRTC-state pointer, and
  optional logical callback plus independent physical-transition reference.
  Never retain a Screen/ScrnInfo/xf86Crtc pointer as the owner of accepted
  event matching.
- Logical Screen close cancels the logical callback once and detaches the
  live CRTC scheduling pointer. The accepted event record and physical
  transition remain independently owned.

The notifier callback remains FD-only and uses a static event context. Its
registration refcount is Screen-scoped; when the final Screen unregisters,
set `fd_wakeup_registered` back to zero so a later same-generation hotplug
reattach actually calls `SetNotifyFd()` again. This is independent of whether
the underlying event stream/FD is retained.

### Correct implementation order

1. Introduce explicit entity FD ownership kind and correct refcounting for
   DDX-opened, PCI/libdrm, passed-duplicate and borrowed server descriptors.
   Retain passed duplicates in the entity owner; never close borrowed FDs.
2. Add entity-owned per-CRTC state and per-event-stream epoch state.
3. Move event sequence matching and pending-MSC ordering to the epoch/CRTC
   records; separate logical callback and physical-transition references.
4. Make global dispatch queue initialization one-time, notifier callback
   Screen-independent, and reset notifier registration state when refcount
   reaches zero.
5. Add tests for each FD kind at zero/one/multiple Screen refs, same-generation
   remove/re-add, event arrival after Screen close, and owned-FD close/reopen
   with unresolved physical transitions.

This correction supersedes the simpler "one entity, one queue epoch" reading
of §30.73–30.74. It does not change the per-entity stable-owner conclusion.
No Xserver source, Present wire ABI, driver-facing ABI or HDR extension ABI
was changed.



## 30.76 — Correction: borrowed server FD is already entity-refcounted (2026-12-01)

Correction to one statement in §30.75: the `XF86_PDEV_SERVER_FD` path does
**not** return early from `ms_get_drm_master_fd()`. It assigns the borrowed
descriptor, falls through the common success path, and stores it in
`ms_ent->fd` with `fd_ref = 1`. Additional Screens reuse it and increment
the entity reference count. On the final `FreeScreen()`, the current code
intentionally skips closing this borrowed descriptor, then clears
`ms_ent->fd`. A later Screen attachment can acquire it again from the
platform device attributes.

The early-return/refcount-underflow defect applies specifically to the
`xf86DRMMasterFd` duplicate path: it sets `ms->fd_passed` and returns before
the common `ms_ent->fd/fd_ref` registration.

The borrowed path still needs an explicit ownership kind in the entity
descriptor record so close policy does not depend on re-reading a platform
device object during `FreeScreen()`, and so the queue can distinguish
externally controlled stream lifetime. But its current Screen refcount
accounting is not the same bug as the passed-FD path.

This section supersedes only the borrowed-FD registration claim in §30.75;
the event-stream lifetime conclusions remain unchanged.



## 30.77 — Passed master FD is process-owned; duplicate can be per-entity-refcounted (2026-12-01)

A source search of all `xf86DRMMasterFd` references refines §30.75:
the descriptor is initialized to `-1` in `xf86Globals.c`, populated by
the Linux `-masterfd` command-line option in `lnx_init.c`, and otherwise
not modified in the inspected Xserver source. It is an inherited
server-process descriptor, not a transient Screen descriptor.

Consequences:

- `dup(xf86DRMMasterFd)` shares the same underlying DRM `struct file` and
  event queue as the inherited original.
- Closing the modesetting duplicate at final entity Screen ref does **not**
  end the event stream while the inherited `xf86DRMMasterFd` remains open.
- A later Screen attachment can duplicate the same process-owned original
  again and continue reading events queued on that same DRM file, provided
  the inherited descriptor remains valid.
- Therefore retaining the modesetting duplicate for process lifetime is not
  required to preserve the stream and may unnecessarily extend the duplicate
  descriptor lifetime. The better model is to register one duplicate in
  `modesettingEntRec`, share it among Screens, and close that duplicate at
  final Screen ref using plain `close()`; never close the inherited original.
- The event epoch must nevertheless remain associated with the same
  underlying stream across this close/re-dup cycle. Screen refcount reaching
  zero and notifier removal are not epoch termination for `-masterfd`.

The `-masterfd` original's owner is the X server process itself; no external
in-process owner-close callback was found. If a future code path can replace
or close `xf86DRMMasterFd`, it must explicitly invalidate/rebind the
modesetting event-stream state.

This supersedes only the suggestion in §30.75 to retain the duplicate for
process lifetime. The explicit passed-FD ownership kind and entity refcount
fix remain required.



## 30.78 — Entity-scoped DRM FD ownership fix implemented (2026-12-01)

A narrow first implementation commit was added to
`X11Libre/xserver:feature/hdr-color-management`:

- `34a3d5ffa149e4be7ddecb0b2c5fa8ca2a1c1a56`
  `modesetting: account for passed DRM master fd`
- `4505b0020b0dae4f2debd63ed2305fdf252cdae8`
  `modesetting: keep fd ownership checks explicit`

Files changed: `hw/xfree86/drivers/video/modesetting/driver.h` and
`driver.c`.

Implementation:
- Added entity-private `ms_drm_fd_owner` to distinguish ordinary
  `ms_close_hw()`, PCI `drmClose()`, passed-FD `close()`, and borrowed
  `XF86_PDEV_SERVER_FD` close policies.
- The `xf86DRMMasterFd` duplicate is now registered in
  `modesettingEntRec.fd/fd_ref` instead of returning before registration.
  Multiple Screens on one entity reuse the same duplicate and refcount.
- `SetMaster()` and `LeaveVT()` now consult entity-level ownership, not
  the old Screen-local `fd_passed` bit. This also fixes the second-Screen
  case where the reused descriptor previously lost the passed-FD semantics.
- Final release closes only the DDX-owned passed duplicate with `close()`;
  it never closes the inherited `xf86DRMMasterFd`. Borrowed server FDs are
  never closed by modesetting. PCI and ordinary open paths retain their
  matching close functions.
- Removed the now-redundant Screen-local `fd_passed` member.

Verification at time of recording:
- Branch compare: `feature/hdr-color-management` is 3 commits ahead,
  0 behind `master` (`ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`).
- GitHub Actions `Build X servers` run for final code head
  `4505b0020b0dae4f2debd63ed2305fdf252cdae8` was queued/pending; no passing
  result is claimed yet.
- No local build or test run is claimed.
- PR #4240 remains a separate open branch/PR and was not modified.

This is only the FD-ownership correction. The stable per-CRTC state,
per-underlying-file event epoch, Screen-independent notifier, queue init-once
and logical/physical transition split remain unimplemented.



## 30.79 — Concrete vblank queue dependencies and multi-GPU drain audit (2026-12-01)

A focused call-site audit of `feature/hdr-color-management` confirms the
following dependencies that an implementation of §§30.73–30.78 must remove
together. No Xserver source was changed in this audit.

### Screen-local state currently reached by queue entries

In `hw/xfree86/drivers/video/modesetting/driver.h`, each
`ms_drm_queue` currently stores both `ScrnInfoPtr scrn` and
`xf86CrtcPtr crtc`. The latter is not merely an identity token:

- `ms_drm_set_seq_queued()` dereferences `q->crtc->driver_private` to
  update `next_msc`.
- `ms_drm_sequence_handler()` passes `q->crtc` to MSC conversion, compares
  CRTC pointers to collect ordered completions, dereferences
  `crtc->driver_private`, and uses the CRTC to re-arm pending vblank waits.
- `ms_drm_queue_alloc()` derives the Screen and ScrnInfo from
  `crtc->randr_crtc->pScreen`.
- `q->scrn` is currently used by `ms_drm_abort_scrn()` to cancel
  generation-bound callbacks during Screen close.

The MSC wrap fields `msc_prev` and `msc_high`, and the scheduling field
`next_msc`, are declared in `drmmode_crtc_private_rec`. A repository-wide
code search found their operational use only in `vblank.c`, plus
initialization of `next_msc` in `drmmode_display.c`. This makes their
migration to stable entity-owned CRTC state localized, but the queue
completion/re-arm path must be converted at the same time.

### Queue drain is incorrectly process-global for multiple DRM FDs

`ms_drm_queue_is_empty()` currently tests the entire process-global queue.
Its only caller is `ms_drain_drm_events(screen)` in `pageflip.c`, which
polls and dispatches only the selected Screen's DRM FD.

If another GPU/entity has pending entries, draining one Screen can wait
indefinitely for events that can only arrive through a different FD. The
drain predicate must be scoped to the relevant event epoch/stream, and the
dispatch path must process only events from the FD whose notifier fired.

### Event sequence identity and queue API

- `ms_drm_seq` is process-global and monotonically allocated, skipping zero.
  Keep it process-global; do not reset it on ScreenInit or server generation.
- The event callback receives only the kernel user-data sequence. The queue
  lookup must additionally validate the event-stream epoch associated with
  the FD being dispatched, so a late event from a closed/replaced stream
  cannot match a new record after sequence wrap/reuse.
- `ms_drm_abort_seq(ScrnInfoPtr scrn, uint32_t seq)` currently ignores its
  `scrn` argument and matches only the sequence. The revised API should
  either remove the unused argument or validate the owning epoch/Screen
  token; do not preserve a misleading parameter.
- `ms_drm_queue_is_empty()` should become an epoch/stream-scoped predicate
  (or be replaced with a corresponding drain helper); it must not imply that
  unrelated GPUs share one pollable queue.

### Required cohesive conversion

The implementation must therefore change these together:

1. Queue entries reference stable entity-owned CRTC state and an event epoch,
   not `xf86CrtcPtr`/`drmmode_crtc_private_rec` as long-lived identity.
2. MSC conversion and per-CRTC ordering operate on that stable state.
3. Re-arming is conditional on a currently attached live CRTC; late events
   after Screen close only update/consume stable event state and never touch
   the detached Screen.
4. Logical callback ownership remains separately cancellable at Screen close;
   physical transition ownership remains independent and quarantined until
   valid retirement evidence.
5. Poll/drain and event dispatch are scoped to the matching FD/event epoch.
6. Screen notifier registration uses stable callback data, and the entity
   records whether registration must be recreated after the last Screen
   detaches in the same server generation.

Regression coverage must include two independent DRM FDs with pending events
while draining one, a late event after Screen removal, event sequence wrap
across event epochs, and same-generation Screen remove/re-add. Existing
hotplug, multi-Screen and regeneration cases from §30.73 remain required.

This is source evidence and an implementation constraint, not a claim that
the queue or physical-retirement redesign has been implemented.



## 30.80 — Entity-scoped DRM event queue and notifier lifetime (2026-12-01)

Implementation commit on `X11Libre/xserver:feature/hdr-color-management`:
`8150c9f8c85cd89aef0d492e7143cc56ca52cdef`.

The following bounded part of the queue redesign is now implemented:

- The global queue is initialized once per X server generation rather than
  once per ScreenInit. Multiple screens in one generation no longer reset
  each other's outstanding queue entries.
- Queue entries retain their owning `modesettingEntPtr`.
- `ms_drm_queue_is_empty()` is now entity-scoped, and
  `ms_drain_drm_events()` no longer waits for unrelated DRM entities/GPUs.
- The DRM event context is stored in the entity record and shared by its
  screens.
- The notifier callback receives the entity record, not the Screen that
  happened to register it first. It therefore does not dereference a Screen
  that may have closed while another screen keeps the notifier registered.
- When the last screen removes the notifier, the registration-generation
  marker is cleared so a screen re-added during the same server generation
  registers it again.

The global sequence allocator remains process-global and is not reset.
Queue entries still retain `xf86CrtcPtr` and the MSC wrap/scheduling state
still lives in `drmmode_crtc_private_rec`. Late events can therefore still
reach detached CRTC state; this commit does not claim to solve stable CRTC
identity, physical scanout retirement, or full event-epoch ownership.

Verification:
- Source diff reviewed after commit.
- GitHub combined status returned no status records; no passing CI is claimed.
- No local build or runtime test was performed.
- Branch is 4 commits ahead / 0 behind master at
  `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`.
- PR #4240 remains separate and untouched.

Required follow-up tests: two entities with independent pending events while
draining one; two screens sharing one entity; first screen closes while
another remains; final screen closes and a screen is re-added in the same
generation; server-generation reset with aborted kernel-queued records.



## 30.81 — Late event after RandR Screen close (2026-12-01)

A direct inspection of `hw/xfree86/modes/xf86Crtc.c` establishes a
specific late-event hazard: `xf86CrtcCloseScreen()` clears every
`xf86CrtcPtr->randr_crtc` before the remainder of Screen close completes.
The modesetting close path has already called `ms_vblank_close_screen()`,
which marks kernel-queued records aborted but deliberately leaves those
records until their kernel event arrives.

The late event path still uses the CRTC object and its driver-private MSC
state to retire those records. That state is not freed by
`xf86CrtcDestroy()` in the current modesetting driver destroy callback;
however, re-arming through `ms_queue_vblank_internal()` dereferences
`crtc->randr_crtc->pScreen`. That pointer is null after
`xf86CrtcCloseScreen()`.

A guard was added after queue retirement and MSC scheduling-state update:
if `crtc->randr_crtc` is null, the handler returns without re-arming. This
preserves late-event consumption while preventing a new wait from being
queued against a detached RandR CRTC.

Implementation commit:
`39decf0285312c262fd23e7ab3dbd4042033fe03`.

This is a targeted safety guard, not a complete stable-CRTC-state
implementation. Queue records still retain `xf86CrtcPtr`; a future change
that frees driver-private state or destroys a CRTC with pending events must
use an independently reference-counted entity-owned CRTC record.

Verification: commit diff reviewed; GitHub returned no CI status records or
PR-triggered workflow runs. No local build/runtime test is claimed.
Branch is 5 commits ahead / 0 behind master; PR #4240 remains untouched.



## 30.82 — Entity event epochs and stale sequence retirement (2026-12-01)

Implementation commits on `X11Libre/xserver:feature/hdr-color-management`:

- `81e2d6f648485842ae445767e808367343e0ce41`
  `modesetting: track DRM queue event epochs`
- `0c5e6b7b1411cff7707d47864c3aa20f6cfc5dc4`
  `modesetting: reset MSC scheduling for new event epochs`

The entity now owns a nonzero 64-bit `event_epoch`; each queue record captures
the epoch at submission. The epoch advances only when the last Screen using
the entity detaches, after that Screen's logical queue callbacks have been
aborted. This is intentionally a Screen/event-generation boundary, not a
descriptor-number generation: passed and borrowed DRM streams may remain
alive and deliver old events after a Screen is re-added.

Queue behavior is now:

- Abort, MSC update, queue completion and drain predicates match entity and
  current epoch, not just the process-global 32-bit sequence.
- Event dispatch matches the queue record's entity FD. If the matching record
  belongs to an older epoch, it is removed/freed without dereferencing its
  old CRTC pointer or invoking callbacks.
- Sequence allocation remains process-global, skips zero, and now avoids
  reusing any sequence still present in the queue, including stale records
  from older epochs.
- A new Screen event epoch resets each CRTC's `next_msc` scheduling marker
  so a new wait cannot be coalesced into a stale kernel-queued event from a
  detached Screen.
- Queue records from old epochs do not keep the current entity drain blocked.

This closes the stale-event/sequence-wrap gap for a final Screen detach and
same-generation re-add. When one of several Screens sharing an entity closes,
the epoch is not advanced; that Screen's queue entries are logically aborted,
and the existing `randr_crtc` guard prevents re-arming against its detached
RandR object.

Limitations remain explicit:
- Queue records still carry `xf86CrtcPtr` for events in the current epoch.
  The implementation relies on the current Xorg CRTC object/driver-private
  lifetime through Screen close; it is not yet a reference-counted stable
  CRTC owner.
- Physical scanout/FB/BO retirement remains separate and unimplemented.
- A borrowed FD owner that replaces/closes its underlying stream without a
  normal final Screen detach needs an explicit epoch invalidation hook.
- Old-epoch records whose events will never arrive remain allocated until
  the next server-generation queue reset; they no longer block drain or
  match new sequences.

Verification: source diff reviewed. GitHub returned no CI status records or
PR-triggered workflow runs; no local build/runtime test is claimed.
Branch is 7 commits ahead / 0 behind master. PR #4240 remains untouched.
Required tests: final Screen close/re-add on passed FD with a late event;
normal DDX-owned FD close/reopen with old queue entries; sequence wrap while
an old-epoch record remains; shared entity with one Screen closing while
another continues; new-epoch MSC wait not coalesced into an old pending event.



## 30.83 — Pageflip/TearFree physical retirement audit (2026-12-01)

A source-level audit of `pageflip.c` and `drmmode_display.c` identifies
three additional constraints for the physical-retirement owner.

### Normal pageflip and abort path

`ms_do_pageflip()` stores the previous `drmmode.fb_id` in
`ms_flipdata.old_fb_id`. On normal completion, `ms_pageflip_handler()`
calls `drmModeRmFB()` only when `flip_count == 1`. On logical abort,
`ms_pageflip_abort()` calls the extension abort handler and frees the
flipdata, but does not retire `old_fb_id`.

For a KMS-accepted flip aborted during Screen close, the DRM queue entry is
marked aborted and its later event deliberately skips the logical handler.
The old FB ID is then no longer reachable from the queue callback and is not
removed by this path. This is an untracked FB lifetime, especially relevant
when the entity's passed DRM stream survives the Screen generation.

### Multi-CRTC partial submission

`ms_do_pageflip()` submits the same new FB to each enabled CRTC. A queue
failure on one CRTC can coexist with accepted submissions on others.
`flip_count` currently serves both as the lifetime reference count and as
the test for whether the whole submission is complete. During queue retry,
an earlier CRTC event can be dispatched before the local submission
reference is dropped. Therefore `flip_count == 1` is not a reliable
statement that no CRTC has successfully submitted or that all active CRTCs
have stopped using the old FB.

Even after accepted flips complete, a CRTC whose submission failed may still
be scanning out the old FB. The current unconditional `drmModeRmFB()` call
does not verify that no plane still references that FB and does not retain a
retry record if removal fails.

### TearFree and Screen teardown

`drmmode_destroy_tearfree_shadow()` aborts the logical flip sequence and
then destroys both TearFree pixmaps, FB IDs and GBM BO references. A normal
mode change calls `drmmmode_prepare_modeset()` first, which checks Present
flips and drains the entity queue; however `drmmode_free_bos()` also invokes
the TearFree destroy path during `CloseScreen`, after vblank callbacks have
been aborted and without an equivalent confirmed CRTC disable.

`drmmode_shadow_fb_destroy()` destroys the pixmap, removes the FB ID and
destroys the BO immediately. The retirement owner must take over the FB/BO
ownership before this function drops it.

### Required retirement model

The next implementation should add an entity-owned pending-FB registry,
independent of Screen and logical callback objects:

- A retirement record owns an FB ID and, when applicable, the GBM BO
  reference. It contains no `ScreenPtr`, `ScrnInfoPtr`, or
  `xf86CrtcPtr`.
- Logical pageflip completion/abort registers the old FB for retirement;
  it does not itself destroy the physical resource.
- TearFree/rotation/front-buffer destruction transfers FB/BO ownership to
  the registry instead of immediately releasing it.
- A sweep queries all DRM planes on that entity. An FB is removed and its BO
  released only after no plane references it. Query errors are conservative:
  retain/quarantine the record.
- Sweep after every pageflip event (including an aborted late event), every
  successful modeset/disable, and when an entity is reattached to a DRM FD.
  This handles partial multi-CRTC success without assuming all CRTCs flipped.
- Keep unconfirmed records across Screen generations. If the event stream is
  lost and no safe query can establish retirement, quarantine rather than
  freeing resources prematurely.
- Split `flipdata` lifetime references from submission/pending-completion
  accounting. The local submission reference must not make
  `flip_count == 1` mean that no KMS flip was accepted or remains pending.

This is the verified ownership boundary for the next code change. No physical
retirement registry has been implemented yet.


## 30.84 — Accepted KMS submission ledger is required for safe retirement (2026-12-01)

A follow-up review of the proposed plane-query retirement registry found an
important missing condition: **current plane occupancy alone is not sufficient
to prove that an FB is safe to remove.**

A successful nonblocking pageflip can be accepted by KMS before its target FB
appears in the current plane state. If TearFree/rotation teardown transfers
that target FB into a retirement list and immediately sweeps planes, the FB
will appear unused even though an accepted commit still intends to scan it
out. The FB must remain pinned until the matching KMS event is consumed or an
equivalent completion is positively established.

### Required three-way state

The entity-lifetime design must track independently:

1. **Accepted submission:** stable event identity plus target CRTC ID and
   target FB ID, retained until the matching physical event is consumed.
2. **Current scanout:** per-CRTC state updated by physical completion, not by
   logical Present callbacks or by the userspace submission loop.
3. **Retired FB:** an FB ID whose userspace owner has relinquished it, but
   which cannot be removed while it is current on any DRM plane or referenced
   by any accepted, not-yet-completed submission.

A retirement sweep may remove an FB only when both conditions hold:
- no DRM plane on the entity currently references the FB; and
- no accepted pending submission on the entity targets the FB.

If plane enumeration or any plane query fails, retain the FB. If the event
stream is lost, the pending submission remains quarantined: a plane query
showing that the target is not currently active does **not** prove that the
accepted commit can no longer latch.

### Event identity and generation independence

The pending-submission ledger must be owned by modesettingEntRec, not by
ms_drm_queue or ms_flipdata. Queue entries and their logical payloads can
be aborted, discarded at server-generation reset, or become stale across an
event epoch. The physical ledger must survive those transitions.

The physical event dispatcher must be able to match (entity DRM stream,
sequence) against this ledger and consume the physical event even when:
- the corresponding logical queue entry is marked aborted;
- its logical ms_crtc_pageflip payload has already been freed;
- the event belongs to an older Screen event epoch; or
- the Screen-generation queue list has been reset.

The physical completion path must use stable IDs and entity-owned state only;
it must not dereference ScreenPtr, ScrnInfoPtr, or xf86CrtcPtr. Logical
Present completion/abort remains a separate optional notification.

The new ms_drm_queue_mark_kernel_queued() helper and its pageflip call
(X11Libre/xserver commit
cf2760fc4ab69b883ef9c1855c45bc31612f362d) fix the narrower queue-retention
classification: an accepted pageflip is now retained by the existing queue
abort path. This is a prerequisite, not the entity-owned physical ledger.
The old-epoch and server-generation reset paths still need the independent
physical event identity.

### FB and GBM ownership

The retirement record should initially own the DRM FB ID. The DRM framebuffer
object holds the kernel GEM-object reference used for scanout; keeping the FB
registered is therefore the key pin while the userspace GBM BO handle is
released. Do not retain a gbm_bo pointer past its gbm_device lifetime without a
separate, explicit GBM-device ownership design. Confirm this assumption against
the exact import/add-FB paths before implementation.

Cursor buffers are a separate lifetime path because the cursor API can submit
a GEM handle without the same FB-ID ownership path; audit them separately
rather than assuming the primary-plane registry covers them.

### Implementation order

1. Keep accepted pageflip queue entries kernel-owned (implemented by
   cf2760f).
2. Add the entity-owned accepted-submission ledger, keyed by stable DRM
   sequence and CRTC/FB IDs, and route physical events through it independently
   of logical queue payloads and event epochs.
3. Add entity-owned retired-FB records and a conservative sweep that checks
   both current plane occupancy and pending submission targets.
4. Transfer front-buffer, TearFree and rotation FB-ID ownership into the
   registry before Screen teardown destroys their pixmaps/GBM handles.
5. Handle successful synchronous modeset/disable completion and entity
   reattachment; quarantine anything whose completion cannot be proven.
6. Only then split ms_flipdata reference lifetime from submission and
   logical callback accounting, with multi-CRTC partial-success tests.

Required tests include a target FB that is not yet on a plane but has an
accepted pending flip; logical abort followed by late physical completion;
server-generation reset with a pending submission; one successful and one
failed CRTC submission; plane-query failure; reattachment with unresolved
submissions; TearFree/rotation teardown while a flip is pending; and cursor
buffer teardown.

No physical submission ledger or retirement registry is implemented by this
follow-up. No build or runtime test is claimed.


## 30.85 — Preserve accepted DRM queue identities across server generations (2026-12-01)

Implementation commit on X11Libre/xserver:feature/hdr-color-management:
039981b78513e3a1e6a23160750b572f158f3baa.

The generation transition in ms_drm_queue_init() now removes only entries
that were never accepted by the kernel. Entries with kernel_queued set remain
linked so a late DRM event can still find its sequence after a new server
generation starts. During logical abort, the freed payload and callback
pointers are cleared from a retained entry. Old-epoch dispatch already
retires the queue record without dereferencing its stale CRTC pointer.

This is an important bridge for physical retirement, but it is not yet the
accepted-submission ledger described in §30.84:
- the retained queue entry still lives in the process-global logical queue;
- it still contains the legacy Screen/CRTC pointers, even though old-epoch
  dispatch must not dereference them;
- it does not yet retain stable target CRTC/FB IDs or update physical scanout;
- the old-epoch event path currently frees the record without a physical
  completion action;
- a lost event intentionally leaves the accepted record quarantined, and
  repeated lost events can accumulate retained records.

The entity private allocation is not freed by xf86DeleteScreen(): the common
entity cleanup marks the entity unused and releases the Screen's entity-list
arrays, while the entity records/private storage remain in the server's
entity table. This supports retaining the entity pointer across Screen
deletion, but does not make Screen/CRTC pointers safe to dereference.

The next change must connect retained accepted event identity to stable
entity-owned physical submission state before the old-epoch branch discards
the queue entry. The pending target FB must remain protected even when a
plane query shows it is not yet active. No physical registry, stable CRTC
record, or completion-driven retirement is implemented yet.

No local build/test was run; GitHub combined status and workflow queries
returned no records for commit 039981b. PR #4240 remains untouched.


## 30.86 — Entity-owned pending submissions and retired-FB registry implemented (2026-12-01)

Implementation is now present on X11Libre/xserver:
feature/hdr-color-management, through commit
fdc8ded74b5d5573b90c3cf84af436a0ea7af78d.

### Pending physical submission records

Each pageflip now allocates its physical record before issuing the KMS ioctl.
The entity-owned record carries the stable sequence, CRTC ID, previous FB ID,
target FB ID, event epoch and whether the previous FB is being retired.
The target FB is considered pending from preparation through event completion,
including queue-retry windows before the ioctl has succeeded.

All KMS pageflip paths found in the modesetting driver are covered:
- normal Present/DRI and TearFree pageflips through do_queue_flip_on_crtc();
- the direct PRIME shared-pixmap drmModePageFlip() path.

A submission is marked kernel-queued/accepted only after the KMS ioctl
succeeds. The DRM event path removes the physical record and runs retirement
before it checks/retire the logical queue entry's event epoch. Thus a late
event after Screen close can complete physical retirement without dereferencing
the old logical callback payload or CRTC pointer. Kernel-accepted queue
entries are retained across server-generation queue initialization so their
sequence remains discoverable.

Normal pageflips transfer the previous FB to the retired registry as soon as
KMS accepts a replacement. TearFree and shared-pixmap flips do not retire
their previous buffer on each flip because those buffers are reused; their
teardown paths transfer the FBs instead.

### Entity-owned retired-FB registry

The entity owns retired FB IDs, not GBM BO pointers. The DRM framebuffer
object holds references to its backing GEM objects; retaining the FB ID keeps
that kernel framebuffer object alive while userspace releases its GBM handle.
The sweep queries all DRM CRTCs and all enumerated planes. It removes an FB
only if:
- no CRTC reports it as the current buffer;
- no enumerated plane reports it as the current FB; and
- no prepared or accepted pageflip targets it.

Failure to enumerate resources or query any CRTC/plane retains the FB for a
later sweep. This is intentionally conservative. The registry is wired into
front-buffer teardown, TearFree/rotation shadow teardown, CPU/GPU PRIME
scanout-target replacement, resize, unsubmitted pageflip rollback, physical
pageflip completion, modeset/disable completion, and Screen reattachment.

Linux DRM source documents that framebuffer lifetime is reference-counted and
that framebuffer objects retain backing GEM object references; see
https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/drm_framebuffer.c
and https://github.com/torvalds/linux/blob/master/include/drm/drm_framebuffer.h.

### Pageflip logical accounting

ms_flipdata now separates object references from logical completion state:
reference count, pending CRTC callbacks, submission_done, any_submitted,
aborted, reference-event receipt and callback_done. Event/abort notification
is deferred until the submission loop has finished and all CRTC callbacks
have resolved. This handles events delivered during the submission loop and
partial multi-CRTC success without using a reference count as a completion
predicate. It also removes the former double-destroy path for new_front_bo.

### Remaining work and validation limits

- No local build or runtime test has been run; GitHub combined status and
  workflow queries returned no records for the latest branch commit.
- Add regression coverage for events arriving during submission, all-events-
  before-submission-return, partial multi-CRTC success, abort then late event,
  server-generation reset, pending target FB protection, plane-query failure,
  modeset/disable retirement, and TearFree/rotation teardown.
- If plane-resource enumeration is unavailable or any query fails, FBs remain
  quarantined; legacy fallback behavior should be tested on real hardware.
- Lost event streams currently leave their accepted physical records
  quarantined. Reattachment can sweep current plane state, but it does not yet
  reconcile an unresolved submission merely because its target is visible.
- Cursor GEM handles do not use this FB-ID path and remain a separate audit.
- HDR metadata property-blob lifetime is not yet integrated with the physical
  submission/retirement state.

PR #4240 remains untouched. New work continues on
feature/hdr-color-management.


## 30.87 — Cursor teardown and HDR metadata audit (2026-12-01)

### Cursor BO lifetime

The hardware cursor path is not an FB-ID scanout path. It submits a GBM BO's
GEM handle through drmModeSetCursor[2], so the retired-FB registry cannot
identify it by FB ID.

CloseScreen calls xf86_cursors_fini() before drmmode_free_bos(), which invokes
the CRTC hide hook. The old hide hook marked cursor_up false before issuing
drmModeSetCursor(handle=0) and ignored ioctl failure. Commit
371e597a5c91c9d3f4d4b4e1df6d47a1c73741d9 changes this: cursor_up is cleared
only after successful disable, failures are logged, and drmmode_free_bos()
retries before destroying the userspace GBM handle. LeaveVT also calls
xf86_hide_cursors() before dropping DRM master.

If all hide attempts fail, the kernel cursor state retains its GEM object
reference after GBM closes the userspace handle, so backing storage remains
kernel-owned; the remaining issue is a stale visible cursor until a later
successful hide or CRTC disable, not premature GEM memory release. Cursor
state remains outside the FB registry.

### HDR metadata blob lifetime

There is currently no HDR_OUTPUT_METADATA property handling or HDR metadata
blob creation in the modesetting DDX on the HDR branch. Existing blob paths
are:
- mode blobs retained in the per-CRTC mode list until drm_mode_destroy();
- CTM blobs created, assigned through drmModeObjectSetProperty(), then their
  userspace blob handles destroyed;
- gamma-LUT blobs handled similarly.

The CTM/gamma paths are not a substitute for frame-associated HDR metadata.
The approved §9.3 direction requires final-composed-frame metadata from the
negotiated compositor handoff (or from a server-owned output path only when
the server can determine the final frame semantics). The metadata must be
applied in the same atomic KMS transaction as the FB/plane state for that
presentation. Do not copy EDID sink capability metadata or arbitrary source
window metadata into HDR_OUTPUT_METADATA. Dynamic metadata is deferred from
v1; mixed SDR/HDR aggregation remains open.

The FB retirement registry does not own property blobs. When HDR metadata is
implemented, validate the static payload before arming the transaction, add
the blob to the same atomic request as the target FB, and preserve the last
valid output state on TEST_ONLY/commit failure. Verify blob references across
nonblocking commit, replacement, disable and hotplug against the exact kernel
property-state lifetime before deciding whether any userspace blob handle
must be retained past ioctl return.

### Additional retirement triggers

The registry is also swept after successful global DPMS atomic commits and
successful output-disable atomic commits. The global DPMS path now records the
atomic commit result instead of unconditionally treating the request as
successful for retirement purposes. Per-CRTC DPMS and modeset sweeps remain
in place.

No build or runtime test has been run. No CI records are available for the
current branch HEAD. Cursor teardown has diagnostic/retry handling but no
separate cursor-handle registry; HDR metadata blob handling remains
unimplemented.


## 30.88 — Final pageflip-state and physical-event guards (2026-12-01)

Further review found one partial-success edge: a later CRTC's queue-entry
allocation can fail before an abort callback exists, after an earlier CRTC
has already accepted its flip. The submission loop now marks every non-success
queue status as aborted before entering rollback/finalization. Therefore an
already-completed reference-CRTC event cannot turn that partial operation into
a successful logical Present notification.

Physical completion now verifies that the record was marked accepted and
that its sequence and event epoch match the queue entry before unlinking it.
An identity mismatch leaves the entity-owned record in place, conservatively
quarantining the target FB rather than freeing against an uncertain event.
The record's epoch is copied from the queue entry itself.

The plane-resource iteration uses the DRM plane-count type. Static diff review
against the earlier physical-retirement checkpoint found no added trailing
whitespace and no remaining flip_count references. This is not a substitute
for compilation or runtime validation.

Latest Xserver branch HEAD:
cefcfc4b7fc99e2b3d68c32d3fb3799fd2200d53 (23 ahead / 0 behind master).


## 30.89 — Pageflip state helper and unit regression coverage added (2026-12-01)

The pure completion decision has been extracted to
hw/xfree86/drivers/video/modesetting/pageflip_state.h and is used directly by
pageflip.c. The same helper is included by the Xorg unit test
test/modesetting-pageflip-state.c, registered in test/meson.build and
test/tests.c.

The regression cases cover:
- completion waits for submission_done even if all events arrive inside the
  submission loop;
- reference-CRTC event may arrive before or after secondary CRTC events;
- partial multi-CRTC success waits for remaining callbacks and aborts after a
  later queue allocation/submission failure;
- missing reference event aborts rather than leaving the logical event open;
- no accepted submission returns NO_SUBMISSION so the caller owns rollback and
  event cleanup;
- callback_done prevents duplicate completion.

This is unit coverage for logical completion accounting only. The physical
retirement registry still needs VKMS/hardware integration coverage for active
plane references, late events, generation changes, query failures and FB
release after modeset/disable. The tests have been added but not built or run.

Latest Xserver branch HEAD:
a1e86ac79146367a4f5cceea301c63e879fe4e8c (26 ahead / 0 behind master).


## 30.90 — Candidate implementation status and outstanding owner gate (2026-12-01)

**Status correction for §§30.86–30.89:** those sections describe code currently
present on X11Libre/xserver:feature/hdr-color-management; they do not mean
that the owner has approved the implementation architecture or that §30.84 is
fully satisfied. The workspace HDR tracker still records the physical
queue-retirement design as an implementation gate requiring owner approval.

Two differences from the normative §30.84 model remain:

1. The entity-owned pending record is separate from ms_flipdata and survives
   logical payload abort, but the DRM event callback still receives a sequence
   and resolves the physical record through the global ms_drm_queue entry's
   q->physical pointer. Accepted queue entries are retained across server
   generations, so the current path works with that retention rule; it is not
   yet independent of the queue list being reset or an entry being lost. The
   fully independent event-cookie/ledger lookup described by §30.84 remains
   outstanding.
2. Current scanout is checked by live drmModeGetCrtc() and
   drmModeGetPlane() queries during each sweep. No separate per-CRTC
   current-scanout table is maintained/updated by physical completion as
   described in §30.84. This may be a simpler authoritative source of truth,
   but treating it as a replacement for the specified state is an owner
   decision, not an assumed equivalence.

The FB-ID-only ownership boundary follows §30.84's explicit instruction not to
retain a gbm_bo past its gbm_device lifetime. Pageflip logical state tests
have been added but not built or run; no physical VKMS/hardware integration
test exists yet.

Keep this work as a candidate on feature/hdr-color-management. Do not merge
it to master or represent it as an approved/final implementation until the
owner confirms whether to:
- retain the live-plane-query approach or add the per-CRTC current-scanout
  state; and
- complete the physical event lookup independently of ms_drm_queue.

Current candidate branch HEAD: a1e86ac79146367a4f5cceea301c63e879fe4e8c.


## 30.91 — Owner-approved entity physical ledger and per-CRTC scanout state (2026-12-01)

### Owner decision

The owner approved implementation of both §30.84 requirements in the
HDR integration branch:
- an entity-owned accepted-submission ledger whose physical event lookup does
  not depend on ms_drm_queue or ms_flipdata; and
- an entity-owned per-CRTC current-scanout table updated by physical pageflip
  completion and synchronous modeset/disable completion.

The implementation retains live DRM CRTC/plane queries as an additional
conservative retirement check. The table is not treated as a replacement for
those kernel queries. This decision authorizes implementation on
feature/hdr-color-management; it does not authorize merge or declare the code
validated. See
decisions/2026-12-01--hdr-ddx-physical-retirement-ledger.md.

### Candidate implementation

Current Xserver branch:
X11Libre/xserver:feature/hdr-color-management
HEAD 9687a6f15373145c085a05ef36ed64b44d2ee821 (38 commits ahead / 0 behind master at this checkpoint).

- modesettingEntRec now owns a persistent entity index node, pending physical
  submissions, current-scanout records, and retired-FB ownership.
- Pending physical records contain only stable values: DRM sequence, DRM
  stream ID, CRTC ID, old/target FB IDs, accepted state and retirement intent.
  They contain no ScreenPtr, ScrnInfoPtr, xf86CrtcPtr, or logical flipdata
  pointer.
- A process-wide entity index resolves a DRM event by current FD and sequence.
  Physical completion consumes the entity ledger before looking for the
  optional logical queue record. A late event therefore completes physical
  state after the logical payload or queue entry has been discarded.
- Server-generation reset now discards the generation-scoped logical queue;
  accepted physical records remain in the entity ledger. Sequence allocation
  avoids live physical records as well as logical queue entries.
- Physical records are keyed by DRM stream ID plus sequence. Stream identity
  changes when an owned DRM FD is closed or a different FD is attached.
  Borrowed FDs preserve stream identity across Screen detach/reattach while
  the same descriptor remains in use.
- Per-CRTC scanout state is seeded/refreshed on DRM stream attach, updated from
  stable CRTC/FB IDs on physical pageflip completion, and refreshed after
  synchronous modeset, DPMS and disable paths. The snapshot is invalidated
  when the underlying DRM stream changes.
- Retired FB records are stream-scoped. A sweep releases an FB only when no
  current-scanout record, CRTC query, plane query, or pending submission
  references it. Query failures retain the record; old-stream records remain
  quarantined rather than being applied to a replacement DRM stream.
- Accepted logical queue records are detached from their Screen/CRTC pointers
  at Screen close. Logical queue records are dropped at generation reset;
  physical event handling does not depend on retaining them.

### Regression coverage and limits

The Xorg unit suite now includes pure state tests for:
- target-FB protection before the target appears in current plane state;
- physical completion after logical queue cancellation;
- DRM stream and sequence mismatch;
- rejection of completion for an unaccepted submission; and
- per-CRTC current-scanout retirement guards.

Existing pageflip logical-accounting tests continue to cover early/late
reference-CRTC events, submission-loop completion, partial multi-CRTC success,
queue failure and callback idempotence.

These tests have been added but not built or run. No local build, VKMS/hardware
integration run, or CI result is available for this checkpoint. The remaining
integration cases include plane-query failure, event loss, stream reattachment
with an unresolved accepted submission, TearFree/rotation teardown while a
flip is pending, and multi-CRTC physical completion on VKMS/hardware.

Cursor GEM-handle teardown remains a separate path; HDR_OUTPUT_METADATA blob
lifetime remains unimplemented. PR #4240 is untouched. Do not merge until the
unit suite is built/run and the physical integration cases are exercised.

This supersedes the owner-gate status in §30.90. The normative requirements
in §30.84 remain in force; this section records the current candidate
implementation and its validation limits.


## 30.92 — Physical event snapshot reconciliation and CI follow-up (2026-12-01)

A late pageflip event must not overwrite a newer synchronous modeset in the
per-CRTC scanout table. Physical completion now queries the CRTC's observed
current FB after the event and updates the table from that kernel state, not
from the historical target FB stored in the pending record. If the CRTC query
fails, the table entry is invalidated; the physical record is still consumed,
and the subsequent retirement sweep remains conservative because failed
CRTC/plane queries retain retired FBs. Unit tests cover late-event/newer-mode
state and query-failure behavior.

CI findings and fixes:
- The run on 9687a6f15373145c085a05ef36ed64b44d2ee821 found a missing
  <stddef.h> include for NULL in the new unit test. Added in
  7296c095a65fcf99298abab24a7bc590c442ce11; the Alpine build on that
  intermediate head completed successfully.
- The run on 76a16f6310c9433f555012315fcae9c6c6a89a8a found unused locals in
  drmmode_shadow_fb_destroy() under -Werror on RHEL 9/10. Removed both
  unused declarations in 4face90eada476203efefde47290a929dfe4a3ab.

Current Xserver branch HEAD:
4face90eada476203efefde47290a929dfe4a3ab (41 ahead / 0 behind master).
Push workflow run 46709726276 is pending/in progress at this checkpoint; no
conclusion is available yet. Do not treat the branch as build-green until this
exact-head run completes. PR #4240 remains untouched.


## 30.93 — Follow-up CI warning cleanup (2026-12-01)

Exact-head CI run 46709726276 on 4face90 exposed one additional -Werror:
after the previous unused-local cleanup, vblank.c still declared a
ms_drm_current_scanout pointer in ms_drm_entity_refresh_scanout() even though
invalidation had been factored into ms_drm_entity_invalidate_scanout(). The
unused declaration has been removed in 75f4fd39bc636c733c62d499cc4c6104df8078c3.

Run 46709726276 also confirms the Alpine build passed. RHEL 9 and RHEL 10
reached vblank.c and failed on the same unused-local warning; the preceding
drmmode_display.c unused-local issue was already fixed and that file compiled
in both jobs.

Current Xserver branch HEAD:
75f4fd39bc636c733c62d499cc4c6104df8078c3 (42 ahead / 0 behind master).
Exact-head push workflow run 46710267351 is pending at this checkpoint. No
green exact-head conclusion is available. PR #4240 remains untouched.

## 30.94 — Owner-approved RGB component code-range semantics (2026-12-04)

### Scope and representation

**Owner-approved v1 decision (2026-12-04):** define explicit Full Range and RGB Studio-Swing Restricted Range semantics for integer UNORM RGB source components. Component code range is part of the Image Description's source encoding. It is independent of Pixel Format, component packing, channel offsets, bit depth discovery, and alpha association. The server MUST NOT infer it from output capabilities, monitor state, or an implementation default.

The range applies only to the R, G, and B color components. Alpha is not transfer-decoded and is normalized independently using the full representable range of its own UNORM channel; RGB Restricted Range MUST NOT alter alpha.

### Full Range

For an unsigned UNORM component of width `n` bits and stored integer code `c`, Full Range maps to the transfer-function input as:

`x = c / (2^n - 1)`

Full Range is available for every otherwise-supported UNORM channel width. Each RGB component is normalized using its own channel width, so differing RGB channel widths remain valid with Full Range.

### Restricted Range (RGB Studio Swing)

The only Restricted Range encoding in v1 is the conventional RGB Studio-Swing range. It is supported only when R, G, and B have the same component width `n`, with `n >= 8`. Let `s = 2^(n - 8)`; nominal black is `16*s` and nominal white is `235*s`. The transfer-function input is:

`x = (c - 16*s) / (219*s)`

This definition covers 8-bit, 10-bit, 12-bit, 16-bit, and other equal-width integer representations of at least 8 bits without implementation-specific rounding. A Restricted Range description with unequal RGB widths or a component width below 8 bits is invalid. YCbCr ranges, chroma offsets, and other video-range variants are not part of this RGB model and are not implied by this encoding.

### Values outside the nominal range

Range normalization MUST be affine and MUST NOT clamp the stored RGB code to nominal black or white. For Restricted Range, codes below nominal black therefore produce values below 0; codes above nominal white produce values above 1. The transfer function then applies its own defined domain behavior:

- **Linear:** preserve the normalized value, including negative values and values above 1.
- **sRGB:** use the extended piecewise sRGB decoding function for all real inputs: `x <= 0.04045 ? x / 12.92 : ((x + 0.055) / 1.055)^2.4`. This preserves negative values through the linear segment and values above 1 through the nonlinear segment.
- **PQ / SMPTE ST 2084:** its EOTF input domain is [0, 1]. Clamp the normalized input to [0, 1] immediately before the EOTF; superblack maps to 0 cd/m² and superwhite maps to the 10,000 cd/m² endpoint. Do not apply the relative-light white rendering policy to PQ.

Any future transfer function must define its behavior for normalized inputs outside [0, 1] before it can be enabled with Restricted Range. Unsupported or undefined transfer/range combinations MUST be rejected rather than silently clamped or reinterpreted.

No subsequent source-to-working-space stage may clamp valid negative or above-1 linear RGB intermediates merely because of gamut conversion or the nominal working-space white. This rule does not override the explicit PQ input-domain clamp above.

### Legacy interpretation and implementation boundary

Where the server supplies the defined implicit legacy sRGB source description for integer RGB pixels, its component range is Full Range. An explicit Image Description always carries its range explicitly. The current Xserver internal model does not yet represent this field; this decision updates the normative design only and does not authorize pixel decoding, a wire ABI, or opening the IRIS Surface capability gate.

### Required validation coverage

- Full Range endpoints for each supported component width.
- Restricted Range nominal black and white, plus minimum and maximum representable codes.
- Rejection of Restricted Range with unequal RGB widths or widths below 8 bits.
- Confirmation that alpha is unaffected by RGB range selection.
- Linear and extended-sRGB preservation of superblack/superwhite values.
- PQ clamp behavior immediately before the EOTF, including exact 0 and 10,000 cd/m² endpoints.
- Rejection of transfer/range combinations whose out-of-domain behavior is not specified.
