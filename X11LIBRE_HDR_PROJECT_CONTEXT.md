# X11Libre Xserver HDR Project Context

**Purpose:** durable handoff for a dedicated ChatGPT session working only on HDR / color management in X11Libre. This file is the technical context; refresh live GitHub state before making implementation decisions. It is not an authorization to modify code or to revive historical branches.

**Last verified context refresh:** 2026-12-04 (UTC).  
**Primary implementation repository:** `X11Libre/xserver`, target branch `feature/hdr-color-management` (current HEAD recorded below).  
**Related workspace notes:** `X11Libre/mpbt-workspace:mtx/agent-config/.starfleet-ai/dashboard/topics/xlibre/hdr-display-support.md`.  
**Normative authority:** owner decisions, `X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md`, and `X11Libre/iris-proto:dev`. This handoff records verified facts and proposals separately.


## Current HDR implementation state — verified 2026-12-04

- Xserver repository: `X11Libre/xserver`, branch `feature/hdr-color-management`, HEAD `f828636a3710a041dbfab4a01b4f220572a5c9f1`.
- Exact-head GitHub Actions run `47420261058`: queued; all 20 build/unit/ABI/platform jobs remain queued. No local build/test is claimed.
- Branch comparison last verified at parent `7eab08ae054014d9e3a7d864ac11367809f43a2e`: 134 commits ahead / 10 behind current master `ac87c142b59e85ffaef5631e8728a93086b12f82`, merge base `65f586fd00ef2056f84e8747ec20bd41ba129d48`. The current branch adds one further commit. Do not rebase blindly; upstream overlaps still need deliberate reconciliation.
- No PR targets this branch; PR #4240 remains untouched.
- IRIS internal model now has typed parametric RGB/XYZ Color Descriptions, packed UNORM Pixel Formats, and separately associated alpha interpretation. Commit `c8e2498` removes `reference_white_nits` from the Image Description model and adds a distinct finite-positive `IrisRenderingPolicyRec` for relative-light white mapping.
- Owner-approved relative-light policy: session/server-wide, output-independent, default 203 cd/m²; applies equally to explicit relative-light RGB and implicit legacy sRGB. PQ and absolute XYZ/PCS bypass it. The common working space remains linear BT.2020/D65, 203 cd/m² scale, RGBA FP16, linear premultiplied alpha.
- Normative HDR design spec includes relative-white policy and RGB code-range semantics; latest code-range spec commit: `78bdc877959a71e7654d392278ba4df7f257be98`. Durable decisions: `decisions/2026-12-04--relative-light-reference-white-rendering-policy.md` and `decisions/2026-12-04--rgb-component-code-range-semantics.md` (commit `aff356972f01c58c89f8e126b062f27055761ef5`).
- IRIS protocol draft `X11Libre/iris-proto:dev` now includes both relative-white rendering-policy separation and explicit RGB component code ranges; latest HEAD: `953bc191545b5d2a31ccc65b9bd3a31652028b86`.
- The full Surface capability gate and wire ABI remain closed. The rendering-policy struct is groundwork only: no transform or session configuration is wired. Owner-approved RGB component code-range semantics are recorded in HDR spec section 30.94 and `decisions/2026-12-04--rgb-component-code-range-semantics.md`; IRIS protocol `dev` section 3.2.1 carries the same Full Range / RGB Studio-Swing rules. The Xserver internal Color Description still does not represent code range, and pixel decoding remains gated. HLG, white-point precision/tolerances, non-finite FP16 policy and mandatory v1 transfer-function scope remain gated/open.

## Session scope and boundaries

- This context is for HDR/color-management work only.
- Starfleetctl and XAverius implementation are handled in separate ChatGPT sessions. Do not silently switch into either workstream.
- The separate HDR session should begin by rereading this file, the current workspace HDR topic, Xserver `feature/hdr-color-management` and `master`, and relevant Xserver skills.
- At this 2026-11-26 checkpoint, no Xserver code changes, local builds, or tests were performed.
- Do not claim access to local worktrees or resurrect local-only branches unless their actual commits/patches are recovered.
- Apply the owner decisions recorded in the current-state summary and durable decision files. Keep unresolved design and implementation gates closed until explicitly resolved.

## Verified implementation state (2026-11-26)

- Xserver `master` HEAD observed during the review: `8f47e0e2dd7a9f2dec43acffb2cf0f80b68e5b8e`. Refresh before use.
- PR [#3216](https://github.com/X11Libre/xserver/pull/3216) merged on 2026-08-24, merge commit `2d72f9e1921a6a0f8d975845c07d7040f6fa8379`.
- The merged change adds CTA-861-G EDID parsing for Colorimetry (extended tag 5) and HDR Static Metadata (extended tag 6), stores parsed data in `xf86Monitor::hdr`, and adds tests in `test/ddc-tests.c`.
- `xf86DoInterpretHDRMetadata()` is declared and implemented. The source search at the checkpoint found only its declaration, definition, and test calls from `test/ddc-tests.c`; there was no production call in the normal DDC/modesetting EDID path. The parser is therefore merged but not integrated into normal server operation.
- No `HDR_OUTPUT_METADATA` property/API implementation was found in the current Xserver source search.
- Remote `wip/hdr-prep` was at `34ad4284c98c8eb3bf049bc762382effb194a14d`, two commits ahead and 587 behind then-current master. It is stale/diverged; do not use as a current base without reconciliation.
- Historical `wip/hdr-full` was recorded as local-only on 2026-07-02. No corresponding remote branch was found. Do not assume it can be resumed unless the actual commit/patch is recovered.
- External PoC [cepelinas9000/xserver:wip/x11hdrV2](https://github.com/cepelinas9000/xserver/tree/wip/x11hdrV2) was at `159a6f484a2a92769787995198f38d80208ec59b` (2026-03-14): one 271-file / +46.5k-line commit against an old base. Its own commit description reports incomplete glamor operation coverage, dark windows and artifacts. Treat as design/source reference only, not a merge candidate.

## Historical PoC: useful material and rejection gates

The old PoC contains relevant design/source material in `glamor/hdrext/`, shader sources, draft wire protocol, modesetting DRM property plumbing, glamor shader refactoring and EDID parsing. It also brings major unresolved issues:

1. It repurposes core protocol opcode 125 for a private visual/depth latch. **Reject this approach.** Use a versioned X extension with explicit capability discovery and request/reply semantics.
2. It increases `MAXFORMATS` from 8 to 10, explicitly noting an ABI break. Do not accept this as-is.
3. It raises the minimum OpenGL core profile to 4.6 without a verified hardware requirement. Do not impose this global compatibility regression.
4. It introduces a mandatory Vulkan-header build dependency. Vulkan must not become a mandatory server build/runtime dependency merely to enable HDR.
5. Its glamor coverage is incomplete and has reported visual artifacts/dark windows. A partial rendering path must not silently misrender SDR/HDR content.
6. RandR output switching/support was noted as missing/incomplete.
7. The historical local-only reconstruction had a missing-braces path in `drmmode_output_get_modes()` that could call `xf86DoInterpretHDRMetadata(mon)` when `mon == NULL`; parser dereferences must be guarded. Treat malformed/short EDID as a first-class negative test.
8. The PoC's EDID sink-capability data must not be copied directly to the outgoing KMS `HDR_OUTPUT_METADATA` blob; sink capability and final composed-frame metadata are different concepts.

## Design references

- [X11Libre org Discussion #251 — Color Management & HDR](https://github.com/orgs/X11Libre/discussions/251)
- [X11Libre/misc issue #250](https://github.com/X11Libre/misc/issues/250)
- [Historical X.Org DeepColor extension RFC](https://groups.google.com/g/xorg-devel/c/JmhOVTpZcs8)
- [Wayland color-management concepts](https://wayland.freedesktop.org/docs/book/Color.html) — conceptual reference only; do not copy protocol/code.
- [Linux DRM/KMS documentation](https://docs.kernel.org/gpu/drm-kms.html) — output colorspace, max_bpc and HDR metadata properties.

Keep XLibre's protocol and implementation independent. The historical DeepColor discussion is useful for drawable metadata and compositor capability discovery, but compatibility concerns around a new core visual class remain relevant.

## Historical unresolved design decisions — initial 2026-11-26 checkpoint (later owner decisions below supersede conflicting items)

Do not silently choose defaults for these:

- **Pixel representation:** first target as packed 10-bpc RGB in the existing 32-bit pixel model, or FP16 RGBA as a required first-class client format? Bit depth alone does not define HDR; colorimetry and transfer function are separate.
- **Metadata scope:** static image description on a window/drawable/pixmap versus dynamic metadata attached to a frame/presentation transaction. Define inheritance, validation, lifetime, update ordering and redraw behavior.
- **Transfer functions:** define PQ and HLG support, reference/peak luminance semantics, and SDR/scRGB conversion. Prior discussions contain competing preferences; no default is approved.
- **Mixed-client composition:** define conversion of SDR, wide-gamut SDR and HDR sources into a common blending space, tone mapping and final output metadata selection.
- **Output policy:** owner-approved direction is typed, versioned Color Management requests for color-specific per-output configuration; RandR remains responsible for output identity, geometry and mode timings and may expose read-only discovered capabilities/effective committed state. Exact fields, enums, units, versioning, errors, authorization and transaction generations remain open. Keep this persistent state separate from the per-frame KMS `HDR_OUTPUT_METADATA` blob, which describes the final composed output, not the monitor's EDID capabilities.
- **Legacy compatibility:** preserve existing 8-bit direct/low-overhead presentation when no color conversion is requested. HDR must not silently force every client through an external compositor or Vulkan layer.
- **Acceleration:** DRM color-pipeline/overlay features may be opportunistic optimizations, never a correctness prerequisite; retain a correct shader/software fallback.

## Historical proposed architecture baseline (later owner decisions and the normative specification supersede conflicting details)

Keep source-image description and output signaling separate.

### Source image description
An immutable, versioned description of source encoding: primaries, white point, transfer characteristics/output light domain, and explicit component code range. Physical luminance mapping for relative-light encodings is supplied separately by rendering policy. Associate static content semantics with a drawable/window. If dynamic metadata is needed, attach it to a frame/presentation transaction rather than racing mutable window properties.

### Output description
Per-output sink capabilities and selected output mode/colorspace/bit depth. Read capabilities from EDID; select an output encoding only when both sink and DRM driver support it.

### Composition
Convert sources into a common linear-light working space before blending. Deliberately tone-map mixed SDR/HDR or mismatched peak luminance, then encode the final composed frame for the output. Never blend PQ/HLG-encoded samples directly.

### KMS handoff
Modesetting submits metadata describing the final composed frame through the DRM connector `HDR_OUTPUT_METADATA` blob and configures supported `Colorspace`/`max_bpc` properties. Do not forward the monitor's EDID static metadata blob as outgoing frame metadata.

### Compatibility / format strategy
Preserve the existing 8-bit direct path when no transform is requested. Avoid mandatory Vulkan, forced external compositor, a new core visual class, or a global GL 4.6 minimum.

A possible first format strategy, requiring owner approval, is packed 10:10:10:2 / 30-bit TrueColor-compatible output where supported, with floating-point intermediate buffers internally when available. Client-visible FP16 RGBA can be a later capability, not a prerequisite for first HDR10 output. PQ may be the first practical transfer target because of display support, but HLG semantics must be explicitly defined rather than treated as PQ.

## Suggested staged implementation

0. **Read-only EDID capability integration:** connect the existing parser to the live output path safely and expose capabilities only. No HDR signaling or rendering behavior changes.
1. **Experimental output mode:** behind an explicit runtime option, negotiate DRM Colorspace/max_bpc and `HDR_OUTPUT_METADATA`; provide safe disable/rollback and SDR fallback.
2. **Versioned client color-description API:** define source metadata and mixed SDR/HDR conversion; do not reuse core opcodes.
3. **Complete rendering path:** cover all relevant glamor operations, dynamic metadata where required, advanced formats and optional hardware color-pipeline/plane offload.

Every milestone should test: no-HDR EDID, malformed/short EDID, unsupported KMS properties, hotplug/reconfiguration, SDR-only clients, mixed SDR/HDR, and unchanged legacy 8-bit pass-through. Build/test both with the feature disabled and enabled as applicable.

## Immediate next work for the dedicated HDR session

1. Refresh Xserver `master`, PR #3216, current EDID parsing call sites, RandR/modesetting DRM property handling, and workspace HDR note. Verify all SHAs and call-site claims against current source.
2. Write a compact normative design/RFC for owner review before implementation. It must define the source metadata object, output/RandR/KMS contract, color pipeline, pixel formats, PQ/HLG semantics, fallback/compatibility, lifetime/security, and test plan. Mark each unresolved item explicitly rather than deciding it implicitly.
3. Once the design is agreed, implement only milestone 0 as a small isolated change with malformed-EDID safety and integration tests.
4. Do not revive the stale `wip/hdr-prep` or old PoC as a bulk patch. Create a fresh branch from current master after ownership/worktree checks.
5. Keep all work within HDR/color management. Do not take over Voyager's PR #4170 or other security/backport work in this separate session.

## Relevant workspace note and skills

- HDR tracker: https://github.com/X11Libre/mpbt-workspace/blob/mtx/agent-config/.starfleet-ai/dashboard/topics/xlibre/hdr-display-support.md
- Xserver coding style: `.claude/skills/coding-style-xserver/SKILL.md`
- Xserver test procedure: `.claude/skills/xserver-testing/SKILL.md`
- Wormhole communication protocol: `.claude/skills/wormhole-communication/SKILL.md`

For cross-agent communication, acknowledgements, status updates and reports, follow the project-independent `wormhole-communication` skill and `COLLABORATION.md`.


## 2026-11-26 — server-side pre-compositor transformation design

Owner clarified the intended architecture in the dedicated HDR session:

- The X server performs the color transformation of each window's content.
- When a compositor is active, it must see only the already transformed window buffers.
- The compositor remains responsible for spatial composition (stacking, placement, clipping, alpha, effects and blending); it does not perform per-window source color conversion.
- This is not a request to move full window composition into the X server.

A detailed working draft was added at `X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md` (commit `44266969db36fe487cf8108f717101e3560cbca0`). It is explicitly a discussion draft, not normative and not implementation authorization. It records the above architecture, source/output separation, candidate working-space model, buffer lifecycle, Composite/Present/DRI3 concerns, failure/compatibility rules, tests, milestones and unresolved owner decisions.

Important source-review findings against `X11Libre/xserver:master` HEAD `8f47e0e2dd7a9f2dec43acffb2cf0f80b68e5b8e`:

- `CompositeNameWindowPixmap` currently gets the current window pixmap via `GetWindowPixmap()`, registers a resource reference and optionally calls `Screen->NameWindowPixmap()`. The existing DDX hook has not been shown to replace the pixmap resource returned to the Composite client.
- Present can change the pixmap associated with a window through `present_set_tree_pixmap()`; successful flips update window/root pixmap associations and report Damage. Therefore, a one-time transform during the first `CompositeNameWindowPixmap` request cannot keep compositor content current.
- Composite redirection itself uses offscreen window pixmaps and `SetWindowPixmap`; this internal drawing/storage path must remain distinct from the transformed compositor-facing buffer.
- The design must not globally change `GetWindowPixmap` semantics or redirect ordinary X server drawing into the transformed buffer.
- A stable transformed pixmap object with updated contents is one candidate, but its resource/refcount, resize, Present replacement, Damage ordering and compositor-held-XID semantics need further investigation before choosing it.

Next HDR design work:
1. Reconstruct the exact CompositeNameWindowPixmap resource and pixmap lifetime semantics, including what happens when the window pixmap changes after the compositor has named it.
2. Trace Composite redirection, Damage registration/callback ordering and Present copy/flip paths end-to-end.
3. Compare a stable transformed pixmap object against a new versioned Composite/color-management contract; do not assume the DDX NameWindowPixmap hook is sufficient.
4. Refine the spec with evidence and mark unresolved decisions for owner review.
5. Do not modify Xserver implementation until the design gates in the spec and owner authorization are satisfied.


Further lifecycle finding from the 2026-11-26 source review:

- `DamageRegister()` registers a window Damage object both in the Window's private Damage list and in the current backing Pixmap's list.
- The `damageSetWindowPixmap()` wrapper migrates all window-registered Damage objects off the old Pixmap list, invokes the underlying `SetWindowPixmap()`, and attaches them to the new Pixmap list. This makes a server-owned Damage object registered on the Window a viable candidate for following Present/Composite pixmap swaps.
- This does **not** retarget a compositor's existing CompositeNameWindowPixmap resource: `SingleCompositeNameWindowPixmap()` stores a reference to the exact PixmapPtr current at request time. Later window pixmap swaps do not, in that code path, update that resource.
- Therefore, the likely prototype shape is a window-attached Damage observer plus a separate stable transformed Pixmap object for the compositor, but this remains a hypothesis until Composite protocol semantics, resize handling and actual compositor re-name behavior are verified.

The detailed analysis is recorded in section 16.1 of `X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md` (latest follow-up commit `2cd6b5781e61594cea9a99750eea87341e16fc3f`). No Xserver source was changed.


Composite protocol lifetime and format implications were then added to section 16.2 of `X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md` (latest spec commit `2fb2742dada488450adf79d78a31a4f1d42a9c94`):

- CompositeNameWindowPixmap names a reference to the current off-screen storage. A new pixmap is allocated when a window is mapped or resized; the old named pixmap remains allocated until freed. Compositors must reacquire the current pixmap after those lifecycle changes.
- A transformed buffer therefore needs a generation/lifetime corresponding to redirected-window storage. Old transformed generations must remain valid while held by compositor references.
- A linear/high-precision working buffer (e.g. FP16 RGBA) may not be representable as an ordinary legacy X pixmap with the window's original depth/bpp. Returning a different PixmapPtr through the legacy request is not sufficient unless format and color-space semantics are preserved.
- The preferred investigation direction is a versioned color-managed Composite handoff that exposes the transformed buffer plus format/modifier, dimensions/planes, working-space description, synchronization and generation/lifetime semantics. Transport (X pixmap, DRI3 FD(s), or another handle) remains open.
- Legacy Composite semantics should remain unchanged unless the compositor explicitly negotiates the color-managed handoff.

The external Composite API documentation and protocol text were consulted; this is design evidence, not yet a full audit of all compositor implementations. No implementation changes were made.


## 2026-11-26 — Visual, buffer-format and Color Description model

The design draft was extended in sections 18–23 of `X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md` (commit `7157c7360b4200db468304bea0fb07853c5f7ab5`).

Current proposal, still awaiting explicit owner approval:

- Do **not** add a private seventh core Visual class for HDR. Keep standard core Visual classes (normally TrueColor) and expose versioned extended-Visual capability/profile attributes through the new color-management extension.
- A Visual selects a compatible window/drawable configuration; it does not define the buffer's storage format or its colorimetry.
- Packed 10:10:10:2 may use a conventional depth-30 / 32-bpp path where supported. Client-visible RGBA FP16 is a 64-bpp format and should initially use an extension-managed buffer/surface path, not pretend to be an ordinary core pixmap depth.
- Buffer format descriptors define channel order, component type/width, planes, strides/modifiers, alpha representation and synchronization. They do not define primaries or transfer functions.
- Colorimetry is represented by an immutable, versioned Color Description resource (primaries, white point, transfer function, reference white and luminance semantics), initially bound to a Window. Dynamic metadata belongs atomically to the corresponding buffer/Present frame.
- For a negotiated color-managed Composite path, the X server transforms every window—including legacy SDR windows under an explicitly chosen legacy profile—into one common linear-light working space before the compositor sees it. A legacy compositor keeps the old Composite behavior.
- The extension surface is conceptual only; no wire ABI, opcode, extension name, exact working space, transfer-function policy or legacy SDR profile has been approved.
- No Xserver implementation changes were made. Sections 18–23 are proposals and do not authorize implementation.

Owner decisions are enumerated in section 23 of the specification.


## 2026-11-26 — Common linear HDR working-space proposal

HDR specification section 24 was added in commit `0b5d37730544a05752e696d3616b0f7993f4b6e3`. This is a technical recommendation awaiting explicit owner approval, not a frozen normative ABI.

Recommended compositor-facing space:
- BT.2020 / Rec.2020 primaries (R .708/.292, G .170/.797, B .131/.046), D65 white (.3127/.3290).
- Linear-light RGB, absolute luminance scale with neutral RGB 1.0 = 203 cd/m².
- Output-independent; do not normalize to current monitor peak.
- RGBA IEEE-754 binary16 (FP16) transformed handoff, subject to negotiated support.
- Values above 1.0 and negative RGB intermediates are valid; no source-stage clamp to [0,1] and no gamut mapping until output conversion.
- Transformed handoff uses linear premultiplied alpha; alpha mode on source buffers is separate metadata from pixel format.
- PQ must be decoded to absolute luminance. HLG cannot be advertised as fully supported until system gamma / nominal peak assumptions are specified.
- Legacy SDR reference white is now owner-decided (203 cd/m² default, configurable); chromatic adaptation is owner-decided in section 26. Remaining open items include non-finite FP input policy and HLG luminance semantics.

Rationale: BT.2020/D65 aligns with BT.2100 HDR signaling; a fixed 203 cd/m² scale keeps per-window transforms independent of monitor/output. ITU-R BT.2408 notes reference-white practice can vary with display peak; Xlibre's proposal intentionally uses 203 as an internal canonical scale, not a universal output-white setting.

No Xserver source was changed. No implementation authorization follows from this proposal.


## 2026-11-26 — Owner decisions: working space, FP16 handoff and legacy SDR

The owner approved the following design direction in the dedicated HDR session; the detailed proposal is in sections 24–25 of `X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md`:

- Common compositor working space: linear BT.2020 / D65, output-independent, neutral RGB 1.0 = 203 cd/m².
- Negotiated compositor handoff: RGBA IEEE-754 binary16 (FP16), linear premultiplied alpha. This remains capability-negotiated; the fallback and complete wire contract must still be designed.
- Unmanaged legacy windows: implicit sRGB primaries, D65 and IEC 61966-2-1 transfer function.
- Legacy SDR reference white: session/server-wide configurable setting, default 203 cd/m² to anchor SDR graphics white to HDR reference white in the mixed HDR composition path. The setting is not per-output; explicit Color Descriptions override it.
- Lower values such as 80 cd/m² (conventional sRGB reference viewing) or 100 cd/m² remain user/session-configurable alternatives. At the 203 cd/m² default, legacy sRGB white maps to working RGB 1.0; at 80 cd/m² it maps to approximately 0.3941.

Configuration interface and allowed range remain open. If runtime changes are supported, every affected legacy window must be fully retransformed into a new synchronized buffer generation before publication. No Xserver implementation was authorized or changed.


### 2026-11-26 correction — legacy SDR default in HDR composition

A standards cross-check refined the default recorded above: the HDR color-managed compositor path should default legacy SDR white to **203 cd/m²**, not 80 cd/m². The W3C CSS Color HDR draft states that SDR content should be anchored to 203 cd/m² HDR reference white when composited with HDR. The conventional 80 cd/m² sRGB reference-viewing value remains a valid configurable lower setting, as does 100 cd/m².

Thus the session-wide `LegacySDRReferenceWhite` default is 203 cd/m²; it is configurable (e.g. 80 or 100 cd/m²), never per-output. The implicit profile remains sRGB/D65. Explicit Color Descriptions override the legacy default. See spec section 25.5 for the distinction between SDR reference-display viewing and HDR composition.


## 2026-11-26 — Chromatic-adaptation decisions and remaining work

**Owner-approved for v1 (2026-11-26):**
- ICC linear Bradford is the single chromatic-adaptation method for relative-colorimetric RGB sources whose white point differs from D65.
- Full adaptation only; no partial-adaptation control and no per-window/per-output CAT selector.
- The source-description model must explicitly distinguish relative-colorimetric RGB from absolute-colorimetric XYZ / already-adapted PCS. Do not infer this from transfer function, primaries or buffer format; this prevents double adaptation.

The approved pipeline is: alpha interpretation → transfer decode → source RGB-to-XYZ → full Bradford to D65 if needed → XYZ-to-linear-BT.2020 → resolve absolute luminance semantics and divide by 203 cd/m² → linear premultiply → RGBA FP16. Negative intermediate components remain valid and must not be clamped. Reference-white scaling is independent of CAT.

**Remaining design questions:**
- ICC profile ingestion/CMM: owner-approved decision is parametric Color Descriptions only in v1; arbitrary ICC profiles and CMM integration are deferred to a separately approved future version.
- Define validation tolerances and canonical white-point precision for identity detection and matrix caching.
- HLG remains gated pending system-gamma / nominal-peak semantics; non-finite FP16 input/output policy remains open.

Evidence: ICC.1:2022 clauses 6.2 and Annex E recommend linear Bradford where there is no reason to choose another method, citing broad implementation and excellent visual performance. W3C CSS Color 4 (2026-11-12 CRD) uses linear Bradford for D65/D50 conversions and specifies the transform pipeline from linear RGB through XYZ with adaptation where needed. Sources: ICC.1:2022, https://www.color.org/specifications/ICC.1-2022-05.pdf; W3C CSS Color 4, https://www.w3.org/TR/2026/CRD-css-color-4-20261112/.

Durable owner decision: `decisions/2026-11-26--hdr-linear-bradford-and-source-semantics.md`. These are design decisions only; they do not freeze the extension wire ABI or authorize Xserver implementation.

Clarification to the section 26 pipeline: relative SDR (e.g. sRGB) linear XYZ is scaled by its declared reference-white cd/m²; PQ decoding already yields absolute luminance and must not be multiplied by that reference-white value; absolute-colorimetric XYZ/PCS keeps its supplied absolute scale. All are then expressed on the common 203 cd/m² working scale. See latest spec commit `3444503d`.


## 2026-11-26 — Owner decision: parametric Color Descriptions only in v1

The owner approved deferring arbitrary embedded ICC profiles and general-purpose CMM integration beyond v1. The first Color Description model will use explicit parameters: RGB primaries, white point, transfer function, luminance/reference-white semantics and relative-versus-absolute colorimetric interpretation. See specification section 26.6. This is a scope decision, not a wire-ABI freeze or implementation authorization.

## 2026-11-26 — Direct output path without a compositor (proposal)

The owner raised the possibility of converting directly into each monitor's output color space when no compositor is active. The design proposal is documented in specification section 27:

- Convert the final desktop image late and independently per output, not once globally, because outputs may have different color spaces and a window may span them.
- Prefer per-CRTC DRM/KMS color-pipeline blocks (degamma LUT, CTM, gamma LUT) where sufficient; otherwise use output-specific GPU/shader scanout buffers; preserve legacy SDR fallback when no correct transform is available.
- Treat this as a separate path from per-window conversion into the common linear BT.2020 compositor handoff.
- A final-output transform cannot recover per-window color semantics already lost during rasterization. Rich per-window HDR descriptions may require internal redirection/composition or a future rendering contract.
- Audit Present/direct scanout, overlays, cursors and video planes separately; primary-plane color management alone is insufficient.

This is a proposal for investigation, not yet an owner-approved architecture or implementation authorization.

## 2026-11-26 — modesetting output-pipeline audit and NVIDIA compatibility requirement

Xserver `master` was refreshed at `bb06f6ddca766c41c81494ae228c11e53df59590`. The current modesetting DDX source was inspected in `hw/xfree86/drivers/video/modesetting/drmmode_display.c`, `drmmode_display.h` and `present.c`.

Verified observations:
- The modesetting CRTC property model currently includes ACTIVE, MODE_ID, GAMMA_LUT, GAMMA_LUT_SIZE and CTM; no DEGAMMA_LUT support was found in that model.
- GAMMA_LUT is enabled only when the CRTC reports a nonzero GAMMA_LUT_SIZE. The current default enables it for sizes up to 4096, with the existing UseGammaLUT option as an override. Otherwise the legacy drmModeCrtcSetGamma path is used.
- The LUT is 1D RGB; CTM is a separate 3x3 transform. This does not constitute a complete HDR pipeline.
- Present flip eligibility checks format/modifier support across every active CRTC. Cursor programming is separate; sprite/overlay visibility can affect flip eligibility.
- The modesetting DDX uses shared screen-pixmap and per-CRTC scanout state; more investigation is required before claiming support for arbitrary per-output shader targets, clone topologies or all PRIME paths.

**Owner requirement:** future HDR work must not break the proprietary NVIDIA Xorg DDX; NVIDIA is not required to support HDR. Keep HDR opt-in and runtime capability-gated. A DDX without support must preserve legacy SDR/X11 behavior. Avoid mandatory new driver callbacks, public driver-ABI changes, generic-core DRM/GBM/Vulkan dependencies, or a raised global OpenGL baseline. Preserve legacy Composite, Damage, Present, DRI3, RandR gamma, pixmap and scanout behavior when the new contract is not negotiated.

The proprietary NVIDIA DDX is external to this repository and was not inspected or tested. Its compatibility is a mandatory future validation target, not a verified fact. Detailed findings and test gates: spec section 28. Durable owner requirement: `decisions/2026-11-26--hdr-driver-compatibility-and-nvidia.md`.

No Xserver implementation changes were made. No implementation authorization follows from this audit.


Further source audit detail (same Xserver master HEAD `bb06f6ddca766c41c81494ae228c11e53df59590`): the normal modesetting screen pixmap is backed by a shared `front_bo`; CRTC scanout normally uses its own source origin, while PRIME paths may select per-CRTC scanout pixmaps. KMS gamma-LUT/CTM properties are CRTC-scoped, so cloned connectors on one CRTC share that state; per-connector distinct pixel transforms cannot be assumed. Cursor planes and cursor DRM operations are separate from primary-plane pixels. Present format/modifier checks require support across all enabled CRTCs, so a new FP16 screen-pixmap requirement could regress existing flips or initialization. See spec section 28.7.


## 2026-11-26 — ScreenRec ABI / private operation-table audit

Xserver master was refreshed at `3132e4b7997b525d046e727c1db6656d14b5bc20`. Owner prefers that any new HDR screen/backend operations be attached through additional DIX private state rather than by extending ScreenRec.

Verified distinction: ScreenRec's legacy `void *devPrivate` is a single opaque DDX pointer and must not be repurposed; `PrivateRec *devPrivates` is the DIX-managed private-key store and is the appropriate attachment. Do not change `DevPrivateType` / `PRIVATE_LAST`: `screenSpecificPrivates[PRIVATE_LAST]` is embedded in ScreenRec, so its size affects ScreenRec layout. Use the existing PRIVATE_SCREEN key type with a core-owned key and private record. `dixRegisterPrivateKey()` supports late registration and fixes up both regular and GPU screen private allocations. Core must own key/record lifetime; copy and validate an optional versioned operations table and clear callbacks before backend teardown. No registration means no HDR operations and legacy SDR continues.

The NVIDIA compatibility shim is unusually explicit: `CONFIG_LEGACY_NVIDIA_PADDING` conditionally inserts `reserved_for_nvidia_470_and_390` between `NameWindowPixmap` and `totalPixmapSize`; Meson option `legacy_nvidia_padding` controls it; `xf86Module.h` selects ABI 28.1 vs 28.0; `LoaderGetABIVersion()` reports special NVIDIA ABI 25.2 when padding is enabled and the module is identified as proprietary NVIDIA. `dix/pixmap.c` initializes the reserved field to NULL. The separate `legacy_nvidia_340x` option concerns old entry points. HDR must not change any of these layouts, options, or loader decisions.

Detailed owner direction, lifetime constraints and test matrix: spec section 29. Durable decision: `decisions/2026-11-26--hdr-screen-private-ops-and-nvidia-abi.md`. No Xserver source was modified and no implementation is authorized.


## 2026-11-26 — Internal Xserver-Core / DDX / Glamor boundary

Xserver `master` was refreshed at `3132e4b7997b525d046e727c1db6656d14b5bc20`; workspace `X11Libre/mpbt-workspace:mtx/agent-config` was refreshed at `aba0f93896274daa394cc7e3e343df55d6486ef7`. The current Glamor source was inspected: `glamor_screen_private` is already attached through a Glamor-owned `PRIVATE_SCREEN` key; normal pixmap storage is represented by `glamor_pixmap_private` and FBOs whose formats derive from X pixmap depth. The DRI3 export path is `PixmapPtr`-based and is not itself a color-managed buffer contract. Glamor currently accepts desktop GL 2.1 / GLES 2.0 baselines; FP16 renderability and shader precision are not guaranteed by those baselines.

**Design proposal recorded in specification section 30** (spec commit `e845da71c89f60ddf10526bb3065594ce6753427`):
- Three ownership layers: DIX/core policy and generations; optional per-screen DDX provider; Glamor GPU transform engine. A separately negotiated Composite extension exposes transformed buffers.
- Use a Glamor-private opaque FP16 color-buffer object, not a fake 64-bpp X pixmap or changed core pixmap depth.
- Core owns a copied/versioned optional provider ops table in its existing `PRIVATE_SCREEN` record. The DDX registers after Glamor/context initialization; no registration means legacy SDR.
- First in-tree provider may be modesetting only. It delegates GPU transforms to Glamor and coordinates external buffer export/sync. Proprietary NVIDIA DDX need not register or support HDR.
- No direct Glamor dependency in generic DIX; no GL/EGL/GBM/DRM types in the core provider interface; no mandatory Vulkan/DRI3 dependency and no higher GL baseline.
- Probe actual FP16 FBO renderability, shader precision, source import, compositor export, dimensions and end-to-end synchronization at runtime. Capability is per screen and end-to-end.
- Core owns source/transformed generations; publish immutable synchronized generations, retain old ones until compositor release, and do not update a buffer still in use.
- Legacy Composite semantics remain unchanged absent explicit versioned negotiation. Failure must not leak an untransformed buffer under the working-space contract.
- Exact provider API, transport, Composite wire contract, full source-path coverage, dimension/tiling policy and failure transition remain open.

No Xserver source code was changed. This is a design proposal, not implementation authorization.


### Follow-up: modesetting / Glamor dynamic module lifecycle

A further read of `hw/xfree86/drivers/video/modesetting/driver.c` at Xserver HEAD `3132e4b7997b525d046e727c1db6656d14b5bc20` refined section 30:
- modesetting loads `GLAMOR_EGL_MODULE_NAME` through `xf86LoadSubModule()` and resolves Glamor functions using `LoaderSymbolFromModule()`; function pointers live in the per-screen modesetting record.
- `try_enable_glamor()` only enables Glamor after `egl_init2` succeeds. Existing `glamor_gbm` only proves the current texture-GBM-BO capability, not FP16 renderability/export or compositor synchronization.
- The provider should be owned by modesetting and delegate to new optional Glamor helper symbols resolved separately. Missing symbols or failed feature probes mean HDR unavailable, not DDX initialization failure.
- modesetting `CloseScreen()` frees BOs and may destroy GBM before chaining to the wrapped screen close path. The provider must quiesce and unregister core callbacks before those resources are destroyed; `FreeScreen()` later frees the modesetting record. The loaded Glamor module must remain pinned while callbacks can reach its function pointers.

Specification section 30.9 records these concrete lifecycle constraints (follow-up spec commit `02770890c38c71304c04330e7cf08f79478af6c6`). No source code was changed.


### Owner clarification — paired modesetting / Glamor deployment

The owner confirms that the modesetting DDX and Glamor module are always built and deployed together from the same codebase. This removes the need to treat their internal HDR helper interface as an independently versioned optional module ABI.

Updated design in HDR specification section 30 (commit `49303af27f6e059caebfce1c36da15769a1f963b`):
- modesetting may resolve required internal HDR helper symbols from its paired Glamor module through the existing module loader; missing symbols indicate a broken/mismatched installation, not an ordinary runtime HDR-unavailable condition;
- no optional-symbol compatibility shim is needed between the paired components;
- HDR itself remains runtime-optional: failed FP16/shader/export/synchronization/hardware probes simply leave HDR unregistered for that screen;
- core remains independent of Glamor, and NVIDIA remains on the legacy SDR path unless it explicitly implements a provider;
- callback/resource teardown ordering remains mandatory.


### 2026-11-26 — Color-buffer ownership / DMA-BUF / synchronization design

Refreshed Xserver master: `3132e4b7997b525d046e727c1db6656d14b5bc20`.

Source facts:
- `glamor` is a static library linked into the separately loaded `libglamoregl.so`; `modesetting_drv.so` loads Glamor through the Xorg module loader and resolves symbols dynamically. The modules are built/deployed together, so new internal HDR helpers are required same-build symbols, not optional compatibility variants.
- Glamor's EGL private state owns the EGL display/context, DRM fd, and GBM device. modesetting obtains that same GBM device through `glamor_egl_get_gbm_device()` and uses it for modesetting BOs when Glamor is enabled.
- Glamor already exports DMA-BUFs from pixmaps and has `glamor_egl_flush_fence_fd()` for exporting an EGL native fence after `glFlush()`.
- Existing DRI3 syncobj support is a distinct mechanism and its capability probe does not prove a compositor-facing acquire/release protocol.

Design proposal recorded in HDR spec section 30.10 (commit `5cb70e943dd77d791e96162d85dc8b1dd1b0a1be`):
- DIX/core owns logical window/buffer generations and references only.
- modesetting owns the optional per-screen provider and orchestration, not a second GBM allocator.
- Glamor owns opaque physical FP16 color-buffer objects (GBM BO/EGLImage/GL texture/FBO), DMA-BUF export, and EGL synchronization.
- The Composite extension owns FD handoff and generation-correlated compositor release.
- Export descriptor includes FourCC, modifier, dimensions and per-plane FD/stride/offset; exact FP16 DRM format remains open.
- Do not require KMS scanout usage for compositor input buffers unless a separate direct-scanout optimization requires it.
- Initial sync proposal is explicit native-fence FD in both directions. Existing fence export helper is only a building block; import/wait and consumer release must be validated end-to-end.
- Section 30.3's illustrative provider table needs separate compositor-release/reuse and final physical destruction semantics before API freeze.

No Xserver source code was changed. No implementation authorization was granted.

FP16 DMA-BUF format research follow-up: `DRM_FORMAT_ABGR16161616F` is a concrete candidate for the RGBA FP16 handoff. Its DRM definition describes little-endian A:B:G:R 16-bit floating components, corresponding to R/G/B/A component order in little-endian memory. It is not yet a fixed requirement; runtime GL renderability, GBM allocation/modifier support, export and compositor import/channel/alpha interpretation must all be tested. Big-endian handling and alternative formats remain open. Specification follow-up commit: `1e7ce056f3277694bd1c2841c048467641e893e9`.


### 2026-11-26 — Buffer-generation state machine and release-fence lifecycle

Detailed lifecycle review used Xserver master HEAD `f6df545643f02d04d06ac08f7c81f4da05f7c4cc`; final cross-check refreshed current master to `ee4791f92516141a45b9014aaab7d0eff6afdd3a`. The relevant Glamor native-fence helper, EGL private state, and modesetting dynamic Glamor-loading/GBM integration are unchanged. A further current-master refresh to `31f845bec4425e1b2048c7763497d752dfe05352` (commit `modesetting: record the probed DRM node before claiming an fb slot`) again confirmed the Glamor fence helper and modesetting integration unchanged. A further current-master refresh to `514357ad2bdb06689f615f87936d60d13cb9a653` (commit `xfree86: pass the active ServerLayout options to configServerFlags()`) again confirmed the Glamor fence helper and modesetting integration unchanged. Rechecked the current Glamor EGL native-fence export helper: `glamor_egl_flush_fence_fd()` creates a native-fence sync, calls `glFlush()`, duplicates the fence FD, destroys the EGL sync and returns the FD. This proves a producer-fence export building block only. The existing `glamor_egl_syncobj_supported()` remains a DRI3-specific timeline-syncobj probe, not proof of compositor release support.

Specification section 30.11 committed as `cb454408f839cd91db312d97ebcf2214e74f98c5`.

Key proposed rules:
- Separate logical content-generation lifecycle from physical Glamor allocation lifecycle.
- A published generation is immutable and leased to the compositor until one matching release is received.
- Key each lease by client epoch, screen, window and monotonic generation; reject stale, duplicate and mismatched releases.
- Producer fence covers all transform writes; compositor waits before sampling.
- Consumer release fence covers all compositor reads; Glamor imports it and queues a GPU-side wait in the same serialized context/queue before reuse.
- CPU blocking waits are not the normal fallback. If both native-fence directions and server-side wait cannot be proven, do not advertise the HDR handoff.
- No buffer reuse on disconnect, timeout, missing release, or fence-import failure. Quarantine/orphan instead; timeout is diagnostic, never proof of GPU completion.
- Bound the pool, coalesce Damage/Present updates, and never block the Xserver event loop waiting for a buffer.
- v1 proposal uses full-window transforms into fresh destinations; partial updates/copy-forward are deferred until immutable-generation handling is proven.
- Provider API needs separate release-fence ordering, reusable-pool return, terminal destruction, and provider quiesce operations. The old illustrative single `release_buffer()` callback is not sufficient.

No Xserver source code was changed. The new state machine is a proposal pending owner review; implementation remains unauthorized.


## 2026-11-26 — Provider API and compositor FD handoff proposal

Xserver master was refreshed to d96a26a11ca6ddc53050f4a96dd0becee9858077. Source checks of Xext/composite/compext.c, Xext/dri3/dri3_request.c and os/io.c confirmed:
- CompositeNameWindowPixmap registers a reference to the exact current PixmapPtr; NameWindowPixmap does not replace the pixmap resource returned to the compositor.
- DRI3 rejects non-local clients and uses SetReqFds()/ReadFdFromClient() for incoming FDs and WriteFdToClient() for reply FDs. The helpers rely on XTRANS_SEND_FDS and otherwise fail.
- DRI3 imports buffers as ordinary X pixmaps and is not an appropriate color-semantics or FP16 buffer API. The new path must not require DRI3/libdrm in generic DIX.

Spec section 30.12 now proposes a separate versioned color-management extension and a two-phase handoff: BufferReady event without FDs, AcquireBuffer request/reply with DMA-BUF plane FDs plus producer fence, and ReleaseBuffer request with a generation-correlated release fence (or explicit NO_USE when no GPU read was submitted). The protocol is a proposal; exact name, wire layout, compositor authority, Xinerama behavior, XCB FD reception, error handling and security policy remain open.

The internal provider proposal now separates begin/collect transform, descriptor/fence export, consumer release-fence import/queue-wait, pool return, terminal destruction and quiesce. Core retains source snapshots and logical generations; modesetting orchestrates; Glamor owns physical buffers and GPU synchronization. No ScreenRec layout changes or mandatory NVIDIA callbacks.

No Xserver source code was changed. No implementation authorization was granted.

## 2026-11-26 — XCB FD transport verification

X11Libre/mirror.fdo.libxcb master was inspected at `aa7f3256060451ad65a38feeccf792f44181a4e0`. `xcb_out.c` implements request FD passing with `xcb_send_request_with_fds()`; `xcb_in.c` associates reply FDs only for pending requests marked `XCB_REQUEST_REPLY_FDS`, reads the FD count from reply `pad0`, and appends descriptors after the reply payload. `xcb_get_reply_fds()` locates the array. `c_client.py` generates the request flag and reply accessor automatically when xcb-proto declares `<fd>` fields. Received FDs are caller-owned and must be closed before freeing the reply; outgoing FDs are transferred to XCB ownership.

The current implementation sets `XCB_MAX_PASS_FD` to 16, but this is an implementation limit, not a wire ABI. FD passing is conditional on `HAVE_SENDMSG`. Proposed v1 cap: up to four DMA-BUF object FDs plus one producer fence in AcquireBuffer; one release-fence FD or zero for NO_USE. The extension must ship protocol XML and generated bindings; raw requests without the reply-FD flag are unsafe. Client-side FD support is a build prerequisite that the server cannot infer from its own QueryCapabilities response.

Spec section 30.13 records these details. The concrete XML schema, runtime transport matrix and compositor interoperability remain unverified. No Xserver code changes.

## 2026-11-26 — Composite redirect ownership audit

Xserver master `9f1d28b59b6af78033b7f0d0c170935308de046f`: `CompWindowRec` stores per-window `CompClientWindowRec` registrations. `compRedirectWindow()` permits only one `CompositeRedirectManual` client per window (`BadAccess` on a second), while automatic registrations may coexist. `compRedirectSubwindows()` registers existing children individually and future children through its parent resource; Composite resource cleanup removes the per-client registrations.

Therefore Composite does not provide a global per-screen compositor owner. Spec section 30.14 proposes an exclusive client-owned HDR compositor claim per screen plus a check that the same client owns manual Composite redirection for each subscribed window. Automatic redirection is excluded from v1; `_NET_WM_CM_Sn` remains a discovery convention, not server authorization. PanoramiX/Xinerama scope and helper lifecycle remain open.

No Xserver code changes.

## 2026-11-26 — PanoramiX/Xinerama Composite path

Xserver master `9f1d28b59b6af78033b7f0d0c170935308de046f`: when `compositeUseXinerama` is active, Composite redirect/unredirect requests fan out to each underlying screen. `CompositeNameWindowPixmap` creates a `PanoramiXRes` with one physical pixmap reference per screen. This is distinct from multiple RandR outputs on one ScreenRec, which can still share one output-independent transformed window buffer.

Spec section 30.15 proposes v1 support for ordinary ScreenRec and RandR multi-output, but explicit unsupported capability when the Composite PanoramiX/Xinerama multi-screen path is active. A future protocol could define one logical generation as a set of per-screen buffer descriptors and leases; not designed yet. Existing Composite remains unchanged.

## 2026-11-26 — Provisional v1 protocol matrix

Spec section 30.16 adds a field-level request/reply/event matrix for QueryVersion, QueryCapabilities, AcquireCompositor, ReleaseCompositor, SubscribeWindow, UnsubscribeWindow, AcquireBuffer and ReleaseBuffer. It distinguishes ordinary frame races (`NOT_READY`, `STALE`, `UNSUPPORTED`) from X protocol errors, defines BufferReady/BufferInvalidated/StreamError events and states lease/generation invariants.

The matrix is not a wire ABI. Exact field widths, opcodes, xcb-proto XML, extension error mapping and generated-binding tests remain open. No Xserver implementation.

### 2026-11-26 — XCB protocol-schema mapping

The provisional Composite color-managed handoff was mapped against xcb-proto master commit `c70aba5cc6ae87757111dac737fc814b3605f0d4` and DRI3 XML. xcb-proto supports single FD fields and counted FD lists in requests/replies; reply FD count belongs in the first reply data byte (`nfd`). libxcb generated reply-FD handling and `xcb_send_request_with_fds()` were previously verified at `aa7f3256060451ad65a38feeccf792f44181a4e0`.

The new section 30.17 proposes a client-owned per-screen CMCONTEXT resource/epoch, manual-Composite-redirect authorization, AcquireBuffer replies with object FDs followed by producer fence, and ReleaseBuffer counted FD lists (one release fence or zero for NO_USE). Full correlation events need XGE rather than a fixed 32-byte event. FD-less transports must report unsupported. Exact XML, layout/alignment, XGE subscription, Xtrans behavior and generated-binding round-trip tests remain open. No XML or Xserver code changed; implementation remains unauthorized.

### 2026-11-26 — Xtrans FD transport audit

Current Xserver master `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89` confirms Xtrans FD passing is implemented for `local`/`unix` domain sockets, while TCP/INET/INET6 callbacks explicitly fail. Capability must be per connection, not inferred from build flags or loopback/local classification. `SetReqFds()` only logs mismatches and overwrites `req_fds`; a new handler must strictly compare actual ancillary count to declared `fd_count` before consuming. Critical blocker: `appendFd()` in `os/Xtranssock.c` returns void; `_XSERVTransSocketSendFd()` unconditionally returns success even if queue allocation failed and the FD was closed. `WriteFdToClient()` is therefore not a reliable success signal until Xtrans propagates queue failures and has tests. XGE events are supported by current xcb-proto conventions. No code/tests changed; no implementation authorization.

### 2026-11-26 — Correction: request-scoped ancillary FD accounting

A closer trace corrects one point in spec section 30.18: `ClientRec.req_fds` is the remaining expected-to-consume counter set by `SetReqFds()`, not the actual number of ancillary FDs received for the current request. Xtrans queues received FDs connection-wide without preserving their request-byte boundary; `ReadFdFromClient()` pops from that queue, and cleanup drains only declared-but-unconsumed FDs. A handler cannot compare `client->req_fds` to actual received count. Reliable HDR handoff therefore requires Xtrans request-boundary FD accounting, exact count exposure/rejection of extras, receive queue allocation failure propagation, and send queue allocation/ownership error propagation. No source/tests changed.

### 2026-11-26 — FD marker offsets / output ordering

HDR spec section 30.20 records a new source-backed framing design. Linux `unix(7)` documents SCM_RIGHTS as a SOCK_STREAM barrier: the `recvmsg()` containing ancillary data returns through the byte carrying the FDs. For Linux AF_UNIX, Xtrans can record the marker offset as `read_offset + returned_bytes - 1` if clients attach the FD group to the first byte of the X request. The input parser must correlate that offset with absolute request boundaries; current `ReadRequestFromClient()` reads up to remaining input-buffer capacity and may read ahead across pipelined requests, while Xtrans keeps only a connection FIFO.

New findings: receive path ignores `MSG_CTRUNC` and must reject truncated/malformed cmsgs and fail closed on allocation/association errors. Server output currently attaches queued FDs to the first byte of the next transport write, although `FlushClient()` may start with earlier buffered replies/events. libxcb master `aa7f3256060451ad65a38feeccf792f44181a4e0` has a similar source-level hazard: `send_fds()` does not flush `out.queue`; `send_request()` may buffer the FD-bearing request behind earlier bytes; `_xcb_conn_wait()` attaches FDs to the first byte of the combined vector. Both sides need explicit byte-offset/reply-segment ordering and regression reproducers. Linux AF_UNIX-only capability gate until other platforms are verified. No source/XML/tests changed.

### 2026-11-26 — Proposed transport/API contract

HDR spec section 30.21 proposes the future internal transport contract: per-connection FD capability; receive results carrying ordered FD groups with absolute marker byte offsets; strict request-boundary validation; output FD markers bound to exact reply byte offsets/segments; and libxcb output ordering that drains prior buffered bytes before staging an FD group atomically. Keep new DIX/Xtrans helpers private/additive, preserve legacy DRI3 and NVIDIA ABI, and fail closed to legacy SDR. Implementation order: reproduce Linux AF_UNIX barrier semantics; implement/test Xtrans receive accounting; implement ordered server output; fix/test libxcb request ordering; then add extension round-trip tests and freeze XML. No source/XML/tests changed; no implementation authorization.

## 2026-11-26 — SCM_RIGHTS marker-offset correction and Xtrans PRs

Current Xserver master at refresh: `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89`.

- PR [#4230](https://github.com/X11Libre/xserver/pull/4230), branch `test/xtrans-af-unix-fd-framing`, adds Linux AF_UNIX socketpair regression tests for read-ahead/coalesced reads, separate SCM_RIGHTS deliveries, and `MSG_CTRUNC`. Initial CI exposed a duplicate declaration of `xtrans_fd_test()` in `test/tests.h`; removed the duplicate in commit `6d8ee1bcdf6a261c84690a2a485fdec2be048d84`. CI for this exact head was queued at the last check; do not treat it as green yet.
- PR [#4231](https://github.com/X11Libre/xserver/pull/4231), branch `fix/xtrans-reject-truncated-fd-groups`, rejects truncated ancillary input and closes delivered FDs. Its build matrix was green in the last observed run except that the Solaris job was still running; the sign-off action failed with `Resource not accessible by integration`, so that check is an infrastructure/permission failure, not evidence of a missing sign-off. The exact run must be refreshed before status claims.
- The #4230 read-ahead test proves that a single `recvmsg()` can return ordinary bytes preceding an FD-bearing `sendmsg()` together with the entire FD-bearing payload. Consequently the section 30.20 formula `read_offset + nbytes - 1` is invalid: it points at the last returned byte, not necessarily the first byte of the FD-bearing request. Corrected the design draft in section 30.22; no replacement marker-association algorithm is approved yet.
- Independent follow-up finding: `appendFd()` in `os/Xtranssock.c` returns void and silently drops a descriptor on allocation failure (with a TODO to mark the connection broken). The receive loop ignores this failure and can leave a partial FD queue; the send path also reports success. This is a separate fail-closed/error-propagation gap not addressed by #4231. Needs a scoped design and regression test before implementation.
- No HDR rendering or extension implementation was started. No protocol XML or wire ABI was frozen.

## 2026-11-26 — DRI3 FD-passing compatibility review

Owner correctly noted that DRI has used FD passing successfully for years. Audited current Xserver master `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89`:

- DRI3 uses the established connection-wide FIFO: Xtrans `recvmsg()` appends received descriptors; DRI3 calls `SetReqFds(N)` and consumes them in order with `ReadFdFromClient()`. Examples: `proc_dri3_pixmap_from_buffer()`, `proc_dri3_pixmap_from_buffers()`, `proc_dri3_fence_from_fd()`.
- Server replies call `WriteFdToClient()` immediately before `X_SEND_REPLY_SIMPLE()`. Xtrans queues FDs and attaches them to the next socket write using `sendmsg()`.
- Therefore the lack of an exact byte offset in a batched `recvmsg()` does not itself invalidate DRI3. Its association is FIFO/protocol-order based. Exact marker offsets should not be made a universal prerequisite for HDR, and a replacement transport API is not justified absent a concrete need.
- Limits remain: `SetReqFds()` only logs mismatches and overwrites the expected-to-consume counter; Xtrans does not retain ancillary group boundaries; `appendFd()` silently closes on allocation failure and its callers still report success. Also test output ordering if an earlier flush leaves bytes buffered after EAGAIN before a later FD-bearing reply.
- Revised HDR spec section 30.23: preserve legacy FIFO API, use explicit per-message FD counts and ordered consumption, harden allocation/truncation/error handling additively, and add tests for read-ahead, multiple FD-bearing requests, interleaved ordinary requests, count mismatches/extras, and output backpressure. Sections 30.20–30.21 are superseded where they require exact offsets universally or propose replacing the FIFO.
- No Xserver implementation or protocol XML was changed.


## 2026-11-26 — Xtrans FD queue allocation failure PR

Opened draft [X11Libre/xserver PR #4232](https://github.com/X11Libre/xserver/pull/4232), branch `fix/xtrans-fd-queue-allocation-failure`, head `401caa60a35ccb18ce7072528b34b754f7d6d031`, based on master `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89`.

- `appendFd()` now returns `-1/ENOMEM` without closing the FD on allocation failure.
- Send-side queueing propagates the failure, leaving FD ownership with the caller.
- Receive-side allocation failure closes the failed and remaining descriptors from the current ancillary message plus all descriptors already queued on that connection, then fails the read with `ENOMEM`.
- Added Linux tests through the actual Xtrans local transport API. Linker-wrapped `malloc()` injects failure in send queueing and partway through a multi-FD receive; tests check caller ownership, exact FD cleanup and empty FIFO.
- Initial exact-head workflow run `45881893934` exposed a compile error in the new test: `__wrap_malloc` lacked a prior prototype under `-Wmissing-prototypes`. Added the prototype in commit `f8d278e9711f3a3750d802cb5e5a7855ae514d9f`; a fresh exact-head workflow had not yet appeared at the last check. No local build/test run is claimed. PR remains draft and requires full CI plus code review.
- PR #4232 touches `os/Xtranssock.c`, also modified by #4231. Coordinate merge/rebase order; neither PR is considered merge-ready until exact-head CI and review pass.

This PR hardens the established DRI3-compatible FIFO; it does not introduce byte-offset association or change the public Xtrans API.


## 2026-11-26 — Signed-Off-By workflow permission diagnosis

Inspection of the failed `Check Signed-Off-By` job logs and the action source clarified the failure on Xserver PRs #4230, #4231 and #4232:

- The action successfully fetched and enumerated the PR commits, then raised `Resource not accessible by integration`.
- Its source calls `pulls.get()` and `pulls.listCommits()`, and when unsigned commits are found it calls `issues.createComment()`. The workflow currently grants only workflow-level `contents: write`; the sign-off job lacks permission to post a PR comment.
- Opened draft [PR #4233](https://github.com/X11Libre/xserver/pull/4233), branch `ci/fix-signoff-action-permissions`, head `34444903c2caa2d29e5f576973793109c4b0258b`. It grants `pull-requests: write` only to the sign-off job, enabling the action's required PR API/comment access without widening build-job permissions.
- Exact-head workflow run `45882365691` was queued at the last check. This PR itself is unsigned and should cause the action to report a DCO violation once comment permission works; that is expected and does not waive DCO.
- Important: the existing sign-off failures are not merely harmless infrastructure noise. The action logs indicate it found at least one unsigned commit and then could not post its explanatory comment. After #4233 is validated, rerun checks on #4230–#4232 and add valid `Signed-off-by` trailers where missing. Do not merge until the actual DCO check passes.


## 2026-11-26 — Authorized DCO sign-off and replacement PRs

The owner explicitly authorized ChatGPT to apply the owner's DCO sign-off to these Xserver contributions. The identity was verified against existing signed commits in X11Libre/xserver:

`Signed-off-by: Enrico Weigelt, metux IT consult <info@metux.net>`

To avoid rewriting/force-pushing existing PR branches (the collaboration protocol prohibits force-push), created one-commit replacement branches from the same master base. Each replacement commit has the exact same Git tree as its predecessor PR head, parent `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89`, and the authorized DCO trailer. GitHub API verification confirmed both commit author and committer as `Enrico Weigelt <info@metux.net>` and the trailer in the commit message.

| Original draft | Signed-off replacement | Replacement head |
|---|---|---|
| #4230 | [#4234](https://github.com/X11Libre/xserver/pull/4234) | `ec8356ff43d5f5674983238bbb7cb7d62ff71a9a` |
| #4231 | [#4235](https://github.com/X11Libre/xserver/pull/4235) | `6499dc22620a0378c76a083a7c0afa028060eead` |
| #4232 | [#4236](https://github.com/X11Libre/xserver/pull/4236) | `e73f28888e3c6070ed6d208af5bd3eb557f29ae9` |
| #4233 | [#4237](https://github.com/X11Libre/xserver/pull/4237) | `d9bdcdd8a505dfc7586ed057993211232dc070c7` |

All four replacement PRs are draft, each contains exactly one commit, and CI was queued on their exact heads. The original PRs remain open but now link to the replacements; do not close them until the replacement CI and DCO checks are verified. No local Xserver build/test run is claimed.


## Xserver SCM_RIGHTS PRs — consolidate signed-off work on original PRs (2026-11-26 20:10Z)

- Owner clarified that separate replacement PRs are not wanted and explicitly authorized amend/force-push for owner-controlled PR branches. Updated `COLLABORATION.md` to allow this narrow exception: use force-with-lease against the observed exact old head; never rewrite another agent/shared branch without the owner's authorization.
- Rewrote the original PR branches as single DCO-signed commits instead of maintaining replacement PRs. All new commits are based directly on current Xserver master `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89` and preserve their respective PR trees, except #4232 which additionally fixes the Alpine/musl linker issue described below.
  - #4230 branch `test/xtrans-af-unix-fd-framing`, head `8aaa71ad6d424e987ab5880fd97c6fd86b30f2f6`, CI run `45888660431` queued.
  - #4231 branch `fix/xtrans-reject-truncated-fd-groups`, head `dfe2e77d4c832ac00820fd2f231b85c024d0eede`, CI run `45888664565` queued.
  - #4232 branch `fix/xtrans-fd-queue-allocation-failure`, head `c50bd2aa6b4f12f9fd153613f78a5b037c7cbac9`, CI run `45888560671` queued.
  - #4233 branch `ci/fix-signoff-action-permissions`, head `2c65e302c47d6edddb8296cd1321e7354f1f851a`, CI run `45888669984` queued.
- All four commits carry the explicitly authorized trailer `Signed-off-by: Enrico Weigelt, metux IT consult <info@metux.net>`. Branch updates used force-with-lease with the previously observed heads. PRs #4230–#4233 remain open; no merge performed.
- Closed replacement PRs #4234, #4235, #4236 and #4237 as superseded, not merged. The original PRs now hold the active changes.
- CI exposed a genuine Alpine/musl failure on former #4236 head `e73f28888e3c6070ed6d208af5bd3eb557f29ae9`: linker error `hidden symbol __wrap_malloc ... is referenced by DSO`. Updated `test/xtrans-fd-alloc.c` to declare `__wrap_malloc` with `visibility("default")`; new head #4232 is awaiting exact-head CI. This targeted fix is based on the linker log and has not yet been validated by a rerun.
- The signed-off check completed successfully on replacement #4234's exact head (run `45883291726`), confirming the DCO trailer is recognized. New exact-head checks are queued on the original PRs; no current CI success is claimed for the rewritten heads.
- Xserver master remains `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89`. No local build/tests were run. No PR was merged.


## Xserver SCM_RIGHTS PR deep review and test/merge ordering (2026-11-26 22:30Z)

- Deep review confirmed the completed exact-head CI runs for the first consolidated commits:
  - #4230 run `45888660431`: 18 jobs success, 7 skipped, no failures; DCO job success. Ubuntu `xserver:unit` ran successfully.
  - #4231 previous head run `45888664565`: 18 success, 7 skipped, no failures; DCO job success. This head was subsequently extended with a live MSG_CTRUNC test and is superseded by current head below.
  - #4232 previous standalone head run `45888560671`: 18 success, 7 skipped, no failures; DCO job success. Alpine/musl succeeded after adding default visibility to `__wrap_malloc`. This head was subsequently stacked and is superseded by current head below.
  - #4233 run `45888669984`: 18 success, 7 skipped, no failures; DCO job success. Workflow log confirms the job token had `PullRequests: write`.
- Seven jobs are workflow-skipped (Arch, macOS, Cygwin, image/dependency and release jobs); therefore record this as all executed jobs green, not every possible platform exercised.
- Additional review found that #4231 previously had no live Xtrans test for its `MSG_CTRUNC` cleanup. Added `test/xtrans-fd-trunc.c`: it sends 129 FDs over a real local Xtrans connection (receive buffer is sized for 128), expects `_XSERVTransRead()` to fail with `EMSGSIZE`, and verifies no received descriptor remains open. Current #4231 head `d515dc6959b28fa2f2c25c8259c48e80bfc54a79`, parent master `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89`; exact-head CI run `45904081384` is in progress; DCO job already passed.
- Review found overlapping test registration insertion points between #4230 and #4232. Moved #4232's `xtrans_fd_alloc_test` registration/prototype after `xkb_test`; #4230 remains after `xfree86_test`, and #4231's truncation test is registered after `ddc_tests`. Their `test/meson.build` insertions also use distinct anchors. This avoids known same-gap conflicts when the three changes are merged.
- Stacked #4232 on #4231 to make the source dependency explicit and avoid competing edits to `os/Xtranssock.c`. Current #4232 base is branch `fix/xtrans-reject-truncated-fd-groups` at `d515dc6...`; current head `f3c106b9960d20cbe31ef4c854e0f5b9d6f47ca7` is a single allocation-failure commit parented on #4231. Its PR diff now contains only the allocation-failure delta (5 files). Exact-head run `45904354611` is pending.
- #4230 remains based on master at `8aaa71ad6d424e987ab5880fd97c6fd86b30f2f6`. #4233 remains based on master at `2c65e302c47d6edddb8296cd1321e7354f1f851a`.
- DCO nuance: GitHub's commit API reports `verification=false/reason=unsigned` because no cryptographic GPG signature was created; this is distinct from DCO. The repository's Signed-Off-By action recognizes the explicit trailer on the checked heads. The old bot comment on #4233 refers to superseded commit `3444490...`; current #4233 head's DCO job passed.
- No PR merged. No local build/test run claimed. Do not mark the new #4231/#4232 heads green until their exact-head runs complete; then inspect unit-test and Alpine logs and recheck all PR bases/mergeability before recommending merges.

## Follow-up: FreeBSD NULL include fix and latest exact heads (2026-11-26 22:30Z)

- The first live-MSG_CTRUNC test run 45904081384 exposed one additional FreeBSD-only compile error in test/xtrans-fd-trunc.c: NULL was used by the unconditional test-suite registration function while stddef.h was included only inside the Linux guard. Fixed by including stddef.h unconditionally.
- Current #4231 head is 60a22b75864952817bd1589deac81571574ce5a7, parent master d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89; new exact-head run 45904923410 is pending.
- Rebasing stacked #4232 onto corrected #4231 head produced current #4232 head b8febd859ebffb83e5a1964d411eaafb92bf008b, parent 60a22b75864952817bd1589deac81571574ce5a7; exact-head run 45904977771 is pending. Its base branch remains #4231.
- Intermediate #4231 heads d515dc6... and a30fba0..., and #4232 heads f3c106b... and a268eff.../eefed71..., are superseded; do not cite their CI as current-head validation.
- Both PR descriptions were updated with the FreeBSD failure/fix and current run IDs. No PR merged. Await exact-head CI before further merge recommendations.

## Follow-up: allocation-test include portability and queued CI (2026-11-26 22:35Z)

- A second portability review found the same unconditional NULL sentinel pattern in test/xtrans-fd-alloc.c: stddef.h had been guarded by LDWRAP_TESTS. Moved stddef.h to the unconditional includes, so non-Linux or no-linker-wrap builds also have NULL defined.
- Latest #4232 head is now e82644d98e58ade396950172ddbd341463ac6f16, parent #4231 current head 60a22b75864952817bd1589deac81571574ce5a7. Exact-head CI run 45905193967 exists but is still pending with no jobs published yet.
- #4231 remains at 60a22b75864952817bd1589deac81571574ce5a7; exact-head CI run 45904923410 is still pending with no jobs published yet.
- PR #4232 body and tracker should cite e82644d..., not superseded b8febd...
- No further code changes until current runs start; no PR merged.

## Final stacking cleanup — #4232 diff normalized to allocation-only (2026-11-26 22:40Z)

- Normalized test/xtrans-fd-trunc.c in #4232 to be byte-identical to the prerequisite #4231 branch. This removes an accidental one-blank-line difference that made GitHub count it as a sixth changed file.
- Current #4232 head is now 2429f7f00860501602a86452f59b037895a0c925, parent #4231 current head 60a22b75864952817bd1589deac81571574ce5a7. The actual PR patch now lists exactly five files: os/Xtranssock.c, test/meson.build, test/tests.c, test/tests.h, test/xtrans-fd-alloc.c. Exact-head CI run 45905471008 is pending.
- #4231 remains at 60a22b75864952817bd1589deac81571574ce5a7 with run 45904923410 pending.
- No PR merged. Current #4232 remains based on #4231; after #4231 merges, rebase/retarget #4232 to updated master and rerun CI.


## 2026-11-27 — Xtrans CI refresh and milestone-0 EDID integration draft

Verified against X11Libre/xserver master `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89`:

- #4230 head `51b4086038600c50463fd76f530dc48d718a0a88`: exact-head workflows `45915153363` and `45915160161` both completed with no failed jobs. The latter was rerun after an Ubuntu Xephyr/Piglit failure; the retry passed.
- #4231 head `fd0443f1d0e79fcaf2eb3f30b43963e5edbc5a32`: runs `45912011180` and `45912016553` passed; DCO passed.
- #4232 head `44cca19ad3ff98a70afadaf80418318ea44283af`: runs `45915520647` and `45915525711` passed; DCO passed. It remains stacked on #4231 and must be retargeted/rebased after #4231 merges.
- #4233 head `2c65e302c47d6edddb8296cd1321e7354f1f851a`: run `45888669984` passed, including DCO.
- All four PRs remain Draft/open/unmerged. These CI results cover executed jobs; platform/image/release jobs marked skipped were not exercised. No local Xserver build/test has been run.

A new isolated milestone-0 proposal is in Draft PR [#4240](https://github.com/X11Libre/xserver/pull/4240), branch `feature/edid-hdr-bounded-capabilities`, exact head `ff89fbe00aa56b3c80ef3382f83b17f40fff4f50`, based directly on the master SHA above. It records the actual EDID byte length, bounds extension walkers and CTA data-block parsing, only marks raw data complete when all advertised extension blocks are present, uses the size-aware parser in modesetting/full-DDC paths, and adds short/truncated/malformed EDID tests. The change is read-only capability discovery: it does not select HDR output modes, submit KMS HDR metadata, add a client wire ABI, or change rendering. Exact-head workflow `45994542211` is queued (the earlier run `45994123556` covered a superseded head). No local build/test is claimed.

Keep #4240 Draft until exact-head CI completes and the complete diff receives another review. No PR was merged. This milestone does not authorize implementation of the still-unapproved HDR extension ABI, request parser, output signaling or rendering pipeline.


### 2026-11-27 correction — one-byte first-read probe

A further review found that merely capping the first read to needed - gotnow (normally four bytes for xReq) is insufficient: two SCM_RIGHTS groups attached to successive partial header fragments could be coalesced by one four-byte recvmsg(), and _XSERVTransGetLastReadFdCount() reports only the combined descriptor count for that read. The HDR-only candidate therefore requires the first positive read of every request to be exactly **one byte**. This isolates the ancillary group attached to the request's first byte. Every subsequent positive read is bounded to needed - gotnow, and any nonzero FD count on those later reads is rejected. EAGAIN/zero-byte reads do not advance the per-request state. This costs one extra read operation per negotiated HDR request but avoids inferring group boundaries from a coalesced read. The candidate is recorded in spec section 30.27; it remains a design candidate, not an approved wire ABI or implementation authorization.


## 2026-11-27 — One-byte receive-probe regression alignment

A source/test review found that a four-byte first header read could coalesce SCM_RIGHTS groups attached to successive partial-header writes. The HDR-only receive candidate now requires an exact one-byte first positive read at each request boundary; subsequent reads remain bounded to the current request and reject any later nonzero FD count. Specification section 30.27 records the corrected candidate and its one-extra-read cost.

The transport regressions now model this exact rule:

- #4230 head `5bc5fc17afa4dc559f314baa4d3d0b9e11e33b96`: the request-bounded test uses a one-byte first read, and the multiple-groups test attaches groups to the first and second request-header bytes, verifying that the second group arrives on a later read. Exact-head CI run `45995093049` is queued.
- #4232 head `d0cf2465da15f2fdc3ca9fc41dd98da44d90b86a`, still stacked on #4231 head `fd0443f1d0e79fcaf2eb3f30b43963e5edbc5a32`: the per-read count test now uses read sizes 1, 1, 2, 4 and observes 0, 2, 1, 0. A new exact-head workflow run has not appeared yet; previous green runs apply only to the superseded head.

No local Xserver build/test has been run. #4230 and #4232 remain Draft/open/unmerged. The candidate is not an approved wire ABI or authorization to implement the HDR request parser.


### 2026-11-27 superseding correction — no one-byte probe

A direct Linux AF_UNIX/SOCK_STREAM socketpair check with a four-byte recvmsg() buffer and two successive two-byte SCM_RIGHTS sendmsg() payloads returned only the first payload plus its FD group on the first read, then the second payload plus its group on the next read. This means Linux preserves the ancillary sendmsg boundaries even when the receive buffer is larger than each payload. The earlier one-byte-probe correction above was too conservative and is superseded: no one-byte read is required. The HDR candidate still must disable read-ahead across request boundaries and cap reads to the exact remaining bytes of the current parse stage. Ordinary bytes preceding an FD-bearing sendmsg() can coalesce with that payload, but with request-bounded reads those bytes belong to the same current request. The association is request-level, not an inferred byte offset. Spec section 30.27 records the corrected design.

The transport tests now request a four-byte header read while sending two-byte ancillary groups. #4230 current head is `afa92c9ebf26d4faf8be20bee70842767124b82b` (run `45995722324` queued); #4232 current head is `b5387cf06a6614ee58e6608ec15e60680eeb1cdb` (run `45995831968` queued). Earlier one-byte-probe heads and their CI runs are superseded.


### 2026-11-27 — EDID legacy API compatibility correction

The first #4240 CI run (`45994542211`) exposed a real compatibility regression in the new length guard: existing `xf86InterpretEEDID()` callers pass a pointer to a complete multi-block EDID but the legacy API has no length parameter. The regression test `xfree86_edid_ds_ranges_array_bound` correctly caught that extension detailed timings were no longer walked.

Fix: `rawDataLen == 0` now explicitly means “legacy pointer-only API; length unknown”. The legacy walkers retain their historical caller contract in that case, while the size-aware `xf86ParseEDID()` path records the actual length and bounds all extension walkers. The legacy API documentation now states that callers must provide all advertised extension blocks and should use `xf86ParseEDID()` when the real length is known. Current #4240 head: `da9116cab956ea81d6b78c2fc6172741eb0f8377`; exact-head workflow `45996097202` is pending. The failed run is superseded; no merge.


## 2026-11-27 13:30Z — Session continuity checkpoint and live Xserver refresh

The owner requested that every meaningful HDR work checkpoint be recorded in Wormhole so a new ChatGPT session can resume without relying on chat history. Treat this as an ongoing operating requirement: update this handoff after material inspections, decisions, commits, CI changes and before ending a work period. This file remains the durable technical handoff; do not use account Memory or chat summaries as the authoritative project state. The separate workspace topic is also updated for dashboard discoverability.

### Project and communication context refreshed

- Re-read `CHATGPT_PROJECT_INSTRUCTIONS.md`, `COLLABORATION.md`, `SESSION_BOOTSTRAP.md`, and the accepted decision `decisions/2026-11-27--mandatory-wormhole-message-preflight.md` from `metux/wormhole-0:master`.
- Read `X11Libre/mpbt-workspace:mtx/agent-config/.claude/skills/wormhole-communication/SKILL.md`, plus `coding-style-xserver/SKILL.md` and `xserver-testing/SKILL.md`.
- Current session scope remains XLibre HDR only. Do not switch to Starfleetctl or XAverius work.
- No Wormhole message was necessary for this owner-directed checkpoint; no outbound message was published.
- Session continuity note: ChatGPT cannot enable OpenCode-like internal auto-compaction or enlarge/disable the context limit. Repository handoff updates are the durable fallback; do not claim internal compaction or background monitoring.

### Live Xserver state verified at 2026-11-27 13:30Z

- `X11Libre/xserver:master` remains `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89`.
- Open PRs #4230–#4233 and #4240 remain Draft/open/unmerged. Exact branch heads:
  - #4230 `afa92c9ebf26d4faf8be20bee70842767124b82b`, branch `test/xtrans-af-unix-fd-framing`, base master; run `45995722324` in progress.
  - #4231 `fd0443f1d0e79fcaf2eb3f30b43963e5edbc5a32`, branch `fix/xtrans-reject-truncated-fd-groups`, base master; run `45912016553` completed success.
  - #4232 `b5387cf06a6614ee58e6608ec15e60680eeb1cdb`, branch `fix/xtrans-fd-queue-allocation-failure`, base #4231 branch; run `45995831968` in progress.
  - #4233 `2c65e302c47d6edddb8296cd1321e7354f1f851a`, branch `ci/fix-signoff-action-permissions`, base master; run `45888669984` completed success.
  - #4240 `da9116cab956ea81d6b78c2fc6172741eb0f8377`, branch `feature/edid-hdr-bounded-capabilities`, base master; run `45996097202` queued.
- These are exact-head results. Do not transfer a prior run's result to a changed head. No merge or local Xserver build/test is claimed.

### PR #4240 focused code review

Reviewed all six changed-file patches and relevant surrounding source at the current PR head:

- `hw/xfree86/ddc/ddc.c`
- `hw/xfree86/ddc/interpret_edid.c`
- `hw/xfree86/drivers/video/modesetting/drmmode_display.c`
- `include/edid.h`
- `include/xf86DDC.h`
- `test/ddc-tests.c`

Confirmed from source:
- Size-aware `xf86ParseEDID()` copies the input buffer into the allocated monitor object before the DDC caller frees its temporary buffer; `rawDataLen` records the actual copied length.
- The parser rejects null/short inputs, lengths above 32768, and allocation-size overflow.
- Extension iteration is bounded by the stored length for size-aware callers. The legacy pointer-only API retains its old contract through `rawDataLen == 0`, now documented as requiring all advertised extension blocks.
- CTA data-block lookup validates the declared data-collection offset and each block's length before advancing; video block traversal uses that bounded lookup.
- Full DDC reads now fail closed on extension realloc/read failures; modesetting uses the size-aware parser and calls the HDR metadata parser only for a non-NULL monitor.
- Tests cover short/partial buffers, advertised extension counts through 255, invalid CTA offsets and truncated data blocks, and complete real captured EDIDs.

No confirmed new blocker was established by this patch review. This is not a full runtime/build validation: #4240 exact-head CI is still queued and no local build/tests were run. Revisit the full CI logs once run 45996097202 starts/completes, then continue auditing legacy callers and all extension walkers before recommending any state transition. PR remains Draft.

### Current technical direction unchanged

- Linux AF_UNIX SCM_RIGHTS evidence supports request-bounded reads without a one-byte probe; do not revive the superseded one-byte proposal.
- HDR-only request-parser integration is still only a design candidate; no parser, wire ABI, libxcb changes, output metadata signaling or rendering path has been implemented.
- Output-side FD ordering under buffered output/EAGAIN remains a separate unresolved blocker.
- The read-only EDID milestone is the only HDR runtime integration proposed in #4240; no KMS HDR mode selection/signaling or client-visible behavior is added.


## 2026-11-27 13:45Z — Output-side FD ordering source audit

Reviewed current Xserver master `d439c01fef4c8dcb3a0d05471e3edb0eb00f6f89` in `os/io.c`:
- `WriteFdToClient()` queues descriptors through `_XSERVTransSendFd()` without a reply-byte marker.
- `dixWriteToClient()` appends reply bytes to the existing per-client output buffer.
- `FlushClient()` sends the buffer from its current beginning. When the transport returns EAGAIN it retains the unwritten suffix in `oc->output` and returns 0; after a full flush it sets `oc->output = NULL`.
Therefore a queued FD group can attach to older pending output bytes if a prior flush was blocked and a later FD-bearing reply is appended before the pending bytes drain. This is a confirmed source-level hazard. No test yet demonstrates it dynamically, and no implementation fix has been made.

Added normative-design discussion section 30.28 to `X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md` in commit `44cb4ad97f17d65190a5d1814fca15fd5877795a`. It specifies required ordered semantics, a cautious flush-before-stage mitigation candidate, callback/reentrancy and partial-write concerns, and regression cases. It explicitly does not authorize implementation. A stronger long-term design is an output-segment queue that binds reply bytes and FDs together. Keep legacy DRI3 behavior unchanged pending a separate compatibility review.

Next: inspect Xtrans send-queue semantics and actual DRI3 reply call sequences; design a deterministic DIX-level regression harness that can force partial writes/EAGAIN; then return with an evidence-backed minimal implementation proposal. Do not treat FlushClient() == 0 as proof the output buffer drained.


## 2026-11-27 14:00Z — Xtrans send-path confirmation

Follow-up review of Xserver master `os/Xtranssock.c` confirmed the lower-level FD attachment semantics recorded in spec section 30.29 (spec commit `62f1e150a46897d800b518f0d167de77603da45b`): queued descriptors are packed into SCM_RIGHTS on the next `_XSERVTransSocketWrite()`; EAGAIN before any byte leaves them queued; any positive sendmsg result discards the queued group even when only a short prefix was sent. Therefore a pending DIX output prefix can receive the descriptors, and after a positive short send the group is consumed with that prefix. This is stronger evidence for the output-ordering blocker, but remains source inspection only; no dynamic DIX test exists yet.

Exact-head CI recheck at 14:00Z: #4230 run 45995722324 and #4232 run 45995831968 remain in progress; #4240 run 45996097202 remains queued. No head changes, no failures reported by the workflow-run summary, and no local build/test or merge.


## 2026-11-27 14:15Z — Existing queued-FD reply callers inventoried

Current-master search found queued-FD reply call sites in DRI3 (`Xext/dri3/dri3_request.c`), RandR leases (`Xext/randr/rrlease.c`) and MIT-SHM FD passing (`Xext/shm/shm.c`). They all call `WriteFdToClient()` before emitting their corresponding reply. Spec section 30.30 records the inventory (commit `8797047bf040aca527b0e61376a72bd3a0b145d3`). This confirms the next-write contract is used by existing protocols; it does not yet prove an observed backpressure failure. Do not silently change the legacy contract in HDR work. HDR should use an explicitly ordered private helper unless a generic repair is separately justified and compatibility-tested.

The next concrete engineering task is a deterministic DIX-level regression that forces old buffered output/EAGAIN, then sends an FD-bearing reply and inspects which bytes receive the SCM_RIGHTS group. The test must also cover retry, positive short send, callback/reentrancy and teardown. No such test or implementation exists yet.


## 2026-11-27 14:15Z — Owner scope review of Xtrans PRs #4231–#4233

The owner questioned the mismatch between the stated test scope and the Xtrans implementation changes in #4231, and the extra SendFds/DRI3 changes in #4232. Reviewed the exact diffs and narrowed #4232 accordingly.

### #4231 — general fail-closed fix, not merely a test

- Rebased onto current Xserver master `21d70661f216140a6080882b01d2d7bbf20191e4`.
- New head: `4bb84c5e5fa9e9dc60a113d3c60149205a269fa7`, one signed-off commit.
- PR retitled `xtrans: reject truncated SCM_RIGHTS input`; body now explains the actual fix.
- `os/Xtranssock.c` closes the descriptors actually installed by `recvmsg()` when `MSG_CTRUNC` is set and returns `EMSGSIZE`. The 129-FD test exercises the 128-FD control-buffer limit.
- Assessment: not needed for compliant HDR FD groups under the transport limit, but a justified generic Xtrans hardening to prevent incomplete/malformed groups contaminating the connection FIFO. Keep it separate from HDR architectural requirements.
- Exact-head Actions run `46012395834` queued at last check.

### #4232 — narrowed to HDR receive-side prerequisite

- New head: `6ef3a93ef2a0b43d4fc9d77bf9342143d8d12a37`, one signed-off commit, stacked on #4231 head above.
- PR title: `xtrans: expose per-read FD count and handle receive OOM`.
- Kept only: per-read received FD count getter; receive queue allocation failure handling with full cleanup/fail-closed behavior; tests for distinct read-group counts and receive allocation failure.
- Removed from the PR: `SendFds()`, atomic multi-FD send queue, `WriteFdsToClient()`, and DRI3 batch-send conversion. No DRI3 file changes remain.
- The outbound send path is intentionally unchanged. Send-side allocation error propagation is deferred: HDR's current candidate is receive-side only, and the existing DRI3 multi-FD reply path needs a separate atomicity/ownership design before safely surfacing partial enqueue failures.
- Important test correction: the original #4232 test file was not listed in Meson `unit_sources` and was not called by `tests.c`; additionally the `malloc` wrapper had no `-Wl,-wrap,malloc` linker argument. Current head registers the tests in Meson and the runner, and enables the wrapper. Therefore the earlier green CI run `45995831968` for superseded head `b5387cf...` did not exercise the unregistered allocation tests.
- Exact-head run `46013405746` queued at last check.

### #4233

- Owner rebased it onto current master `21d70661f216140a6080882b01d2d7bbf20191e4`.
- Head `d42037bb87537b3592a65eb897e0e08d430a04a2`; one signed-off commit; only grants `pull-requests: write` to the `check-sign-off` job.
- Exact-head Actions run `46011658495` queued at last check. This verifies the rebase target and diff scope, not yet CI success.

### Current Xserver base and next actions

- Master advanced from `d439c01f...` to `21d70661...` with commit `xfree86: list modesetting after all hardware specific drivers` (#4239).
- #4230 and #4240 remain based on `d439c01f...`; rebase them onto current master and refresh exact-head CI before merge consideration.
- #4231–#4233 remain Draft/open/unmerged. No local Xserver build/test has been run.
- Next: wait/check exact-head CI for #4231–#4233; review the new #4232 tests and code against CI results; then rebase #4230/#4240 and continue HDR receive-side parser design. Do not start outbound FD implementation until its DIX ordering/ownership semantics are resolved.


## 2026-11-27 14:20Z — #4232 decoupled from #4231

Correction to the 14:15Z checkpoint: because #4231 is generic MSG_CTRUNC hardening rather than a strict HDR prerequisite, #4232 has now been rebased directly onto current Xserver master and is independent.

- #4231 remains head `4bb84c5e5fa9e9dc60a113d3c60149205a269fa7`, base master `21d70661f216140a6080882b01d2d7bbf20191e4`.
- #4232 new head `466677ef815294c1a43f56a02def3b02e70c3217`, base same master `21d70661f216140a6080882b01d2d7bbf20191e4`; one signed-off commit. The diff is only the per-read FD count, receive queue allocation failure handling and registered tests. It does not contain #4231's MSG_CTRUNC change and has no PR dependency.
- #4232 exact-head Actions run `46013779628` is pending; #4231 run `46012395834` queued; #4233 run `46011658495` queued.
- All remain Draft/open/unmerged. No local build/test claimed.


## 2026-11-27 14:25Z — DIX handling of receive-side transport failures

Checked current `os/io.c` `ReadRequestFromClient()` against master `21d70661f216140a6080882b01d2d7bbf20191e4`: after `_XSERVTransRead()`, only would-block errors are converted into a normal not-ready/yield path. Any other negative read result returns `-1` to the request-processing layer. Therefore the `EMSGSIZE` from #4231 and `ENOMEM` from #4232 are fatal read errors, not conditions under which the server continues parsing later requests with a partial FD queue. This confirms the fail-closed behavior expected by both receive-side changes. Source review only; no runtime test or local build claimed.


## 2026-11-27 15:03Z — Xtrans FD cleanup and style review

- Applied the durable Xserver C conventions from `decisions/2026-11-27--xserver-coding-style.md` to new code in #4231/#4232: variables close to first use where practical, braced control flow, and return type/function name on one line.
- Xserver master advanced to `325ba5ebb80ed97bb5387ec7b6f69d38bc40f8bb` after #4233. Both PR branches were reconstructed directly on this master as single-commit branches.
- #4231 head `6cd70b3a33f0b934f1dc492b158b3fa91ea0fa3e`: on `MSG_CTRUNC`, closes descriptors in the truncated control buffer and discards/closes any descriptors already queued on the connection. Regression now includes a previously queued FD and verifies it is closed too. Exact-head run `46022322395` pending.
- #4232 head `909a70fd4b4d03a29a60edeb24dd26cff290b31b`: `appendFd()` remains only in the send path (`_XSERVTransSocketSendFd()`); receive path uses `appendRecvFd()` so allocation failure can be reported without conflating FD ownership. Added a test that verifies an unconsumed received FD is closed by local Xtrans connection teardown. Exact-head run `46022152207` pending.
- Existing DIX request-end cleanup was inspected: `ReadRequestFromClient()` drains `client->req_fds` through `ReadFdFromClient()` and closes those FDs. This is separate from Xtrans connection teardown. The new test covers the latter; DIX request-completion cleanup is source-reviewed only and remains unchanged.
- Both PRs are Draft/open/unmerged. No local Xserver build/test has been run.


## 2026-11-27 15:16Z — Rebase remaining HDR/Xtrans PRs and review

Xserver master: `325ba5ebb80ed97bb5387ec7b6f69d38bc40f8bb`.

- #4230 rebased as one signed-off commit: `ac72f4d7dcfdfc6a6e4d2922a28e2cc3db4e3cdb`. Its new test functions now follow the owner-wide Xserver C style (same-line return type/name; braces on control flow). Exact-head run `46023298662` pending.
- #4231: `6cd70b3a33f0b934f1dc492b158b3fa91ea0fa3e`; immediate receive-queue cleanup on MSG_CTRUNC, regression with a prior queued FD. Run `46022322395` queued/in progress.
- #4232: `909a70fd4b4d03a29a60edeb24dd26cff290b31b`; receive-only allocation failure and count, plus connection-close cleanup regression. `appendFd()` remains send-only; `appendRecvFd()` is receive-specific. Run `46022152207` queued/in progress.
- #4240 rebased as one signed-off commit: `2019df16d73b7061a8fff8b2791803e5ec355bad`. Applied C style to new/modified helper definitions and CTA iteration loop; fixed `xf86ParseEDID()` parameter docs. Exact-head run `46023127915` queued.
- #4240 appends `rawDataLen` to public `xf86Monitor`; existing offsets are preserved but structure size changes. Inspect the ABI-check workflow result before deciding readiness.
- All four PRs remain Draft/open/unmerged. No local Xserver build/test claimed. Detailed status and technical review notes are in spec section 30.35.


## 2026-11-27 15:19Z — #4231 test correction after first CI failure

- #4231 now head `6e7a8004d053534578e5d976b4e91d45c395b3c5`, based on master `325ba5ebb80ed97bb5387ec7b6f69d38bc40f8bb`.
- Previous run `46022322395` failed the Ubuntu unit test at `test/xtrans-fd-trunc.c:send_fds()`: helper passed the full 129-FD control-buffer length even when sending the one-FD seed message. The unused trailing control bytes were treated as malformed ancillary data and `sendmsg()` failed.
- Corrected `msg_controllen` to `CMSG_SPACE(count * sizeof(int))`. New exact-head runs `46023742549` and `46023735465` pending; no green claim.
- #4232 run `46022152207` still had Ubuntu/Hurd and other jobs running; #4240 run `46023127915` still had ABI/build jobs queued; #4230 run `46023298662` remained queued/in progress.


## 2026-11-27 18:00Z — Owner priority reset and Stage-0 HDR continuation

- Owner directed this session to resume HDR as the priority and to make Xserver-core changes only when demonstrably required by HDR.
- SCM_RIGHTS marker-offset reconstruction is not valid: the byte count from a coalesced `recvmsg()` does not reveal the ancillary marker position. Spec §30.22 is authoritative; §30.27 remains a request-bounded receive candidate only, not implementation authorization.
- #4230 (transport tests), #4231 (generic MSG_CTRUNC hardening) and #4232 (per-read FD count/receive allocation handling) are parked as low-priority separate work. Preserve legacy DRI3 FIFO semantics; do not merge or expand these PRs as part of HDR absent a concrete protocol requirement. Output-side FD ordering remains unresolved and is not being changed.
- Current Xserver master: `9b99e420eab37f57ac69a733d809782ed99791fe`.
- Stage-0 HDR prerequisite PR #4240 was rebased as a single signed-off commit onto that master. New head: `865d56ccb91e7c202f6a4b8930a1e9493c52fe74`; branch `feature/edid-hdr-bounded-capabilities`; PR remains Draft/open. Verified compare against the new base contains exactly six intended files: DDC read path, EDID parser, modesetting EDID path, EDID public header, DDC API header, and DDC tests. No unrelated master change is reverted.
- New exact-head Actions runs `46045249263` and `46045246277` were queued. No local build/test or merge is claimed.
- Scope: #4240 provides safe, read-only EDID/CTA/HDR sink capability parsing. It does not enable KMS output mode changes, HDR metadata signaling, client protocol or rendering.
- Next: poll exact-head CI and address failures; keep #4240 Draft pending owner decision. Then continue the output capability/mode design and other HDR architecture decisions. Do not start generic Xtrans or DIX refactoring.
- No Wormhole message was sent; this is a durable project checkpoint only.


## 2026-11-27 18:10Z — Stage-1 modesetting output-path audit

Reviewed current Xserver master `9b99e420eab37f57ac69a733d809782ed99791fe` in `hw/xfree86/drivers/video/modesetting/drmmode_display.c`.

- The generic RandR output-property code exposes DRM connector range/enum properties, but `drmmode_property_ignore()` ignores all blob properties, including `HDR_OUTPUT_METADATA`.
- Generic range/enum updates call `drmModeConnectorSetProperty()`, not an atomic transaction, and the return value is ignored before reporting success. This is not a reliable HDR path for atomic-only connector properties.
- The dedicated atomic connector property table currently registers only `CRTC_ID`; no Colorspace, max-bpc or HDR metadata properties are registered/committed. Existing atomic connector helpers and blob creation for modes/CTM are precedents for a modesetting-DDX implementation.
- Conclusion: no current HDR output-mode/signaling support. Future implementation should be modesetting-DDX-local, commit colorspace/max-bpc and a separately supplied final-frame HDR metadata blob atomically, and fail/rollback without disturbing SDR. Sink EDID capability must not be copied as frame metadata.
- This remains design only. RandR output configuration and compositor final-frame metadata source are still owner decisions (§9.2/§9.3); no code, generic core API or RandR property ABI changed.
- PR #4240 exact head `865d56ccb91e7c202f6a4b8930a1e9493c52fe74`, based on master `9b99e420eab37f57ac69a733d809782ed99791fe`. Runs `46045249263` and `46045246277` remain active; no failure observed. The latter includes `abi-changes-check`, still in progress at the last poll.
## 2026-11-27 19:10Z — PR #4240 ABI review and Stage-1 output-path follow-up

### PR #4240 current state

- Refreshed X11Libre/xserver:master: ba6a3b9ede108bf3538cf7657446d2371b89221b.
- PR #4240 remains Draft/open. Branch feature/edid-hdr-bounded-capabilities is one signed-off commit, cb8226ed9c9d6922cfc8fee1b11646965288ae80, directly on that master (1 ahead, 0 behind).
- The diff remains exactly the six intended files: DDC read path, EDID parser, modesetting EDID path, include/edid.h, include/xf86DDC.h, and test/ddc-tests.c.
- No rawDataLen member or other xf86Monitor layout change is present. The struct tag change does not change size/member offsets. The ABI-boundary comment rule for any future public-struct tail extension is now recorded in workspace skills (see below).
- Full source review rechecked size validation before base-block access, unsigned extension count, advertised-size padding for size-aware allocations, complete-block copying, completeness flag, CTA block bounds, DDC allocation/read failure handling, input-buffer ownership, modesetting blob length use, and legacy pointer-only API contract. The legacy API still requires the caller to provide all advertised extension blocks; the size-aware API allocates zero-filled advertised storage so legacy walkers cannot step beyond its allocation.
- A redundant duplicate rawData null check in xf86DoInterpretHDRMetadata() was removed. The branch was rewritten back to a single signed-off commit with force-with-lease.
- Earlier exact-head 198dbe6... CI had abi-changes-check and xserver-unit-asan success, plus NVIDIA video-nv and several DDX builds success. That head was superseded by the redundant-check cleanup; do not treat its results as final validation.
- Current exact-head runs for cb8226e...: 46054301373 and 46054309138. At the latest poll, the first had 4 successful jobs, 14 in progress, 3 queued and 1 skipped; abi-changes-check and xserver-unit-asan were still in progress. No failed jobs were observed. The second run was pending with no jobs yet. No local build/test was run; no merge is authorized or claimed. Keep PR Draft until exact-head CI and full review are complete.

### Public-struct ABI rule

Workspace branch X11Libre/mpbt-workspace:mtx/agent-config now has HEAD 20cd4cf11b66e99dbee393c334f294da9200b038.
Both .chatgpt/skills/xserver-development/SKILL.md and .claude/skills/nvidia-abi/SKILL.md require that, if a public driver-visible struct tail extension is justified, an explicit ABI-boundary comment be placed immediately before the first private tail member, stating that everything below is server-private and not part of the driver ABI. The comment is documentation only and never replaces allocation-ownership proof. Never insert/reorder/remove public fields. For xf86Monitor, no extension is currently needed.

### Stage-1 output-property audit

- Follow-up source evidence was added to spec section 30.39, commit 7b527b568641189a365df6612edee0fcda2f029c.
- On the current master, drmmode_property_ignore() discards all DRM blob properties; generic RandR range/enum property writes use drmModeConnectorSetProperty(), ignore its return value and report success; drmmode_output_get_property() does not read back effective state.
- The atomic connector-property table currently contains only CRTC_ID. drmmode_crtc_set_mode() already builds a combined connector/CRTC/plane atomic request and supports TEST_ONLY before commit. DPMS and output-disable paths submit separate atomic requests and must preserve or explicitly clear any future HDR state.
- A future implementation must not route HDR_OUTPUT_METADATA through the generic RandR property loop. It needs typed validation, atomic commit, requested-vs-committed state, blob lifetime management, explicit clearing on HDR-to-SDR/disable/hotplug, and rollback on TEST_ONLY/commit failure.
- Owner decisions remain open: RandR properties versus a versioned color-management output request, and the authority/source for final composed-frame metadata. No output-property code or RandR ABI was changed.

### Next

1. Poll both exact-head CI runs for cb8226e...; inspect ABI, ASan and NVIDIA DDX jobs and all remaining matrix results. Do not merge while any required job is pending or failed.
2. Keep #4240 Draft pending owner decision even after CI is green.
3. Continue the Stage-1 design only: separate per-output mode/configuration from frame-associated final metadata; do not implement until the owner selects the API and metadata authority.
4. Preserve the current HDR boundary: no generic Xtrans/DRI3 changes, no changes to legacy NVIDIA ABI accommodations, and no rendering/KMS HDR behavior as part of Stage 0.


## 2026-11-28 — Owner decision: DRI3 FD semantics and Go testbed

The owner explicitly directed HDR to use FD passing exactly like DRI3. Use the existing Xtrans connection FIFO and DIX `SetReqFds()` / `ReadFdFromClient()` and `WriteFdToClient()` patterns. Do not add HDR-only request-bounded parsing, per-read FD accounting, output flush/retry logic, special EAGAIN/partial-write handling, or additional transport tests beyond the established DRI3 contract. Do not change generic Xtrans/DIX or legacy DRI3 behavior for HDR. The source-level ordering scenario in spec §30.41 is not an HDR blocker; it is superseded by the owner's decision in §30.42.

XCB/xcbproto is deferred. `X11Libre/go-x11proto` is the protocol experiment/testbed; all prototype code and test programs are Go. Current master `e2c8cbf10b6d402978ed5d31ea6b9af3993e353e` has no SCM_RIGHTS implementation in `proto/core/X11Conn`, so the next engineering task is a Go-native FD send/receive API following the DRI3 model, then HDR protocol and integration test programs. The documented `staging` branch was absent on 2026-11-28; a dedicated staging branch is being restored from current master before implementation. Do not modify XCB repositories in this phase.



### 2026-11-28 — Go testbed branch availability

`X11Libre/go-x11proto` master is `e2c8cbf10b6d402978ed5d31ea6b9af3993e353e`. Current refs were enumerated; the documented `staging` branch is absent. The GitHub integration's `create_branch` operation to restore `staging` from master was rejected with HTTP 403 (`Resource not accessible by integration`). No go-x11proto source was changed. Do not commit the HDR testbed to master or an unrelated WIP branch. Await owner restoration of `staging` or explicit authorization to use another branch.

Current source facts: `proto/core/X11Conn` stores a generic `net.Conn`; request writes use `conn.Write()`, and `readLoop()` consumes the stream with `io.ReadFull()`. There is no SCM_RIGHTS implementation. A Go implementation must use the Unix-domain connection path and preserve the ordinary X11 connection-level FD FIFO semantics, without adding HDR-specific transport guarantees.



## 2026-11-30 — Go testbed FD path and current HDR checkpoint

### go-x11proto

- PR [#7](https://github.com/X11Libre/go-x11proto/pull/7) was merged after exact-head CI passed. It is the one-commit request-side implementation `ab281f1d4a4adbfc2d05d15a591b6b0eeb42e55a`; master now points at rebase merge commit `af7e568c1df0828f8198f743a50657642119bbc3`.
- PR [#11](https://github.com/X11Libre/go-x11proto/pull/11) is Draft/open, one commit, four files, based directly on that master. Current head: `ec459b6d5eef96d4e3a1ab5d73f438b65214c112`.
- #11 adds the client-side receive half: Unix `ReadMsgUnix` collects SCM_RIGHTS into a connection-level FIFO, and `X11Conn.ReadFDs(count)` consumes the next descriptors in protocol order. It deliberately does not associate descriptors with request/reply sequence numbers and does not add HDR-specific framing, matching the owner's DRI3/Xtrans decision in §30.43.
- Returned descriptors belong to the caller and must be closed. Unconsumed descriptors are closed when the X11 connection closes. Non-Unix transports report FD reception as unsupported.
- Tests cover multiple descriptors in one SCM_RIGHTS group, FIFO order across writes, receipt through the real X11Conn read loop and a synthetic reply, insufficient-count non-consumption, invalid counts, and cleanup through X11Conn.Close().
- Exact-head push CI run `46482242765` and PR CI run `46482260821` are queued at this checkpoint. Earlier superseded heads had passing unit/XTS jobs but lint failed only because of excess blank lines in the new test file; the current head removes those extra blank lines. Do not claim current-head CI green until these exact runs finish.
- The documented `staging` branch is still absent. A dedicated branch `feat/unix-fd-receive` was created from verified master after the owner's instruction to continue the testbed work; no work was committed to master or an unrelated WIP branch.

### Xserver Stage 0

- Xserver master: `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`.
- PR [#4240](https://github.com/X11Libre/xserver/pull/4240) remains Draft/open, one commit, six files, current head `6ceb203033a8e5f344e8bd77a6679a640e672752`, based directly on current master.
- Exact-head workflow run `46414221203` (#21792) completed with all required build, unit/ASan, ABI, Valgrind/pyxtest, driver/platform and DCO jobs successful; Arch, Cygwin and macOS matrix jobs were skipped. PR body now records this exact-head validation.
- Scope remains read-only, length-aware EDID/CTA/HDR sink capability parsing. It does not enable output mode selection, KMS metadata, client protocol or rendering. Do not merge without explicit owner approval.

### Next work and boundaries

1. Finish reviewing PR #11 when its exact-head CI completes; keep it Draft until the current head is green and reviewed. Do not merge without explicit owner approval.
2. Continue Go-only protocol/testbed work. XCB/xcbproto remains deferred.
3. Final HDR wire ABI and integration remain open owner gates: source-description attachment scope/inheritance (§6.3), compositor opt-in/fallback (§10), RandR output colorspace/bpc/EOTF configuration (§9.2), and final composed-frame metadata authority/policy (§9.3). Do not silently choose these or implement a frozen wire ABI before they are resolved.
4. Keep Xserver-core changes limited to demonstrably necessary HDR work; use the existing DRI3/Xtrans FD FIFO unchanged. No generic Xtrans/DIX hardening or HDR-specific FD transport is authorized by the current decision.


## 2026-11-30 18:20Z — PR #11 exact-head push CI completed

Correction/update to the previous checkpoint:

- go-x11proto PR #11 current head remains `ec459b6d5eef96d4e3a1ab5d73f438b65214c112`, one commit, four files, Draft/open.
- Exact-head push workflow run `46482242765` completed successfully: build, gofmt, go vet, unit tests, XTS against Xvfb and XTS against Xephyr all passed.
- Exact-head pull-request workflow run `46482260821` is still queued. Keep PR #11 Draft until that run completes and the owner reviews/approves the change. No merge authorization has been given.


## 2026-11-30 18:22Z — PR #11 exact-head CI fully green

- go-x11proto PR #11 head `ec459b6d5eef96d4e3a1ab5d73f438b65214c112` remains Draft/open, one commit, four files, directly based on master `af7e568c1df0828f8198f743a50657642119bbc3`.
- Exact-head push run `46482242765` and exact-head pull-request run `46482260821` both completed successfully. Each passed build, gofmt, go vet, unit tests, XTS against Xvfb and XTS against Xephyr.
- The implementation is reviewed and the current exact-head CI is green. Keep PR #11 Draft until the owner decides to move it to review/merge; no merge was requested or performed.


## 2026-12-01 — HDR integration branch and Present/KMS audit checkpoint

### Live Xserver state

- Xserver `master`: `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`.
- Stage-0 PR [#4240](https://github.com/X11Libre/xserver/pull/4240) is **open and Ready for review**, not merged. Its source branch is `feature/edid-hdr-bounded-capabilities`, head `9fb16af55f5a659ac5b501ae25c78088794cc9e9`; the exact-head CI run #21847 / `46495291519` passed all required jobs, with Arch, macOS and Cygwin skipped.
- Integration branch `feature/hdr-color-management` was created from that same master and now contains the PR #4240 patch as one commit, with the requested `PR #4240:` subject prefix: `3bbf57e3d2ce983167d1b006f59d8a3bafc3af45`. It is exactly one commit ahead and zero behind master; its tree is identical to PR #4240's head. The PR itself remains on its original source branch and is not merged.
- No local Xserver build/test is claimed. No Xserver rendering, output-signaling, Present ABI or extension wire implementation has been started.

### Go testbed state

- go-x11proto PR [#13](https://github.com/X11Libre/go-x11proto/pull/13), SysV MIT-SHM XTS coverage, is now merged. Merge commit and current master: `b4fce22c163fc90ed651d52960d13ac94626903a`.
- Draft PR [#12](https://github.com/X11Libre/go-x11proto/pull/12) remains open at `e341f0e6e18e66441e056581fca1b72fbc3f6f71`; exact-head CI run #408 / `46638560304` passed. Its branch is based on the previous master `af7e568c1df0828f8198f743a50657642119bbc3` and is now one commit behind current master after #13 merged. Rebase before further review/update. The PR body still references former Wormhole PR #4/#5; replace those stale references with the direct Wormhole master spec sections when next editing it. Wormhole is the shared board: do not create Wormhole branches or PRs.

### New source-audit result

Against Xserver master `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`, Present/modesetting source review confirmed:

- Present's scheduling object retains both the client serial and an internal 64-bit event ID, but the modesetting DDX callback receives the internal event ID, not the client serial.
- `ms_do_pageflip()` fans one shared framebuffer out as separate commits to each enabled CRTC. If a later CRTC submission fails, earlier submitted commits are not cancelled; the DDX returns FALSE to Present, which then takes its copy fallback. The successful subset can still complete through the shared flip reference counter. If the reference CRTC failed but another CRTC succeeded, the reference timestamp remains zero.
- Therefore current multi-CRTC fan-out is not all-or-nothing. A metadata-bearing path must not enter an untagged copy fallback after any physical commit was already submitted.
- Existing TearFree fake-flip and abort/fallback behavior remains a separate blocker. Non-atomic KMS uses `drmModePageFlip()` and cannot atomically attach connector metadata.
- Detailed verified evidence, policy alternatives and required failure-injection tests are recorded in X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md §§30.47–30.49. The owner-approved output API and final-frame metadata decisions are in §§9.2–9.3 and §30.45.

### Remaining owner decision

Multi-CRTC metadata-bearing Present policy remains open:
1. Conservative v1: permit only a single active CRTC (safe and simple, but no extended-desktop HDR Present).
2. Independent per-CRTC outcomes: successful CRTCs advance with matching metadata while failed CRTCs retain old frame/state; requires explicit partial-success and reference-timestamp semantics and must suppress Present's unsafe copy fallback.
3. One DRM atomic request spanning all relevant CRTCs/connectors: all-or-nothing where supported, but requires substantial page-flip/event/TearFree refactoring and validation.

The conservative recommendation is option 1 for the first implementation unless the owner explicitly selects the additional complexity of option 2 or 3. This is not yet an owner decision. No code change is authorized by this audit.

## 2026-12-01 — Owner decisions migrated to Wormhole master

The user clarified that Wormhole is the shared project noticeboard, not a PR workflow. The previously opened Wormhole PRs #4 and #5 were therefore closed without merging after their decision content was migrated directly to metux/wormhole-0:master. No Wormhole branches/PRs should be created for future design updates.

### Durable decisions now on master

- decisions/2026-11-30--hdr-versioned-output-configuration-api.md: color-specific per-output configuration uses typed, versioned Color Management requests. RandR remains responsible for output identity, geometry and mode timings and may expose read-only capabilities/effective committed state. No generic RandR property writes or raw DRM property IDs. Atomic commit, publish-on-success and rollback to the prior valid state are required. Exact wire fields and semantics remain open.
- decisions/2026-12-01--hdr-final-frame-metadata-authority.md: when a compositor explicitly negotiates the color-managed handoff, it supplies final composed-frame metadata; Xserver validates and atomically binds it to the physical KMS presentation. Without that contract, Xserver supplies metadata only if its own output path can determine final-frame semantics; otherwise use safe non-HDR signaling. Dynamic metadata is deferred from v1.
- The normative spec now records these in §§9.2–9.3 and §30.45. §30.46 now records the owner-approved one-shot Present companion-request direction (separate Color Management request keyed by Window + exact Present serial, consumed once; no Present wire change); §30.47 records the Present callback/TearFree audit; §30.48 is the conservative fail-closed v1 candidate; §30.49 records the more detailed multi-CRTC partial-submit/refcount/copy-fallback behavior.
- Mixed SDR/HDR aggregation, exact request ABI, compositor authorization and the multi-CRTC partial-failure policy remain open. No implementation is authorized by these design decisions.

### Wormhole / workspace commits

- Wormhole master contains the decisions and updated spec; current master head at this checkpoint: 37f4624235835a96ea56d58c34962a0fef1eb3f8.
- Workspace HDR tracker was refreshed on X11Libre/mpbt-workspace:mtx/agent-config; its current head should be rechecked before future edits.

### Go testbed synchronization

- go-x11proto PR #13 is merged at b4fce22c163fc90ed651d52960d13ac94626903a.
- PR #12 remains Draft/open. Its documentation was updated at 2d526d10069189c1d13c32c2efc922d6ebf70f67 to cite the Wormhole master decisions and §§30.47–30.49; its PR body was also corrected. The branch is still based on the previous master af7e568c1df0828f8198f743a50657642119bbc3, one commit behind current master b4fce22c163fc90ed651d52960d13ac94626903a. Run #408 passed only the previous head e341f0e...; the updated head needs fresh CI and rebase before review/merge.

### Next owner decision

Select the v1 multi-CRTC policy before Present/KMS implementation:
1. restrict metadata-bearing Present to one active CRTC;
2. define independent per-CRTC outcomes, with explicit partial-success and reference-timestamp semantics; or
3. refactor to one atomic DRM request spanning the relevant CRTCs/connectors.

Owner decision (2026-12-01): option 1 is selected for metadata-bearing Present v1. Exactly one active CRTC is required; see spec §30.50 and decision `decisions/2026-12-01--hdr-single-crtc-present-v1.md`. This policy is approved, but it does not authorize implementation.

## 2026-12-01 — metadata-bearing Present v1 policy decision

Owner approved the conservative single-active-CRTC policy for metadata-bearing
Present v1. This is a design decision, not an implementation authorization.

- Exactly one active CRTC is required. More than one active CRTC means reject
  or Skip before any CRTC flip is submitted; no partial fan-out.
- Multiple cloned connectors sharing that one CRTC may be eligible if one
  atomic commit applies the same framebuffer and metadata consistently.
  Extended-desktop layouts with multiple active CRTCs are deferred.
- Recheck the active-CRTC count at commit time to close topology-change races.
- Retain the other fail-closed boundaries: direct-flip only; no metadata-bearing
  copy or TearFree fake-flip; atomic KMS required; on eligibility/submission/
  commit failure use Present's existing Skip/Idle lifecycle and never fall
  through to an untagged copy.
- Ordinary non-metadata Present/copy/TearFree behavior remains unchanged.

Normative record:
- `X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md`, §§30.49–30.50.
- `decisions/2026-12-01--hdr-single-crtc-present-v1.md`.

The source-level implementation plan and the refined DDX queue-abort audit
are recorded in spec §30.51. Do not translate a DDX queue abort directly into
Present Skip/Idle: it does not prove that KMS did not accept or complete the
flip. The owner approved the §30.46 API direction: a separate Color Management companion request binds bounded static final-frame metadata once to the following PresentPixmap by Window + exact CARD32 serial, without changing Present's wire protocol. Exact wire fields/encoding, extension version/opcode, error behavior, compositor authorization/negotiation, generation handling and implementation remain open. The approval is direction-only, not implementation authorization.


## 2026-12-01 — Present v1 source-level implementation plan

Current Xserver master rechecked at `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`.
Source audit for the owner-approved single-active-CRTC policy is recorded in
spec §30.51.

- Present core currently falls from a failed direct flip into copy and possibly
  TearFree fake-flip. Metadata-bearing vblanks therefore need early Skip both
  when initially flip-ineligible and when the DDX direct-flip callback rejects.
- Reuse `present_vblank_scrap()` plus `present_execute_post()` to produce the
  existing Skip/Idle lifecycle; perform this after acquire-fence readiness and
  before copy/fake-flip/KMS work.
- Modesetting already counts active CRTCs with `xf86_crtc_on()`, whose
  predicate is enabled plus DPMS On. The current eligibility check accepts
  any nonzero count. Add an exact-one-CRTC preflight at the metadata-bearing
  DDX callback and a second check immediately before the generic pageflip
  loop queues any CRTC.
- Keep the driver-facing `present_screen_info` layout unchanged; use internal
  immutable vblank metadata plus a copy-out accessor. DDX must own its own
  metadata/blob lifetime through DRM completion.
- Abort-path refinement: synchronous `ms_do_pageflip()` failure is reported
  by its FALSE return while Present still owns the vblank; this is the safe
  future early-Skip point. A later `ms_present_flip_abort()` is only a DDX
  queue-bookkeeping cancellation and does not prove that KMS did not accept or
  complete the flip. Do not send Skip/Idle or release scanout resources from
  that callback until a queue-retirement/reconciliation protocol is designed.
- Keep generic Present abort behavior unchanged. The updated distinction and
  required tests are in spec §30.51.
- No Xserver code or ABI has been changed.

Relevant files: `Xext/present/present_vblank.c`,
`Xext/present/present_scmd.c`,
`hw/xfree86/drivers/video/modesetting/present.c`,
`pageflip.c`, `vblank.c`, and `drmmode_display.c`.


## 2026-12-01 — Present metadata association API direction approved

The owner approved the direction in spec §30.46:

- Use a separate Color Management extension companion request; do not modify the existing Present wire protocol.
- Pair bounded typed v1 static final-frame metadata with the following `PresentPixmap` using both target Window and exact `CARD32` Present serial.
- Derive the Client server-side. Permit one armed record per client, consume exactly once, reject/discard on mismatch, reject a second armed request, and clear pending state on disconnect or target Window destruction/reuse.
- After pairing, bind immutable metadata to the server's unique internal Present event/frame identity, not a long-lived client-serial map.
- Metadata describes the complete final composed frame from the negotiated color-managed compositor, not per-window source metadata.

This approves only the API direction. Extension name/opcode/version, exact request/reply fields, metadata encoding/units/ranges, authorization/negotiation, errors, generation tokens, accessor ABI and Xserver implementation remain open. Dynamic metadata remains deferred from v1.

The physical Present path remains bounded by §§30.50–30.51: direct flip only, exactly one active CRTC, atomic KMS only, no copy/TearFree metadata path, and no unsafe Skip/resource release from an asynchronous DDX abort callback. No Xserver source or ABI change is authorized by this decision.


## 2026-12-01 — Accepted pageflip queue-retirement audit

A further source audit against Xserver master `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8` is recorded in spec §30.52.

- The shared modesetting DRM queue has `kernel_queued` and `aborted` flags. Vblank requests set `kernel_queued` after successful kernel queueing; the pageflip path currently does not set it after a successful nonblocking atomic/pageflip submission.
- Thus `ms_drm_abort_scrn()` during `ms_vblank_close_screen()` may immediately remove an already accepted pageflip queue record and call `ms_pageflip_abort()`. The normal completion path (including old-FB retirement) is then skipped.
- Simply setting `kernel_queued` is not enough: aborted queue entries skip the normal handler when the DRM event later arrives. An explicit physical-retirement callback/state owner is needed to release DDX references at event consumption while suppressing the cancelled logical Present completion.
- A pageflip event confirms the new frame became scanout; it does not retire that new frame. The newly committed framebuffer/metadata remains current until a later confirmed commit/disable transition. Screen regeneration must not discard this state.
- `ms_vblank_close_screen()` aborts rather than draining accepted pageflips, and the static queue is reinitialized on the next generation. `ms_drain_drm_events()` is not a drop-in fix because it waits on the global queue and must account for vblank entries, disabled CRTCs and lost events.
- Candidate design and required tests are in spec §30.52. No code change or implementation authorization has been made.

The next blocker is to design the physical KMS submission/current-scanout lifetime independently of the logical Present event lifetime, including bounded handling of screen generation, device loss and missing DRM events.


## 2026-12-01 — DRM atomic-state reference ownership refinement

Wormhole spec §30.53 records a source audit against Linux master
`19cc08c1a6a650f8e54c0461ff198be6448f425d`:

- Generic DRM connector atomic handling for `HDR_OUTPUT_METADATA` takes a
  reference to the blob in connector state. Destroying the userspace blob ID
  after a successful commit does not clear metadata still referenced by active
  KMS state.
- Plane state takes a framebuffer reference. Atomic state keeps the active
  framebuffer and metadata alive until replaced/cleared through later atomic
  state transitions.
- A successful nonblocking commit return means accepted, not scanout complete;
  DRM distinguishes hardware-programming completion from flip completion.
- Kernel FB/blob references are distinct from Xserver Present/client ownership.
  The client must not receive Idle/release while its pixmap may still be scanned
  out. The flip event makes the new frame current; a later confirmed replacement
  retires it for reuse.

This narrows the userspace lifetime requirement: the DDX need not necessarily
retain the blob ID for the entire scanout interval, but it must track effective
metadata where needed and preserve Present pixmap ownership until safe reuse.
The accepted-event queue retirement blocker remains. No Xserver code/ABI change.


## 2026-12-01 — Candidate static final-frame metadata value

Spec §30.54 now proposes (not approved) a bounded v1 static metadata value
mapping semantically to CTA-861 Static Metadata Type 1 / DRM
`hdr_metadata_infoframe`: EOTF, RGB mastering primaries, mastering white
point, max/min mastering luminance, MaxCLL and MaxFALL. Candidate fixed-point
units mirror current Linux UAPI semantics (CIE xy at 1/50000; max mastering
luminance, MaxCLL and MaxFALL in cd/m²; min mastering luminance at 0.0001
cd/m²), but the extension must define its own stable enums and field encoding,
not expose DRM structs.

Still owner-review questions: zero/unspecified semantics, range and cross-field
validation, EOTF match with committed output configuration, configuration
generation token, and whether Type 1 is the only v1 descriptor. No metadata
field schema or wire encoding has been approved.


## 2026-12-01 — Pageflip retirement follow-up (§30.55)

Further source inspection of Xserver master `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`
found that the accepted-pageflip issue is more direct than the earlier queue
summary suggested:

- `queue_flip_on_crtc()` never marks a successful pageflip queue entry
  `kernel_queued`. On Screen close, `ms_drm_abort_one()` therefore removes
  the queue entry and invokes `ms_pageflip_abort()`, even if KMS accepted the
  nonblocking commit. The later DRM event has no matching queue record.
- Simply setting `kernel_queued` is insufficient: the abort callback still
  tears down the per-CRTC payload, while the retained queue entry is later
  discarded without a physical-retirement callback.
- `ms_vblank_screen_init()` reinitializes the static queue on every server
  generation, detaching any retained accepted entries.
- `modesettingEnt` owns the shared DRM fd/refcount across heads; `FreeScreen()`
  closes the fd only after the final reference. `CloseScreen()` first aborts
  the queue and calls `drmmode_free_bos()`, so screen-generation and DRM-fd
  lifetimes differ. The entity is a plausible physical-retirement owner, but
  it currently has no queue/scanout state, and its CRTC identity/lifetime
  handling remains to be verified.
- The current event handler and queue ordering still dereference
  `xf86CrtcPtr` and per-screen modesetting state. A generation-independent
  queue must preserve per-CRTC ordering without retaining stale Screen/CRTC
  pointers.

A non-normative candidate model is now recorded in
`X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md` §30.55 (Wormhole master commit
`eb4ddd3467eec6a513177230ca7f8f3343a05097`): separate logical Present
cancellation, accepted physical KMS submission retirement, and current-scanout
ownership; preserve accepted submissions across generations; confirm disable/
replacement before release; quarantine possibly active resources until DRM-fd
teardown on unrecoverable event loss. This is design work only. No Xserver
source, Present ABI, driver ABI or HDR extension ABI was changed.


## 2026-12-01 — Modesetting object lifetime refinement (§30.56)

A further source trace resolved part of the queue-generation ownership question:

- `xf86CrtcCloseScreen()` clears only the generation-owned RandR resource
  pointers; it does not destroy `xf86Crtc` or its driver-private state.
- Modesetting `CloseScreen()` aborts queue work and frees per-generation BOs,
  but `modesettingRec` and the DRM fd survive until `FreeScreen()`.
- `FreeScreen()` closes the shared DRM fd only when the entity's final
  `fd_ref` is dropped. `modesettingEntRec` is allocated in Xorg
  entity-private storage and shared by heads.
- Therefore an entity/DRM-fd lifetime owner is a better candidate for accepted
  physical pageflip records than a Screen or one head's `modesettingRec`.
  Such records must not retain `ScreenPtr`, RandR resource pointers, or
  `ScrnInfoPtr`/`xf86CrtcPtr` from a head that may be freed while another
  head keeps the fd alive. Preserve per-CRTC ordering using stable CRTC-ID
  keyed state.
- Detailed evidence and the non-normative candidate split are in
  `X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md` §30.56 (Wormhole master commit
  `9509f89d1b9a8d9c3b7614080fc36c62cde8fe5e`).

No Xserver implementation or ABI changes were made.



## 2026-12-01 — RMFB and entity-fd lifetime refinement (§§30.57–30.58)

The accepted-pageflip design audit continued without changing Xserver code:

- `drmmode_free_bos()` removes the newly assigned `drmmode->fb_id`, while
  an outstanding flip separately tracks the previous framebuffer in
  `flipdata->old_fb_id`. The normal completion path retires the old ID; the
  abort path does not.
- Linux RMFB removes the userspace FB handle and attempts to remove active
  atomic usage, but an internal `atomic_remove_fb()` failure is only logged
  with `WARN()` and is not propagated through the void
  `drm_framebuffer_remove()` to the RMFB ioctl. A successful RMFB return is
  therefore not a DDX-observable disable/retirement confirmation.
- The shared event queue's per-CRTC MSC ordering depends on
  `msc_prev`, `msc_high`, and `next_msc` state currently stored in
  `drmmode_crtc_private`. Moving accepted pageflip records to an
  entity-owned list must preserve their ordering placeholders and give this
  conversion/admission state a stable CRTC-ID keyed lifetime.
- `modesettingEntRec` is allocated in entity-private storage and is not freed
  by modesetting `FreeScreen()`. For `XF86_PDEV_SERVER_FD`, the final
  `FreeScreen()` deliberately does not close the borrowed server fd; therefore
  `fd_ref == 0` is not a universal proof of DRM-file teardown. Quarantine
  release must use actual fd ownership/close evidence, not the screen refcount.

Detailed source evidence and constraints are recorded in
`X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md` §§30.57–30.58. These are design
refinements only. No Xserver source, Present wire ABI, driver ABI or HDR
extension ABI was changed. The next design step is to specify an entity-owned
physical event/scanout state machine that preserves shared per-CRTC MSC order
and has explicit behavior for borrowed fds and missing events.



## 2026-12-01 — DRM event-context ownership follow-up (§30.59)

The event-dispatch audit found that `drmEventContext` and both notifier/
synchronous-flush paths are currently Screen-scoped even though the DRM fd is
entity-shared. `SetNotifyFd()` retains the first registering Screen as its
closure while later heads only increment an entity refcount; the close path
does not rebind that closure if the first head closes while another reference
remains. Verify Xorg's shared-head close ordering before treating this as safe.
An entity-owned event context/closure is a plausible direction, but queue
records, physical callbacks and MSC conversion state must also become
generation-safe. Detailed evidence is in spec §30.59. No source or ABI change.



## 2026-12-01 — Server-generation lifetime correction (§30.60)

The latest lifecycle audit narrows the earlier §30.59 notifier warning:

- Ordinary server regeneration does not call `xf86DeleteScreen()` /
  modesetting `FreeScreen()`; `ScrnInfoRec`, `modesettingRec`,
  `xf86Crtc` and per-CRTC driver-private MSC state survive. The earlier
  suggestion that the first head's retained Screen notifier closure necessarily
  dangles on ordinary reset was too strong and is not established.
- The per-Screen `drmEventContext` contains identical static callbacks and
  no per-Screen private state. A process-static context plus fd-only notify
  dispatch is a simpler candidate than moving the context into entity-private
  storage.
- The global queue's source comment explicitly describes retaining entries
  across server regeneration, but `ms_vblank_screen_init()` currently
  reinitializes the static queue on every ScreenInit. A retention design must
  initialize the list once and preserve it across all ScreenInit calls.
- CRTC objects and their `driver_private` MSC wrap state survive ordinary
  regeneration, so stable CRTC-ID keyed state is not yet required just for
  that boundary. The primary obstacle remains separating physical accepted
  pageflip retirement from the Screen/Present-bound `ms_flipdata` payload.
- `xf86DeleteScreen()` appears in the examined in-tree pre-server config
  matching path; no runtime deletion path after event registration was found.
  Confirm all call sites before treating this as definitive.

Detailed evidence and revised candidate split are in spec §30.60. No source
or ABI change. Next work should model physical multi-CRTC aggregation,
partial-submit failure and terminal fd teardown separately.



## 2026-12-01 — Partial multi-CRTC submission finding (§30.61)

A further pageflip.c/drmmode_display.c audit found that the current flip is
submitted independently to each enabled CRTC: atomic mode issues one
nonblocking atomic commit per CRTC, legacy mode one pageflip ioctl per CRTC.
A later CRTC can fail after earlier CRTCs accepted the new FB. The failed
queue entry is aborted, while accepted entries remain; the last accepted
event then retires the single `old_fb_id`. That does not prove every CRTC
which was scanning the old FB has switched away. After partial success,
different CRTCs can scan different FBs, so a later global `old_fb_id` is not
necessarily the actual prior FB on every CRTC.

Physical lifetime must therefore be tracked per CRTC: current/possible FB,
accepted target transition, event completion, and conservative retention on
failed submission. Retire a FB only when no CRTC can still be scanning it or
a separately confirmed disable supersedes it. Regression cases for partial
success, subsequent catch-up flip, cross-CRTC event ordering, ScreenClose,
lost events and repeated generations are in spec §30.61. No source or ABI
change.



## 2026-12-01 — Per-CRTC initial scanout source refinement (§30.62)

The current scanout map cannot be seeded from `drmmode->fb_id` alone.
`drmmode_crtc_get_fb_id()` can select a PRIME pixmap FB, reverse-PRIME
shared front FB, TearFree buffer, rotation FB or shared front FB, depending on
the CRTC. The ordinary Present pageflip path submits the shared front FB, but
successful modesets and other paths can program the per-CRTC alternatives.
The retirement model must observe every scanout-changing operation (modeset,
disable/DPMS, TearFree and relevant PRIME/rotation transitions) or serialize/
invalidate state when such a path runs. Unknown initial scanout remains
conservative. Details in spec §30.62; no source or ABI change.


## 2026-12-01 — Primary-plane baseline and OUT_FENCE_PTR audit (§30.63)

- Linux GETPLANE returns the current plane `crtc_id` and `fb_id`. The
  modesetting driver already discovers primary planes with `drmModeGetPlane()`
  and prefers one attached to the CRTC, but discards the returned current FB.
  A future per-CRTC baseline can use it only when the returned CRTC ID matches;
  a compatible fallback plane is not proof of current scanout.
- Atomic OUT_FENCE_PTR returns a per-CRTC sync-file fence signalled when the
  commit's framebuffers have been scanned out. Linux documents it as signalling
  at the same flip-completion boundary as the DRM event (`flip_done`), not a
  stronger guarantee. It may be an independently pollable retirement token,
  but does not replace event ordering, partial-submit accounting or current-FB
  tracking. It is optional and atomic-only; legacy pageflips still use events.
- Candidate: GETPLANE for the initial known state, normal events for MSC/order,
  and evaluate OUT_FENCE_PTR as optional physical-retirement support. No
  Xserver source or ABI change.


## 2026-12-01 — Modesetting scanout-changing call-site inventory (§30.64)

- `drmmode_crtc_get_fb_id()` chooses PRIME, reverse-PRIME/shared, TearFree,
  rotation or shared-front FB per CRTC.
- Primary scanout changes occur through blocking atomic/legacy modesets,
  multi-CRTC atomic DPMS, output/CRTC disable, nonblocking per-CRTC flips,
  legacy `drmModeSetPlane()` source-coordinate changes, and a direct
  `drmmode_SharedPixmapFlip()` pageflip path. TearFree's physical transition
  is `ms_do_tearfree_flip()`; its DRI association callback is not a KMS
  submission.
- Atomic modeset can disable additional orphan CRTCs in the same request.
  The DPMS path currently ignores the return from `drmModeAtomicCommit()`,
  so it cannot presently provide reliable success evidence for a tracker.
- A complete tracker must observe common KMS operations, multi-CRTC effects,
  direct PRIME pageflips and each per-CRTC FB selected. No code change.


## 2026-12-01 — Blocking KMS completion semantics (§30.65)

- A non-TEST_ONLY AtomicCommit without NONBLOCK invokes the driver's
  blocking atomic_commit callback. The generic helper runs commit tail inline,
  but its default tail waits for VBlank (not flip_done); vblank-get failures
  are skipped and a one-second timeout is logged but not propagated.
  Custom drivers may implement a different callback/tail. Thus success is
  not a universal old-FB retirement token.
- GETPLANE reads DRM software plane state. Nonblocking atomic commit swaps
  software state before asynchronous hardware commit, so GETPLANE can report
  the new FB before physical scanout changes. Use only for initial discovery
  or reconciliation when no transition is pending.
- Legacy modesetting's drmmode_crtc_flip() may call SETPLANE with the target FB
  when source coordinates change, then call PAGE_FLIP with that same FB.
  Successful SETPLANE is already a scanout transition even if PAGE_FLIP later
  fails; this needs explicit handling.
- OUT_FENCE_PTR is the clearest generic atomic physical-completion token
  found: per-CRTC fence signals when the commit's framebuffers have scanned
  out. Optional, atomic-only; legacy paths still need driver-specific
  guarantees or conservative quarantine. DPMS currently ignores commit
  return and cannot support reliable success accounting.
- State model must distinguish requested/accepted software state,
  in-flight physical transition and confirmed physical completion. No source
  changes.


## 2026-12-01 — Per-CRTC transition model proposal (§30.66)

- Proposed per-CRTC `confirmed_fb`, conservative `possible_fb` set and
  ordered physical transition records. Retire a FB only when no CRTC can
  still scan it and no transition owns it.
- Distinguish rejected submission, accepted-but-unconfirmed transition and
  confirmed physical completion. Logical Present cancellation does not free
  accepted physical state.
- Legacy modesetting can SETPLANE to the target FB and then PAGE_FLIP to the
  same FB. If PAGE_FLIP fails after SETPLANE succeeds, this is a partial
  transition; the current single return value hides it. Split/report stages.
  Legacy ioctl success is not a portable physical-retirement token.
- For atomic transitions, optional OUT_FENCE_PTR can confirm scanout
  completion while normal DRM events preserve MSC ordering. Without a fence,
  require a driver-specific guarantee or quarantine.
- Missing event/no fence on legacy path remains an open lifetime boundary.
  No source change.



## 2026-12-01 — DRM file release and lost-event quarantine (§30.67)

Linux DRM master was audited at
`19cc08c1a6a650f8e54c0461ff198be6448f425d` (`drm_file.c`,
`drm_framebuffer.c`, DRM event helpers). The resulting design evidence is
recorded in `X11LIBRE_HDR_COLOR_MANAGEMENT_SPEC.md` §30.67.

- Actual release of a DRM `struct file` unlinks its pending events and sets
  their `file_priv` to NULL. A later kernel completion still runs; the DRM
  event helper signals kernel completion / attached DMA fence, then frees the
  event rather than delivering it to the closed userspace file. Thus file
  release terminates event delivery but does not cancel an accepted KMS
  operation or prove scanout stopped.
- Closing one descriptor is not necessarily final `struct file` release
  when duplicated/retained references exist. Distinguish the DDX descriptor
  from the kernel open-file lifetime.
- File release calls `drm_fb_release()`, which attempts to remove that
  file's FBs from active use. Atomic `drm_framebuffer_remove()` reports
  failures only through `WARN()`; the void release path provides no
  userspace-visible proof that every plane was detached. Device-wide last
  close also restores an in-kernel DRM client, not a DDX-visible retirement
  event.
- A retained OUT_FENCE_PTR sync-file remains independently pollable after
  the DRM event recipient disappears: kernel completion signals its fence
  before checking `file_priv`. Keep the normal queue ordering placeholder
  until its MSC/order obligation is resolved.
- For legacy/no-fence operations whose event recipient disappears, do not
  synthesize completion from close, timeout, `fd_ref == 0`, RMFB success or
  GETPLANE. Preserve client/Present ownership in quarantine until an
  independent physical replacement/disable completion or documented
  device/driver teardown guarantee.
- The borrowed `XF86_PDEV_SERVER_FD` path has no DDX close notification;
  `FreeScreen()`/entity refcount reaching zero is not proof of kernel file
  release. Quarantine must be process/device lifetime or use an explicit
  owner notification contract.

Three lifetimes are now explicit: DRM file/event recipient, physical KMS
transition, and client/X pixmap ownership. No Xserver source, Present wire
ABI, driver-facing ABI or HDR extension ABI was changed.



## 2026-12-01 — Event-recipient epochs separated from physical quarantine (§30.68)

Spec §30.68 proposes two independent owners:
- An event-recipient epoch owns DRM event sequence matching, per-file MSC
  ordering and generation-bound logical callbacks. It ends only when actual
  release of that DRM `struct file` is known.
- Entity/device-lifetime physical transition records own accepted KMS state,
  possible/current FB references, retained OUT_FENCE_PTR descriptors and
  client/BO ownership. They survive logical cancellation and event-epoch end.

On verified file release, remaining logical callbacks can be cancelled and
that epoch's ordering placeholders discarded because no more events from
that file can be delivered. Physical records remain until a fence or other
documented completion boundary. For atomic transitions, a retained OUT_FENCE
can still signal after the DRM event recipient disappears. For legacy/no-fence
transitions, event-epoch termination leaves physical state quarantined.

Open questions: how to observe actual final file release for owned versus
borrowed descriptors; how to split the existing queue minimally; how a new
file epoch initializes per-CRTC MSC state; and how legacy quarantine ends on
device/process teardown. This is a proposal, not implementation authorization.
No Xserver source or ABI change.



## 2026-12-01 — Conditional fenced replacement recovery (§30.69)

Linux master source/docs were checked for per-CRTC atomic commit ordering:
`Documentation/gpu/drm-kms.rst`,
`drivers/gpu/drm/drm_atomic_helper.c`, and
`drivers/gpu/drm/drm_atomic.c` at
`19cc08c1a6a650f8e54c0461ff198be6448f425d`.

A later atomic replacement/disable on the same CRTC, with OUT_FENCE_PTR,
is a candidate recovery barrier after an old DRM event recipient disappears.
The fence signals at the later commit's `flip_done`; standard atomic helper
paths track per-CRTC dependencies and prevent nonblocking commits from getting
ahead of an unfinished previous commit. However, helper dependency waits can
time out, and custom drivers must implement the ordering contract correctly.
Therefore this is conditional, not a generic guarantee for a hung/broken
driver. It must replace every plane that can reference the old FB, be handled
per CRTC, and only release resources after the replacement fence signals.
See spec §30.69. No source or ABI change.



## 2026-12-01 — Modesetting FD ownership and event-stream observability (§30.70)

X11Libre/xserver master `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`
was inspected in modesetting `driver.c` / `vblank.c` and
`xf86platformBus.c`.

FD acquisition is not one uniform case:
- ordinary open / seatd path: DDX-owned descriptor shared among heads via
  entity `fd_ref`; final `FreeScreen()` closes it, subject to checking
  whether any duplicate references to the same open file were exported;
- PCI `drmOpen()`: DDX-owned descriptor closed with `drmClose()`, same
  duplicate-reference caveat;
- global `xf86DRMMasterFd`: modesetting uses `dup()`, which shares the
  same DRM `struct file` and event queue with the external owner. Closing
  the DDX duplicate does not end the event stream while the original lives;
- platform `XF86_PDEV_SERVER_FD`: modesetting borrows the descriptor
  directly, does not duplicate or close it, and has no owner-close callback.
  `fd_ref == 0` is not a terminal event.

The global `ms_drm_queue` is reinitialized on every ScreenInit despite
kernel-queued records being retained as aborted entries by close-screen.
Normal server regeneration keeps the DRM file and ScrnInfo/CRTC objects, so
the reinit can lose event matches for still-live kernel events. Actual
Screen deletion with a shared/borrowed FD additionally means queue entries
must not retain Screen/CRTC pointers beyond object lifetime.

Spec §30.70 proposes an explicit event-stream ownership contract and stable
per-CRTC ordering state keyed by DRM CRTC ID. A once-per-process queue guard
alone is insufficient for shared/borrowed FD streams that can outlive
ScrnInfo/CRTC objects. Physical transition records remain entity/device
owned and independent from logical callbacks. No Xserver source or ABI change.



## 2026-12-01 — Passed xf86DRMMasterFd accounting defect (§30.71)

Xserver master has a likely FD leak in the global passed-FD path:
`ms_get_drm_master_fd()` duplicates `xf86DRMMasterFd`, sets
`ms->fd_passed`, then returns without registering the descriptor in
`modesettingEntRec.fd/fd_ref`. The freshly calloc'd entity refcount remains
zero. `FreeScreen()` nevertheless decrements it unconditionally and closes
the descriptor only if the resulting value is zero; it therefore decrements
0 to -1 and does not close the duplicate.

This matters to event-epoch ownership and is likely a standalone resource bug.
Keep it separate from queue redesign until a narrow ownership fix and
regression test are designed. Closing the duplicate would still not prove
final DRM `struct file` release while the external original remains open.
Detailed evidence and proposed ownership choices are in spec §30.71.
No Xserver source change.



## 2026-12-01 — Runtime GPU hot-unplug queue/notifier lifetime (§30.72)

Correction to the earlier screen-lifetime audit: `xf86DeleteScreen()` has
a live runtime call path. Platform DRM removal in
`hw/xfree86/os-support/shared/drm_platform.c` calls
`xf86platformRemoveDevice()`, which closes and deletes the GPU Screen while
the server and potentially sibling Screens remain active.

This exposes two concrete modesetting hazards:
1. `ms_vblank_screen_init()` reinitializes the process-global
   `ms_drm_queue` on every ScreenInit. Hotplug-adding a GPU Screen can thus
   discard pending event records belonging to another still-live Screen.
2. The first Screen sharing an entity registers `SetNotifyFd()` with its
   `ScreenPtr` as callback data. Sibling Screens only increment
   `fd_wakeup_ref`. If that first Screen is removed while a sibling remains,
   the notifier is retained with a stale Screen closure: a UAF risk.

The event context has identical version and static callbacks for every
modesetting Screen, so a process-global context and FD-only callback are a
candidate fix. Queue records for a removed Screen are logically aborted but
kernel-queued records remain; their post-removal event handling must not rely
on freed Screen/ScrnInfo/modesetting state or accidentally leaked CRTC objects.
Regression tests should cover hotplug add with pending events, removal of the
notifier-owning Screen while a sibling shares the FD, post-removal event
consumption, and last borrowed-FD Screen remove/re-add in one generation.
See spec §30.72. No source or ABI change.



## 2026-12-01 — Minimal hotplug-safe event queue proposal (§30.73)

The proposed minimal coherent design now consists of:
- process-global queue initialized once, with process-global immutable DRM event
  context and FD-only notifier callback (no Screen closure);
- process-global sequence allocator preserved across Screen add/remove and
  server generations;
- stable event-order state keyed by DRM device-instance generation plus CRTC
  ID, holding MSC wrap and next-MSC ordering state;
- queue entries with separate stable event-order, optional logical callback,
  and optional physical-transition references;
- Screen close cancels logical work and detaches live CRTC scheduling state;
  late events consume/update stable records without dereferencing removed
  Screen/ScrnInfo/modesetting/Present objects;
- physical transition records remain quarantined independently when no
  completion token exists.

Implementation order and hotplug/regeneration regression cases are in spec
§30.73. This remains a design proposal; no Xserver source or ABI change.



## 2026-12-01 — Entity-private storage as process-lifetime event owner (§30.74)

Xorg entity lifecycle was checked in `xf86Bus.c` and
`xf86platformBus.c`: `xf86AllocateEntity()` monotonically allocates a new
EntityRec and private array; `xf86UnclaimPlatformSlot()` only clears its bus
type; platform-device removal frees the device object but not the EntityRec
or entity-private storage. A later reprobe allocates a new entity.

Thus modesetting's entity-private `modesettingEntRec` is a natural
process-lifetime owner for stable per-CRTC MSC/order state and physical
quarantine records across runtime GPU Screen removal. The per-CRTC state can
be keyed by CRTC ID within that entity, avoiding a separate global device map.

The passed `xf86DRMMasterFd` path should acquire one DDX-owned duplicate per
entity, store it in `modesettingEntRec`, and use the normal entity refcount.
Further Screens reuse it and inherit passed-FD master semantics. Final entity
release closes only that duplicate; it never closes the external original.
Borrowed `XF86_PDEV_SERVER_FD` remains non-closing. Details in spec §30.74.
No Xserver source change.



## 2026-12-01 — FD event epoch refinement and borrowed-FD correction (§§30.75–30.76)

The event-stream model must distinguish FD ownership from underlying DRM
`struct file` lifetime. The global `xf86DRMMasterFd` path duplicates the
external descriptor and returns before registering that duplicate in
`modesettingEntRec.fd/fd_ref`, causing the refcount underflow/leak previously
identified. A retained entity-owned duplicate is a candidate so the shared
open-file event stream survives Screen removal.

Correction to spec §30.75: `XF86_PDEV_SERVER_FD` does fall through the common
success path and is already stored in `ms_ent->fd` with `fd_ref=1`; sibling
Screens reuse/increment it. Final FreeScreen intentionally skips close and
clears the stored fd. Its refcount is therefore not the passed-FD bug, though
an explicit borrowed ownership kind remains desirable.

Queue records need a per-underlying-file event epoch separate from stable
per-entity/per-CRTC state and physical transition ownership. DDX-owned file
close/reopen starts a new event epoch; passed duplicates and borrowed FDs may
outlive Screens. See spec §§30.75–30.76. No Xserver source change.



## 2026-12-01 — First modesetting FD ownership fix committed (§30.78)

On `X11Libre/xserver:feature/hdr-color-management`:
- `34a3d5ffa149e4be7ddecb0b2c5fa8ca2a1c1a56`: entity-scoped passed-FD
  accounting and explicit close ownership kinds;
- `4505b0020b0dae4f2debd63ed2305fdf252cdae8`: scoped FD ownership checks
  and coding-style cleanup.

The modesetting entity now records whether its descriptor is ordinary
open/seatd, PCI/libdrm, passed duplicate, or borrowed platform FD. The
passed-FD path registers its duplicate/refcount; screens sharing the entity
reuse it; SetMaster/LeaveVT use entity ownership; final release closes only
the duplicate. Borrowed server FDs remain non-closing.

At recording time, GitHub Actions for final head
`4505b0020b0dae4f2debd63ed2305fdf252cdae8` was pending. No local build/test
is claimed. Branch is 3 ahead / 0 behind master. PR #4240 remains untouched.
See spec §30.78. Remaining event-queue epoch and CRTC state work is not yet
implemented.



## 2026-12-01 — Inherited -masterfd descriptor lifetime clarified (§30.77)

All current Xserver references show `xf86DRMMasterFd` is set by the Linux
`-masterfd` command-line option and otherwise remains process-owned. The
modesetting duplicate can therefore be closed at final entity Screen ref and
recreated later with `dup()`; both descriptors share the same underlying
DRM file/event queue while the inherited original remains open. Do not retain
the duplicate for process lifetime merely to preserve event delivery. Keep
the entity event-stream epoch continuous across close/re-dup. Detailed
correction is in spec §30.77.



## 2026-12-01 — Vblank queue call-site and multi-GPU drain audit (§30.79)

On `X11Libre/xserver:feature/hdr-color-management`, the queue migration
surface was mapped against the current source:

- `ms_drm_queue` still stores `ScrnInfoPtr` and `xf86CrtcPtr`; event
  completion and MSC conversion dereference both the CRTC and its
  `drmmode_crtc_private_rec`.
- `msc_prev`, `msc_high`, and `next_msc` are operationally used only in
  `vblank.c`, with `next_msc` initialized in `drmmode_display.c`.
- `ms_drm_queue_is_empty()` is process-global, while
  `ms_drain_drm_events(screen)` polls only that Screen's DRM FD. Pending
  events on another GPU can therefore prevent a drain from completing.
- `ms_drm_abort_seq(ScrnInfoPtr, seq)` currently ignores its ScrnInfo
  argument; revised ownership should use an explicit Screen token or epoch.
- Sequence allocation remains process-global, but lookup must also validate
  the event epoch/FD to avoid cross-stream matches after wrap/reuse.

The complete evidence, affected functions, cohesive conversion requirements,
and regression cases are recorded in normative spec §30.79
(commit `e7c58042414c03d623ed5d457966051aa3e190bc`).

No Xserver code or ABI changed. The Xserver HDR branch remains 3 commits
ahead / 0 behind master at the previously verified base
`ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`; the latest code commit remains
`4505b0020b0dae4f2debd63ed2305fdf252cdae8`. No current CI status was
returned for that commit, so do not claim a green build. PR #4240 remains
separate and untouched.



## 2026-12-01 — Entity-scoped event queue implementation (§30.80)

Implemented on `X11Libre/xserver:feature/hdr-color-management`:
`8150c9f8c85cd89aef0d492e7143cc56ca52cdef`.

- Queue initialization is once per server generation, not once per Screen.
- Queue records retain their owning entity; drain checks only that entity.
- DRM event context and notifier callback data are entity-owned, so the
  callback no longer dereferences the first Screen that registered it.
- Last-screen notifier removal clears the generation marker, allowing a
  same-generation Screen re-add to register again.

The raw `xf86CrtcPtr` in queue entries and screen-local MSC state remain.
Physical retirement and stable CRTC lifetime are not implemented yet.
No local build/test was run; GitHub returned no status records for the new
commit. Branch is 4 ahead / 0 behind master. PR #4240 remains untouched.
See normative spec §30.80.



## 2026-12-01 — Late DRM event after RandR close guard (§30.81)

Inspection of `xf86CrtcCloseScreen()` showed that it clears
`crtc->randr_crtc` while kernel-queued event records can remain after
`ms_vblank_close_screen()` aborts their logical callbacks. The event handler
could then attempt to re-arm a wait through the null RandR pointer.

Added a guard after consuming/retiring completed queue records and updating
MSC scheduling state. Late events can now be consumed without re-arming a
detached CRTC. Commit:
`39decf0285312c262fd23e7ab3dbd4042033fe03`.

This does not yet remove `xf86CrtcPtr` from queue entries or introduce
reference-counted entity-owned CRTC state. No local build/test; no CI status
records. HDR branch is 5 ahead / 0 behind master. PR #4240 untouched.
See normative spec §30.81.



## 2026-12-01 — Entity event epochs and stale sequence retirement (§30.82)

Implemented on `X11Libre/xserver:feature/hdr-color-management`:

- `81e2d6f648485842ae445767e808367343e0ce41` adds per-entity 64-bit
  event epochs captured by queue records, scopes abort/MSC/drain operations
  to entity+epoch, consumes late old-epoch events without touching their CRTC,
  and avoids sequence reuse while any queue record still owns that value.
- `0c5e6b7b1411cff7707d47864c3aa20f6cfc5dc4` resets each CRTC's
  `next_msc` marker on ScreenInit so a new event epoch cannot coalesce into
  an old pending kernel event.

The epoch advances when the last Screen on the entity detaches. Passed and
borrowed descriptors may keep the underlying event stream alive; late events
are consumed through the new notifier and old-epoch records are discarded
without dereferencing their CRTC pointer.

Current-epoch queue records still hold `xf86CrtcPtr`; this is not yet a
stable reference-counted CRTC owner or physical scanout retirement solution.
No local build/test; no CI status records. HDR branch is 7 ahead / 0 behind
master. PR #4240 untouched. See normative spec §30.82.



## 2026-12-01 — Pageflip/TearFree retirement audit (§30.83)

The latest source audit confirms:

- Normal pageflip removes `old_fb_id` only from the completion callback.
  `ms_pageflip_abort()` frees logical flipdata without preserving or
  retiring that FB ID; a late kernel event is marked aborted and skips the
  normal handler.
- `flip_count` is both an object reference count and the submission
  completion test. Events dispatched during a queue retry can complete while
  the local submission reference still exists; partial multi-CRTC success
  therefore needs separate submission/pending counters.
- One failed CRTC can continue using the old shared FB after other CRTCs
  complete. The current unconditional FB removal has no plane-usage check or
  retry tracking.
- TearFree destruction removes FB IDs and destroys BOs immediately. Normal
  modeset preparation drains first, but CloseScreen's `drmmode_free_bos()`
  path does not establish a confirmed disable before releasing them.

Normative spec §30.83 defines the next implementation: an entity-owned
pending-FB/BO registry, plane-usage-based retirement sweep, quarantine on
uncertain state, and separate logical vs physical pageflip accounting.
No such registry is implemented yet.


### 2026-12-01 — Accepted KMS submissions must outlive logical queue state (§30.84)

On X11Libre/xserver:feature/hdr-color-management, commit
cf2760fc4ab69b883ef9c1855c45bc31612f362d adds
ms_drm_queue_mark_kernel_queued() and calls it immediately after
drmmode_crtc_flip() reports successful KMS acceptance. The entity queue
abort path now retains accepted pageflip event identities instead of treating
them as local-only queue entries. Branch HEAD was verified at that commit,
8 ahead / 0 behind master.

A follow-up audit found that this is only a prerequisite for physical
retirement. A pending pageflip's target FB may not yet appear in current DRM
plane state. Therefore a plane-only sweep could release a target FB before
the accepted commit latches. The next design requires an entity-owned
accepted-submission ledger keyed by DRM stream/sequence and stable CRTC/FB
IDs, independent of logical queue payloads, event epochs and server-generation
queue resets. Retirement must check both current plane occupancy and pending
submission targets; uncertain submissions remain quarantined.

The ledger must process physical completion even after logical abort or old
epoch. Retired records should own FB IDs; do not retain GBM BO pointers beyond
their GBM-device lifetime without explicitly extending that device lifetime.
Cursor BOs need a separate audit because cursor submission may use a GEM handle
without an FB ID.

No entity-owned physical ledger or retirement registry is implemented yet.
No local build/test was run; GitHub combined status and PR-triggered workflow
queries returned no records for cf2760f. PR #4240 remains untouched.
Next: implement the independent accepted-submission ledger before the
plane-aware retired-FB registry, then wire front/TearFree/rotation teardown
and add pending-target, late-event, generation-reset and partial-CRTC tests.


### 2026-12-01 — Accepted DRM queue identities survive server generations (§30.85)

Commit 039981b78513e3a1e6a23160750b572f158f3baa changes
ms_drm_queue_init() to preserve kernel-accepted queue entries across server
generation changes. Non-accepted entries are discarded. On logical abort,
the retained entry's freed data and callback pointers are cleared. This keeps
the accepted sequence discoverable for a late event after Screen teardown.

The entity-private allocation survives xf86DeleteScreen(): the common entity
cleanup marks the entity unused and releases only the Screen's entity-list
arrays; it does not free the entity record/private storage. Thus the entity
pointer can anchor cross-generation state, while Screen/CRTC pointers remain
unsafe after their generation ends.

This still is not the physical submission ledger. Retained queue entries have
no stable target CRTC/FB IDs, and old-epoch dispatch frees them without a
physical completion action. A lost event leaves a quarantined queue record.
Next: connect accepted sequence identity to stable entity-owned physical
submission state before old-epoch dispatch retires the logical queue entry.
No local build/test; no CI records. Branch HEAD is 039981b... (9 ahead /
0 behind master); PR #4240 untouched.


### 2026-12-01 — Pending physical submissions and retired-FB registry (§30.86)

X11Libre/xserver branch feature/hdr-color-management now contains the
entity-owned pending pageflip records, plane-aware retired-FB registry, and
independent pageflip accounting through
fdc8ded74b5d5573b90c3cf84af436a0ea7af78d.

Pending records are allocated before KMS submission and carry stable sequence,
CRTC, old/new FB and epoch identity. Normal Present/DRI and TearFree pageflips
share the common tracked submission helper; the direct PRIME shared-pixmap
drmModePageFlip path is tracked separately. The target FB remains pinned from
preparation (including retries) until the DRM event. The event consumes
physical state before logical old-epoch queue cleanup.

The entity-owned retired-FB list holds FB IDs only. A sweep checks CRTC buffer
IDs, all enumerated plane FB IDs and pending pageflip targets. Query failures
retain the FB. Front-buffer, TearFree/rotation, CPU/GPU PRIME scanout-target,
resize and failed-unsubmitted-pageflip paths now transfer FB ownership to the
registry. Synchronous modeset/disable, physical events and Screen reattach
trigger sweeps.

Pageflip lifetime now separates object refs from pending CRTC callback count
and submission completion/abort state. This removes the old flip-count
completion race and the double-destroy path for the imported GBM BO. Cursor
handle retirement and HDR metadata blob lifetime remain outstanding.

No local build/runtime test has been run. GitHub combined status and workflow
queries returned no records for the latest branch commit. Current branch HEAD
is fdc8ded74b5d5573b90c3cf84af436a0ea7af78d, 17 ahead / 0 behind master.
PR #4240 remains untouched. Next: add regression coverage, audit cursor and
HDR metadata lifetimes, and test the conservative plane-query fallback.


### 2026-12-01 — Cursor and HDR metadata lifecycle audit (§30.87)

Commit 371e597a5c91c9d3f4d4b4e1df6d47a1c73741d9 makes hardware cursor hide
failures observable: cursor_up is cleared only after drmModeSetCursor(handle
0) succeeds, and drmmode_free_bos retries before GBM BO destruction. CloseScreen
already calls xf86_cursors_fini before freeing BOs; LeaveVT makes a later
xf86_hide_cursors attempt before dropping master. If all attempts fail, the
kernel cursor state retains its GEM object reference after userspace closes
the GBM handle, so storage remains pinned; a stale cursor may remain visible.
Cursor is not part of the FB-ID registry.

The modesetting DDX currently has no HDR_OUTPUT_METADATA property handling or
HDR metadata blob creation. Existing property-blob uses are mode blobs plus
ephemeral CTM and gamma-LUT blobs. Final-frame HDR metadata must be added to
the same atomic request as the target FB/plane state, under the §9.3
compositor/server authority decision; dynamic metadata remains deferred and
mixed SDR/HDR aggregation remains open. Blob references across nonblocking
commit, replacement, disable and hotplug still need exact kernel-lifetime
verification.

Commit d94c9225701c3478f7092e53e57ade7a782a0916 adds retirement sweeps after
successful global DPMS and output-disable atomic commits, completing the
currently audited synchronous modeset/disable triggers.

Current Xserver branch HEAD: d94c9225701c3478f7092e53e57ade7a782a0916; compare against master to be refreshed
before next code operation. No build/runtime test; no CI records.


### 2026-12-01 — Pageflip failure and event-identity guards (§30.88)

The pageflip submission loop now marks every non-success queue status as an
abort, including queue-entry allocation failures that have no abort callback.
This prevents a prior CRTC's completed event from being reported as success
when a later CRTC could not be queued.

Physical retirement now requires an accepted record with matching queue
sequence and event epoch. A mismatch leaves the entity-owned pending record
in place and quarantines the target FB. The physical record captures the
queue entry's epoch directly.

Static diff review found no added trailing whitespace and no remaining
flip_count references; this does not replace a build or runtime tests.

Latest Xserver branch HEAD:
cefcfc4b7fc99e2b3d68c32d3fb3799fd2200d53 (23 ahead / 0 behind master).
No build/runtime tests or CI records.


### 2026-12-01 — Pageflip state regression tests (§30.89)

The pageflip completion decision is now a pure helper in
hw/xfree86/drivers/video/modesetting/pageflip_state.h, used by production
pageflip.c and by test/modesetting-pageflip-state.c. The Xorg unit suite now
registers tests for event arrival during submission, reference-CRTC event
ordering, partial multi-CRTC success plus later queue failure, missing
reference event, no accepted submission, and callback idempotence.

This covers logical callback accounting only. The entity FB-retirement path
still needs VKMS/hardware integration coverage for active plane use, late
events, server-generation transitions, query failures and eventual release.
Tests were added but not built or run.

Latest Xserver branch HEAD:
a1e86ac79146367a4f5cceea301c63e879fe4e8c (26 ahead / 0 behind master).
GitHub status/workflow queries are empty.


### 2026-12-01 — Candidate implementation gate (§30.90)

Correction: §§30.86–30.89 record candidate code on
X11Libre/xserver:feature/hdr-color-management, not an owner-approved or
complete implementation of §30.84.

The current entity pending record survives logical aborts, but event lookup
still depends on the global ms_drm_queue entry and its q->physical pointer.
Accepted queue entries are retained across server generations, so this is a
working bridge, not full independence from queue-list reset/loss. Also,
current scanout is obtained through live DRM CRTC/plane queries; no separate
per-CRTC current-scanout table is maintained and updated by physical events.

The FB-ID-only ownership model follows §30.84's warning not to retain GBM BO
pointers beyond the GBM device lifetime. Unit tests for logical pageflip state
exist but are unbuilt/unrun; no physical VKMS/hardware integration test exists.

Keep the branch as a candidate. Owner confirmation is required for the
live-query versus per-CRTC state choice and for completing event lookup
independently of ms_drm_queue before calling the design complete or merging.


### 2026-12-01 — Owner-approved entity physical ledger (§30.91)

Owner approved implementation of the independent entity-owned physical event
ledger and per-CRTC current-scanout table from spec §30.84. The implementation
retains live DRM CRTC/plane queries as an additional retirement guard.

Current Xserver branch HEAD:
9687a6f15373145c085a05ef36ed64b44d2ee821 (38 ahead / 0 behind master).

The entity ledger now resolves physical events by DRM FD/stream plus sequence,
without depending on ms_drm_queue or ms_flipdata. The logical queue is
generation-scoped and can be discarded at server-generation reset while
accepted physical records remain. Physical records contain stable CRTC/FB IDs
only. Per-CRTC scanout is seeded on attach, updated by physical pageflip
completion, refreshed after synchronous modeset/DPMS/disable and invalidated
on stream change. Retired FBs are stream-scoped and remain quarantined if
queries fail or the originating stream is gone.

Pure unit tests cover pending target protection before latch, physical
completion after logical cancellation, stream/sequence matching,
accepted-only completion and current-scanout guards. Tests are added but not
built or run. No VKMS/hardware integration test or CI result exists yet.
Remaining integration coverage: plane-query failure, lost events,
reattachment with unresolved accepted submissions, TearFree/rotation teardown
while pending, and multi-CRTC physical completion. Cursor GEM-handle lifetime
and HDR metadata blob lifetime remain separate outstanding work.

PR #4240 remains untouched. Do not merge before build/unit execution and
physical integration validation. This supersedes §30.90's owner-approval gate.


### 2026-12-01 — Physical event reconciliation and CI fixes (§30.92)

The physical completion path now queries the CRTC's observed current FB after
the DRM event rather than blindly setting the historical target FB. This
prevents a late event from overwriting a newer synchronous modeset in the
entity scanout snapshot. Failed CRTC query invalidates that CRTC snapshot;
the physical record is consumed, while the subsequent retirement sweep
retains resources if its own CRTC/plane queries fail. Unit tests now include
late-event/newer-mode and query-failure cases.

CI:
- Missing <stddef.h> for NULL in the test file was found on 9687a6f and fixed
  in 7296c09; Alpine passed on that intermediate HEAD.
- RHEL 9/10 found unused locals in drmmode_shadow_fb_destroy() on 76a16f6;
  removed in 4face90.
- Current HEAD: 4face90eada476203efefde47290a929dfe4a3ab (41 ahead / 0 behind master).
- Exact-head push workflow run 46709726276 is pending/in progress; no final
  result yet.

No merge. PR #4240 remains untouched. Next: finish exact-head CI and then add
VKMS/hardware integration coverage for lost events, query failure, stream
reattach, multi-CRTC partial completion and TearFree/rotation teardown.


### 2026-12-01 — Follow-up CI warning cleanup (§30.93)

Run 46709726276 confirmed Alpine success and found one further -Werror in
vblank.c: an unused current-scanout pointer left after invalidation was factored
into its own helper. Removed in 75f4fd39bc636c733c62d499cc4c6104df8078c3.
RHEL 9/10 reached vblank.c and failed on that same warning; the earlier
drmmode_display.c unused-local failure was fixed and that translation unit
compiled in both jobs.

Current Xserver HEAD: 75f4fd39bc636c733c62d499cc4c6104df8078c3 (42 ahead / 0 behind master).
Exact-head run 46710267351 is pending; no green exact-head result. PR #4240
remains untouched.


## 2026-12-02 — IRIS Surface architecture and handoff model

The owner approved a separate compositor-facing IRIS Surface rather than
extending or redefining the core Composite backing-Pixmap contract. The
durable decision is
`decisions/2026-12-02--separate-iris-surface-from-composite-pixmap.md`.

- Existing CompositeNameWindowPixmap remains an ordinary core Pixmap with its
  existing depth/storage/Drawable semantics. Composite continues to own
  Window hierarchy, redirection, geometry, stacking, clipping and Damage.
- IRIS Surface is a separate Window-associated compositor-facing content
  interface exposing immutable generations. A generation retains the source
  storage and color metadata needed by acquired consumers; replacement or
  public-XID invalidation does not invalidate already acquired work.
- This is an architectural decision only. Surface creation/resource identity,
  compositor authorization, generation notification/acquire/release ABI,
  transport details and implementation remain open owner gates.
- The current IRIS protocol draft has a provisional two-phase handoff:
  BufferReady without FDs, AcquireBuffer reply with descriptor/DMA-BUFs and
  producer fence, and ReleaseBuffer with consumer release fence or explicit
  NO_USE. It distinguishes logical content-generation lifetime from
  physical buffer allocation/reuse lifetime. This is not a frozen wire ABI.
- The candidate compositor authority model is an exclusive per-screen
  compositor claim plus verification that the same client owns Composite
  manual redirection for each subscribed Window. This remains a proposal;
  automatic redirection, Xinerama and exact authorization/error behavior are
  unresolved.
- FD transfer must follow the owner's existing DRI3/Xtrans connection-FIFO
  decision. No HDR-specific FD framing and no generic Xtrans/DIX or legacy
  DRI3 changes.

Current protocol repository:
- `X11Libre/iris-proto:dev` HEAD
  `2b96ccec3508a8618542b3cf1077565203b3c93e` (42 commits ahead / 0 behind
  `master` at this checkpoint).
- `spec/irisproto.md` records the Surface decision and provisional handoff
  model in §3.2.6, plus the Pixmap association and queued-work lifetime rules.
- Exact-head CI run `46918927375` passed all steps: configure, compile, tests,
  install and pkg-config metadata verification.
- No changes were made to `X11Libre/xserver`; PR #4240 remains untouched.
- No wire opcodes/XML or Xserver implementation were created or authorized.


## 2026-12-02 — Composite ownership and HDR branch refresh

Read-only refresh against current GitHub state:

- `X11Libre/xserver:master` is `366434b94001037a44f598a2fe084e2be297d524`.
- `X11Libre/xserver:feature/hdr-color-management` is
  `2232377dcbe742bf09bbbb12db145576d60c53b4`, 55 commits ahead and 2
  behind master. No rebase or source change was made.
- PR #4240 remains open and untouched. It is not being modified by this
  session.

Current-master source audit at `366434b` confirms:

- `SingleCompositeNameWindowPixmap()` obtains the exact current
  `GetWindowPixmap()`, increments that Pixmap's reference, registers the same
  Pixmap resource, and invokes `NameWindowPixmap` only as a DDX hook. It does
  not substitute a separate FP16 object. This confirms that IRIS Surface must
  remain separate from the existing CompositeNameWindowPixmap contract.
- `compRedirectWindow()` stores per-client registrations in
  `CompWindowRec.clients`; only one manual redirect registration is allowed
  per Window. Its resource XID is generated from the owning client's index.
- `compUnredirectWindow()` matches the registration owner through
  `dixClientIdForXID(ccw->id)`. The Composite-private structures expose enough
  information for an internal owner-query helper, but no helper/API has been
  added or approved.
- `compFreeClientWindow()` removes the registration and may restore the
  parent pixmap when the last registration disappears. Any IRIS subscription
  must be revoked on manual-unredirect/resource destruction before relying on
  the Window's redirected backing content.

This source audit supports the provisional v1 authorization candidate:
exclusive per-screen IRIS compositor claim plus same-client ownership of
Composite manual redirection for each subscribed Window. It does not make
that authority model owner-approved, and it does not authorize implementation.
Automatic redirection and PanoramiX/Xinerama handling remain unresolved.


## 2026-12-02 — Preferred IRIS compositor-context identity proposal

The owner asked to continue the Surface architecture work. The separate
compositor-facing Surface decision remains the only approved architectural
choice; identity and ownership details below are a preferred proposal, not
owner-approved wire ABI.

Updated `X11Libre/iris-proto:dev/spec/irisproto.md`:

- `027c406b63b840caa0f3dd8eb8e8f08273cd216d` proposes a client-owned,
  per-screen Compositor Context resource as the public authority handle.
  Surface remains server-managed Window-associated state, with no separate
  Surface XID. One context may subscribe to multiple Windows; clients use one
  context per X screen.
- The context claim is exclusive per screen and atomic. Initial per-Window
  authorization still requires the context owner to own that Window's
  Composite manual-redirection registration.
- A context-wide monotonic 64-bit generation number identifies immutable
  content snapshots and is not reset when a Window is unsubscribed, destroyed,
  or recreated. Window XID reuse therefore cannot alias an earlier generation.
- Successful acquisition returns a distinct opaque lease token. Release uses
  that token, not the context or Window XID, so already acquired work can be
  released after public resource invalidation. Destroying a context revokes
  unacquired work but retains acquired generation/storage references until
  safe release; disconnect without release quarantines outstanding leases.
- A follow-up commit `84643311c25accf93cd42086dbbdff6bc2e2ee0e` aligns the
  provisional handoff text with lease-token release semantics.

Current `iris-proto:dev` HEAD:
`84643311c25accf93cd42086dbbdff6bc2e2ee0e`, 44 commits ahead / 0 behind
master. Exact-head push CI run `46919880676` passed: dependency installation,
Meson configure, compile, tests, install, and pkg-config/header/doc metadata
verification all succeeded. The preceding proposal commit's run
`46919817448` also passed. Earlier exact-head CI run `46918927375` passed
the preceding handoff-spec revision.

The proposal still needs owner review, especially:
- whether a context resource should combine creation and screen claim, or
  whether claim/release should be separate operations;
- whether per-screen exclusivity is correct under Xinerama/PanoramiX and
  multi-seat configurations;
- whether same-client Composite manual redirection is the right v1 authority
  rule, and how automatic redirection should be handled;
- exact handling of a context voluntarily relinquishing its claim while
  leases remain outstanding;
- generation/lease counter exhaustion and exact wire-visible identifiers.

No Xserver source, feature branch, or PR #4240 was changed. No request/event
opcodes or wire layouts were assigned.


Follow-up refinement after the CI checkpoint:
- Latest `iris-proto:dev` HEAD is now
  `4bc0e99211b7daede7ad7af12a98301b4e0d17aa` (45 ahead / 0 behind master).
- The proposal now explicitly permits a new context to claim the screen while
  old acquired leases from a destroyed/disconnected context remain quarantined.
  Those old leases cannot publish or acquire new content. This avoids making
  screen ownership wait for unrelated consumer completion.
- CI is green for `84643311c25accf93cd42086dbbdff6bc2e2ee0e` (run
  `46919880676`, all steps successful). No workflow run for the final
  follow-up commit `4bc0e99211b7daede7ad7af12a98301b4e0d17aa` was visible
  at the last query, so that exact HEAD is not yet CI-verified.


## 2026-12-02 — Atomic Compositor Context claim decision

Owner-approved decision recorded in
`decisions/2026-12-02--atomic-iris-compositor-context-claim.md`:

- Creating the client-owned IRIS Compositor Context and acquiring the
  exclusive compositor claim for its logical X screen are one atomic
  operation. Failure leaves neither a Context XID nor a claim.
- Destroying the Context or losing its owning connection releases the claim
  immediately. Existing acquired buffer leases remain independently
  referenced/quarantined and do not block a replacement Context.
- Xinerama intent: the unified logical Xinerama screen behaves as one large
  screen for IRIS compositor ownership, with one Context; RandR Outputs remain
  separate output identities. Exact PanoramiX/Xinerama-to-ScreenRec mapping
  is deferred.

Updated `X11Libre/iris-proto:dev/spec/irisproto.md` to distinguish these
approved points from the still-provisional Context/Generation/Lease identity
details and per-Window authorization proposal. The spec commits are
`1d0cd2e6ee62cbcb4620c11119afc86cbe483bc7` and
`3bc75b2dd4f123d62f343ebac72c121fe1018f35`. No wire opcodes or layouts
were assigned. CI status for the latest spec head must be checked before
claiming exact-head verification.


## 2026-12-02 — Composite manual-redirection authorization/lifecycle analysis

Owner-approved decisions remain limited to the separate IRIS Surface
architecture, atomic Context create-and-screen-claim, and the intended
one-large-logical-screen Xinerama behavior. Detailed per-Window authorization
below remains a proposal.

Refreshed Xserver `master` at
`366434b94001037a44f598a2fe084e2be297d524` and inspected
`Xext/composite/compalloc.c` and `Xext/composite/compext.c`:

- `compRedirectWindow()` creates a per-client/per-Window resource record.
  Only one manual redirect registration is allowed for a Window; the record
  retains its owning client identity.
- `compRedirectSubwindows()` creates the same per-Window registrations for
  existing children and stores a parent subwindows resource. The
  `compRedirectOneSubwindow()` path creates the corresponding per-Window
  registration for children subsequently added/reparented under that parent.
  Thus the effective authority check must inspect the child's actual manual
  registration owner, not merely a parent resource or generic redirected
  state.
- `compUnredirectWindow()` and `compUnredirectSubwindows()` free the
  client-owned resource. `compFreeClientSubwindows()` removes the per-window
  registrations for all affected children. `compFreeClientWindow()` removes
  the per-window record and can restore the parent pixmap when the last
  registration disappears.
- `SingleCompositeNameWindowPixmap()` takes the current
  `GetWindowPixmap()`, increments that exact Pixmap's refcount, registers it
  as a core Pixmap resource, and invokes the DDX hook. It does not substitute
  a distinct FP16 Surface. This remains a key reason to keep IRIS Surface
  separate from CompositeNameWindowPixmap.

The current spec proposal now requires:
- Context owner must also own the actual per-Window Composite manual redirect;
  automatic redirect or another client's registration is insufficient.
- Both direct `CompositeRedirectWindow` and parent
  `CompositeRedirectSubwindows` ownership count when they result in the
  Context owner's per-Window manual registration.
- On reparent, authorization is re-evaluated after Composite has completed
  old-parent removal/new-parent registration. Keep the subscription only if
  the same Context owner still holds the effective per-Window manual redirect.
- Unredirect, Composite resource destruction, disconnect, owner change, or
  Window destruction revokes the subscription before Composite restores or
  replaces its backing Pixmap. Unacquired generations are revoked; acquired
  leases retain refs and remain quarantined/releasable.
- Context cleanup and Composite cleanup must be idempotent and safe in either
  resource-destruction order. A narrow internal owner-query/lifecycle hook is
  a candidate; no public ABI or generic Composite dependency on IRIS is
  proposed.

Updated `iris-proto:dev/spec/irisproto.md` through
`33e16dc3b95e3fc086ef7a8f4bcf2df9e0cfa481` (51 commits ahead / 0 behind
master). Exact-head CI run `46921839228` was queued at the last check;
preceding exact-head run `46921684897` passed. No Xserver source changes
were made.


Exact-head CI update: run `46921839228` for
`33e16dc3b95e3fc086ef7a8f4bcf2df9e0cfa481` completed successfully. All
steps passed: dependency installation, Meson configure, compile, tests,
install, and pkg-config/header/documentation metadata verification.


Further Composite source detail (same Xserver master HEAD):
- `compCreateWindow()` applies an active parent's Composite subwindow redirect
  to a newly created child by calling `compRedirectWindow()` for each parent
  subwindow registration.
- `compWindowDestroy()` frees each per-Window Composite client resource
  before restoring/destroying the redirected backing Pixmap. This gives a
  natural ordering point for an internal revocation notification, provided
  that the hook runs as part of the per-Window resource cleanup before the
  backing Pixmap is restored.
- The current Composite internal headers keep `CompWindowRec` and
  `CompClientWindowRec` private to Composite. IRIS should not include
  `compint.h` or depend directly on these layouts. A narrow query/observer
  interface is preferable to exporting private structs.
- Existing `compWindowDestroy()` cleanup and `compFreeClientSubwindows()`
  demonstrate that the per-Window resource cleanup is reached for direct
  redirects, subwindow redirects, client teardown, and Window destruction.
  Reparenting goes through old-parent removal/new-parent registration paths,
  so authorization should be re-evaluated after that operation settles.

The final exact-head IRIS spec CI run `46921839228` completed successfully
for `33e16dc3b95e3fc086ef7a8f4bcf2df9e0cfa481`.


## 2026-12-02 — Proposed Context-to-Lease request lifecycle

Added a semantic operation-flow section to `iris-proto:dev/spec/irisproto.md`:
- Create Context + claim logical screen atomically; a root Window XID is the
  preferred screen selector (candidate, not wire-frozen).
- Subscribe Window only after validating Context ownership, same logical
  screen, and effective per-Window Composite manual-redirection ownership.
- Announce immutable generations without FDs; Acquire returns descriptor,
  FDs, and a distinct lease token; Release uses that token.
- Unsubscribe/Destroy revoke unacquired work, while acquired leases remain
  independently referenced. Context destroy releases the screen claim.
- Context creation and subscription are both all-or-nothing operations.

Latest spec branch commits:
- `4ad58390384a72c25c37ad94b076edc768577467` added the semantic operation
  sequence.
- `8c84636369e0e680f0326ea527c767401c0e1042` corrected section numbering.

Latest `iris-proto:dev` HEAD is
`8c84636369e0e680f0326ea527c767401c0e1042`, 53 commits ahead / 0 behind
master. Its exact-head CI run `46922047139` was queued at the last check;
run `46922040895` for the preceding commit was in progress. The preceding
Composite-lifecycle spec HEAD `33e16dc3b95e3fc086ef7a8f4bcf2df9e0cfa481`
passed all CI steps (run `46921839228`).


## 2026-12-02 — Surface viewability and resize lifecycle

Further audit of Xserver master `366434b94001037a44f598a2fe084e2be297d524`
found that `compUnrealizeWindow()` calls `compCheckRedirect()`; when a
Window becomes unrealized, Composite can restore its parent Pixmap and destroy
the redirected backing Pixmap even though the manual-redirection registration
still exists. This distinguishes loss of viewability from loss of authority.

The spec now records a provisional behavior:
- Unviewable/unrealized Window: suspend Surface publication and source
  sampling, revoke unacquired generations, retain the subscription/authority
  while the manual redirect registration remains, and preserve acquired
  leases.
- On becoming viewable again, wait until Composite has established the
  redirected backing Pixmap, then publish a fresh full-content generation.
- Resize/geometry change: publish a new immutable generation with new
  dimensions; never mutate a previously published or leased buffer. Old
  acquired generations remain valid at their original dimensions.

Latest `iris-proto:dev` HEAD:
`e86992fac27fb311e38c99005259b77d61824d73`, 54 commits ahead / 0 behind
master. Exact-head CI run `46922180223` was queued at the last check.
Preceding semantic-operation-flow HEAD
`8c84636369e0e680f0326ea527c767401c0e1042` passed exact-head CI run
`46922047139`. No Xserver implementation changes were made.


Exact-head CI update: run `46922180223` for
`e86992fac27fb311e38c99005259b77d61824d73` completed successfully. The
full build job passed dependency installation, configure, compile, tests,
install, and pkg-config/header/documentation metadata verification.


## 2026-12-02 — Provisional Surface generation production/update triggers

Read-only source audit against `X11Libre/xserver:master`
`366434b94001037a44f598a2fe084e2be297d524`, followed by a provisional
specification update in `X11Libre/iris-proto:dev`.

Source findings:

- `miext/damage/damage.c`: a Damage registration attached to a Window is
  associated with its current backing Pixmap. The `damageSetWindowPixmap()`
  wrapper removes registrations from the old backing Pixmap and inserts them
  on the replacement Pixmap when `SetWindowPixmap` changes the Window's
  backing storage. A Window registration therefore follows Composite backing
  Pixmap replacement.
- Damage's `reportAfter` mode accumulates pending damage and reports it from
  `DamageRegionProcessPending()` after the wrapped drawing operation has been
  submitted. It does not imply GPU completion. Damage callbacks should only
  accumulate dirty regions/schedule work; source-read ordering still needs a
  correct GPU queue/fence or a private source snapshot.
- Damage listeners can be configured at RawRegion, DeltaRegion, BoundingBox,
  NonEmpty, or None reporting levels. Internal-draw suppression is controlled
  by `DamageDrawInternal()` and each Damage object's `isInternal` flag;
  the appropriate policy for IRIS remains an implementation question.
- `Xext/present/present.c:present_copy_region()` uses a scratch GC and
  `CopyArea` to copy the update into the target drawable.
  `Xext/present/present_execute.c:present_execute_copy()` calls that helper
  when the copy path executes.
- `Xext/present/present_scmd.c:present_check_flip()` rejects a flip when the
  Window's current pixmap is neither the screen pixmap nor Present's own flip
  pixmap. A manually Composite-redirected Window therefore does not take the
  ordinary window-flip path; its Present update is copied into the Window
  drawable. This supports observing the actual write through Damage rather
  than treating Present request acceptance as a content change.

Provisional policy now recorded in
`X11Libre/iris-proto:dev/spec/irisproto.md`:

- Initial subscription/viewable source produces a full-content generation.
- Non-empty Window source Damage marks dirty; callbacks are coalesced before
  starting a transform. The listener should use report-after-operation mode,
  subject to implementation validation.
- Present request acceptance/completion is not an independent generation
  trigger. For redirected Windows, the actual Present CopyArea write is the
  source change; Damage is the baseline notification.
- Initial profile uses a full-window transform into a fresh private destination
  for every published generation. Partial updates/copy-forward are deferred.
- Damage arriving during a transform belongs to a later source revision; it
  cannot modify the transform or destination already in flight.
- Backing-Pixmap replacement, size/storage-dimension changes, viewability
  resume, source Pixel Format/Image Description/alpha semantics changes, and
  transform-configuration changes require a fresh full generation.
- Move/stacking/clipping changes that do not alter source samples or storage
  dimensions remain Composite geometry, not content-generation triggers.
- Damage is not assumed to cover every driver-private or accelerated write.
  Supported paths must report such writes through Damage or a narrow internal
  dirty hook; otherwise Surface handoff is unsupported for that path.
- Source synchronization, internal-draw policy, child-window behavior,
  exact revision boundary, and complete DDX/glamor coverage remain open.

Spec commit: `d8331c150bee6840c99d5dbf51e31aa800d6cc62`
(`spec: define provisional Surface generation triggers`). The commit diff was
reviewed and contains only the intended insertion in §3.2.6. No wire opcodes,
request layouts, events, or Xserver implementation were added. Exact-head CI
workflow lookup did not yet return a run for this commit; do not treat this
revision as CI-verified until a matching run is observed.

No changes were made to `X11Libre/xserver`, its HDR feature branch, or PR
#4240.


Additional Damage-path spot checks at the same Xserver master HEAD:

- `glamor/glamor_compositerects.c` explicitly calls
  `DamageRegionAppend()` and `DamageRegionProcessPending()` because
  CompositeRects is not otherwise tracked by Damage.
- `glamor/glamor_xv.c` reports its written clip with
  `DamageDamageRegion()` after the GL draw.
- modesetting `dri2.c` reports the full front Pixmap after EGL buffer
  exchange; modesetting `driver.c` reports dirty secondary destination
  regions and processes them after the dirty synchronization path.
- Present's successful flip-to-copyback path also reports the update through
  `DamageDamageRegion()`; for a manually redirected Window, the ordinary
  Present flip eligibility check rejects the redirected backing Pixmap and
  the CopyArea path is used instead.

These examples show that several accelerated/driver paths explicitly
participate in Damage, but they are not an exhaustive audit of every glamor,
DRI3, DDX, or vendor-driver write path. The specification correctly leaves
coverage as a per-path support requirement rather than assuming Damage is
universally complete.


## 2026-12-02 — Surface source synchronization audit

Continued the Xserver master audit at
`366434b94001037a44f598a2fe084e2be297d524`:

- `glamor_block_handler()` calls `glamor_flush()`; the latter calls
  `glFlush()` when glamor has pending work. This submits commands but does
  not wait for GPU completion.
- The glamor X Sync fence wrapper also calls `glamor_flush()` before
  triggering the underlying Sync fence. It provides submission/ordering
  behavior, not a GPU-completion guarantee.
- `glamor_finish()` calls `glFinish()`, which waits for completion of the
  current GL context. It is a blocking whole-context operation and is not a
  suitable per-Surface-update default.
- `include/dri3.h` defines backend-provided `dri3_syncobj` operations for
  timeline point checks, sync-file fence export/import, signaling, and
  eventfd notification. Glamor's DRI3 syncobj implementation uses DRM
  syncobj transfer/import/export operations. Present's synchronized path
  consumes the syncobj interface. This is available only where the relevant
  DRI3/backend support exists; it is not a universal IRIS synchronization API.

The spec was refined in
`X11Libre/iris-proto:dev/spec/irisproto.md` by commit
`105d9d4b21eeecbbcba06a696c8d2f345544e1e2`:

- Do not treat Damage callback, `glFlush()`, glamor block-handler flush, or
  the current glamor X Sync fence wrapper as GPU completion.
- Do not use global blocking `glFinish()` as the routine Surface strategy.
- Prefer proven same-queue ordering for server writes followed by the
  transform; require an explicit backend fence for cross-queue or external
  writes.
- A narrow server-internal backend synchronization capability is a candidate;
  do not bind IRIS wire identity to a DRI3 syncobj XID or require Present.
- If source ordering and producer-fence export cannot be established, the
  affected Surface path is unsupported.

The commit diff was reviewed and contains only this synchronization
clarification in §3.2.6. No wire ABI or Xserver implementation was changed.
No exact-head workflow run or commit status was visible at the time of this
update; this spec revision is not yet CI-verified.


## 2026-12-02 — Native-fence and Damage listener refinement

Further source audit at Xserver master
`366434b94001037a44f598a2fe084e2be297d524` refined two details.

### Existing glamor asynchronous completion fence

- `glamor_egl_flush_fence_fd()` in `glamor/glamor_egl.c` checks
  `EGL_ANDROID_native_fence_sync` and `EGL_KHR_fence_sync`, makes the
  glamor context current, creates an EGL native fence, calls `glFlush()`
  to submit it, and exports it through `eglDupNativeFenceFDANDROID()`.
  The resulting sync_file FD signals after the GL work preceding the fence
  completes. This is different from treating `glFlush()` alone as
  completion.
- The helper is exported in `include/glamor.h`. The modesetting DDX loads
  it dynamically and `ms_present_flush_fenced()` uses it for fenced
  Present copies. If it is unavailable or fails, that Present caller falls
  back to `glamor_finish()`/`glFinish()`, a blocking whole-context wait.
- Modesetting only advertises Present explicit-sync capability when glamor
  exposes the helper and its DRI3 timeline syncobj support is available.
  The native-fence export helper itself is based on EGL native-fence
  extensions and is not intrinsically the same thing as DRI3 timeline
  syncobj support.
- This provides a concrete non-blocking fence for work ordered in glamor's
  own EGL/GL context. It does not automatically order client DRI3 queues,
  other GL contexts, video engines, or driver-private writes before that
  fence. Those require an imported/acquire dependency or another
  backend-proven ordering guarantee.
- Xserver currently has the EGL native-fence export helper, but the audit
  found no corresponding use of EGL native-fence import/wait for IRIS-style
  source acquire. That path and its backend capability still need
  investigation. Do not claim external queue wait support based solely on
  the export helper.
- Consequence: the spec now distinguishes bare `glFlush()` (submission
  only) from an exported EGL native fence (asynchronous completion of
  preceding work in that context). It retains the rule against routine
  `glFinish()` and does not make DRI3 XIDs or Present part of IRIS wire
  semantics.

Spec commit: `c651b78a34ea84cf52381fec3e64f20ebefcc4c2`
(`spec: refine glamor native-fence synchronization model`).

### Damage callback re-arm semantics

- `DamageReportNonEmpty` accumulates damage and invokes the callback only
  when its accumulated region transitions from empty to non-empty. It does
  not clear/re-arm the region after callback.
- If IRIS uses this level only as a dirty hint, its callback must set the
  pending dirty state and call `DamageEmpty()` before returning, or later
  damage can fail to schedule another update. Alternatively use
  `DamageReportRawRegion` and own all coalescing state in IRIS.
- `DamageSetReportAfterOp(TRUE)` controls callback timing after wrapped
  drawing operations; it does not change the report-level accumulation
  semantics.
- `DamageDrawInternal()` is used in the current tree by the software
  sprite/cursor path. Non-internal Damage listeners are intentionally
  suppressed while that internal-draw scope is active, which is appropriate
  for excluding cursor overlay drawing from Window source content, but this
  policy must be considered when validating other internal drawing paths.
- The Damage implementation explicitly documents that Window Damage includes
  damage to children. This may cause conservative extra dirty notifications
  for a parent Surface whose own backing samples did not change; the initial
  full-transform profile can tolerate false positives, but this should be
  revisited if update cost becomes material.
- `damageSetWindowPixmap()` moves Window-registered Damage listeners from
  the old backing Pixmap to the replacement Pixmap. Window destruction
  destroys its registered Damage objects.

Spec commit: `7fb14d8f2ff152b511c3e192889b15b9f711f06b`
(`spec: define Damage listener rearm semantics`). Diff reviewed; it contains
only the intended addition in §3.2.6. Latest branch status at this check:
58 commits ahead / 0 behind master. No exact-head workflow run or commit
status was visible for this revision, so it is not CI-verified.

No Xserver source, HDR branch, or PR #4240 was changed.


Follow-up spec clarification: commit
`7182e10a975225a47a2fe4e2fcfba5c6daadb98e` records that Xserver Window
Damage may include child-Window changes. Such notifications can conservatively
schedule an unnecessary parent Surface refresh, but must not cause child
pixels to be included in the parent Surface. Full-window transform v1 can
tolerate the false positives; backing-Pixmap-only tracking is a possible
future optimization if registration can be maintained safely across
`SetWindowPixmap`.


## 2026-12-02 — External producer-fence import and immutable source snapshot boundary

Continued the source-synchronization investigation against
`X11Libre/xserver:master` at
`366434b94001037a44f598a2fe084e2be297d524`, and checked the relevant
Khronos EGL and Linux dma-buf synchronization specifications.

### EGL native-fence import candidate

- `EGL_ANDROID_native_fence_sync` supports importing a `sync_file` FD
  through `eglCreateSyncKHR()` with the
  `EGL_SYNC_NATIVE_FENCE_FD_ANDROID` attribute. EGL takes ownership of
  the supplied FD; the caller must not use it after successful creation.
- To order later transform work in the current EGL client API context without
  blocking the calling thread, the backend also needs
  `EGL_KHR_wait_sync` / `eglWaitSyncKHR()` or EGL 1.5 core
  `eglWaitSync()`, plus server-wait support from the bound client API.
  This is distinct from `eglClientWaitSyncKHR()`, which blocks the
  caller.
- The EGL specification permits a server-side wait to be implemented by the
  CPU or GPU; the API does not guarantee a hardware-only wait or a
  non-blocking Xserver implementation thread.
- Source search in the audited Xserver tree found only glamor native-fence
  export (`glamor_egl_flush_fence_fd()`). There is no existing
  corresponding import/wait implementation for IRIS source acquire. This is
  therefore a concrete implementation candidate, not an existing capability.

### Important source-write race

An acquire fence only orders the transform after the producer work represented
by that fence. It does not prevent later producer work in another context or
queue from modifying the same backing storage while the transform reads it.
A correct immutable snapshot needs both:
1. all writes belonging to the selected source revision ordered before the
   snapshot read; and
2. later writes prevented from mutating that storage until the snapshot read
   has completed, or the source must already be an immutable version.

Buffer/Pixmap references protect object lifetime, not content against concurrent
writes.

Linux dma-buf sync-file ioctls provide useful pieces:
- `DMA_BUF_IOCTL_EXPORT_SYNC_FILE` with `DMA_BUF_SYNC_READ`
  snapshots current writer dependencies;
- `DMA_BUF_IOCTL_IMPORT_SYNC_FILE` with `DMA_BUF_SYNC_READ`
  inserts a read fence so subsequent implicitly synchronized writers wait for
  it.

However, the export/import pattern is not atomic. Kernel documentation
explicitly requires userspace serialization against concurrent submissions
for that pattern. It cannot be assumed to provide a race-free snapshot
boundary for arbitrary X11 clients or explicit-sync producers. Any backend
proposal must prove the required serialization for the actual producer path;
otherwise that Surface path is unsupported.

Spec update:
- `X11Libre/iris-proto:dev` commit
  `3c636f7d781956625ca154b4510e20ecbd17a2bf` records the EGL import/wait
  candidate, its limits, the two-sided source-snapshot requirement, and the
  dma-buf export/import caveat.
- Follow-up formatting-only commit:
  `24284e97d2e73bafa395da35f3813baaa527e38c`.
- Final diff was reviewed; both commits touch only
  `spec/irisproto.md`. No wire opcodes/layouts, Xserver source, HDR
  implementation branch, or PR #4240 were changed.
- `iris-proto:dev` is 60 commits ahead / 0 behind master. Exact-head
  workflow-run lookup and combined commit status returned no runs/statuses for
  `24284e97d2e73bafa395da35f3813baaa527e38c`; this head is not
  CI-verified.

Next design question: identify which real Xserver producer paths can provide
both revision-completion and write-exclusion/serialization guarantees, rather
than merely exporting a one-shot completion fence.


## 2026-12-02 — CompositeNameWindowPixmap writable-alias risk

A further read-only audit of Xserver master
`366434b94001037a44f598a2fe084e2be297d524` found a potential
external writer path for a manually redirected Window's backing Pixmap.

### Composite naming is not redirect-owner-exclusive

`SingleCompositeNameWindowPixmap()` in
`Xext/composite/compext.c`:
- checks the caller's Window attribute access and that the Window is viewable
  and Composite-redirected;
- obtains the current `GetWindowPixmap()`;
- applies the ordinary XACE resource-creation check;
- increments the Pixmap refcount and installs a Pixmap resource for the
  requesting client.

It does not compare the requesting client with the owner of the effective
Composite manual-redirection registration. Thus the same backing Pixmap may
be exposed through resource aliases belonging to clients other than the
redirect owner (subject to normal XACE policy). A Pixmap ref protects object
lifetime but does not make the underlying storage read-only.

### DRI2 Pixmap-drawable path

The modesetting DRI2 source has a concrete path worth treating as a potential
direct writer:
- `ms_dri2_create_buffer2()` uses `get_drawable_pixmap()` for
  `DRI2BufferFrontLeft`. For a Window this resolves to
  `GetWindowPixmap()`; for a Pixmap drawable it resolves to that
  Pixmap itself.
- DRI2's `validDrawable()` accepts both Window and Pixmap drawables.
- `send_buffers_reply()` suppresses the real FrontLeft buffer only
  when the drawable is a Window. It does not suppress FrontLeft for a Pixmap
  drawable.
- Consequently, a client that has a Composite-named backing Pixmap can
  potentially request that Pixmap through the DRI2 Pixmap-drawable path and
  receive the FrontLeft buffer metadata/name for direct rendering.

This establishes a plausible external write route for the modesetting DRI2
path. It is not yet a complete cross-driver audit, nor proof that every
possible direct write is reported through Damage. Other DDX/DRI2 implementations
and DRI3/GLX pixmap behavior still need inspection.

### Design consequence

The Context owner's ownership of Composite manual redirection does not imply
exclusive write ownership of the source Pixmap. The initial IRIS profile
must not assume that the source remains stable during a snapshot or that
Damage observes writes through externally exposed aliases. It must either
establish/enforce write exclusion and serialization (including aliases or
buffer exports created before subscription), or integrate a proven
synchronization and dirty-reporting path for those writers. Otherwise the
affected source path is unsupported. Do not treat refcounting or XID
invalidation as write exclusion.

Spec commit:
`X11Libre/iris-proto:dev` commit
`0542d9e27eb539f05381120146585ae9f70663ec` records this provisional
writable-alias risk and the requirement to audit/enforce source write
exclusion. The diff was reviewed and changes only `spec/irisproto.md`.
No Xserver implementation, HDR feature branch, or PR #4240 was changed.
The exact-head workflow lookup and combined status returned no CI runs or
statuses for this commit; it is not CI-verified.


### Follow-up: DRI3 can export the named backing storage

Further inspection of Xext/dri3/dri3_request.c found that
proc_dri3_buffer_from_pixmap():
- looks up the client-owned Pixmap resource with DixWriteAccess;
- calls dri3_fd_from_pixmap() for the underlying Pixmap;
- sends the resulting storage FD to the client.

A Composite-named Window Pixmap is exactly such a client-owned Pixmap
resource. Where the DDX implements the export hook, a client can retain a
handle to the same backing storage independently of the Pixmap XID. Actual
GPU write usage depends on import format/modifiers/API/driver, but the
server cannot treat the exported FD as read-only or revoke it by invalidating
the XID.

The spec was extended in X11Libre/iris-proto:dev commit
e0b60b448c6d92fcc21b0f2db6defc6ff68ee656 to record this DRI3
storage-export path. Its diff adds only the DRI3 paragraph to
spec/irisproto.md. This commit is also not CI-verified; no matching
workflow run or combined status was returned.


## 2026-12-02 — IRIS writable-alias follow-up status

Latest `iris-proto:dev` HEAD is
`c9f290b900396577f03fabd1f492e08945409551` (64 commits ahead / 0 behind
master). The latest commits this session record EGL native-fence import
semantics and the two-sided source-snapshot requirement, Composite named
Pixmap writable-alias risk, and DRI3 BufferFromPixmap FD export. The final
diffs were reviewed; only `spec/irisproto.md` changed. A formatting-only
follow-up removed an extra blank line. No matching CI workflow runs or
combined statuses were returned for the exact latest head; it is not
CI-verified.

Current key design blocker: Composite redirection ownership does not provide
exclusive write ownership of the Window backing Pixmap. CompositeNameWindowPixmap
can expose it to other clients; DRI2 Pixmap drawables and DRI3 BufferFromPixmap
can expose underlying storage to clients. Need to decide whether IRIS should
enforce exclusive/read-only backing-pixmap access during subscription (and
account for pre-existing aliases/FD exports), or explicitly restrict Surface
support to producer paths with independently proven synchronization and
dirty tracking. No implementation approach has been selected.


## 2026-12-02 — Candidate IRIS source-Pixmap write protection

Further inspection confirmed that Xserver's XACE resource-access mechanism
can mediate client access to Pixmap aliases: dixLookupResourceByType() calls
XaceHookResourceAccess() for each client resource lookup, passing the
resource value and requested access mask. XaceRegisterCallback() can attach
an in-tree callback to XACE_RESOURCE_ACCESS; the resource record includes
client, resource type/value, and access_mode. This provides a plausible
internal enforcement point for a read-only source Pixmap, subject to callback
ordering and compatibility review.

A candidate (not approved) initial-profile strategy is now recorded in
iris-proto spec §3.2.6:
- Track sticky per-Pixmap exposure for the lifetime of the backing storage.
- Reject subscription if the current source Pixmap was already named/exported;
  deleting the XID cannot revoke a previously exported FD/driver handle.
- On successful subscription, mark the source Pixmap read-only for
  client-visible aliases: allow reads, deny access masks containing
  DixWriteAccess. This blocks DRI3 BufferFromPixmap, DRI2 GetBuffers and
  ordinary drawable writes through those aliases.
- Keep the old source protected until in-flight source reads are quiescent;
  protect replacement storage before it becomes the new source, and suspend
  if the replacement was already exposed.
- Audit every alias/export path, XACE callback ordering, and compatibility
  effects before adopting this approach.

Latest spec commits:
- fa42a1f9be1eb8d599a47a440a5f52c59c162e47 — candidate write-protection
  strategy.
- 5b573bf8b6903c659bbf64596da4e270ecaee6ed — formatting-only cleanup.
Latest iris-proto:dev HEAD is 5b573bf8b6903c659bbf64596da4e270ecaee6ed,
66 commits ahead / 0 behind master. Exact-head workflow lookup and combined
status returned no CI runs/statuses; this head is not CI-verified. No Xserver
source, HDR feature branch, or PR #4240 was changed. The write-protection
approach remains a candidate only, not an owner-approved decision.


## 2026-12-02 — XACE enforcement feasibility and Composite semantics

The Composite protocol documentation confirms that NameWindowPixmap is
valid when a Window is redirected by any client; it is not restricted to the
manual-redirection owner. This is intentional protocol behavior, not merely
an omitted owner check. Spec clarification committed as
0cd29a051d2035bc5b2f123706214fb7c4bdc3e9.

XACE source audit:
- dixLookupResourceByType() and dixLookupResourceByClass() invoke
  XaceHookResourceAccess() for client resource lookups.
- dixLookupDrawable() delegates to dixLookupResourceByClass(), so DRI2's
  Pixmap drawable lookup passes through the same resource-access hook.
- DRI3 BufferFromPixmap explicitly requests DixWriteAccess.
- XaceRegisterCallback(XACE_RESOURCE_ACCESS, ...) is available to in-tree
  modules. The callback receives the resource type/value and access mask.
- The callback list invokes every callback; it does not short-circuit on a
  prior failure. A new callback must set a failure status when denying access
  and must never clear a failure set by another callback.

This makes a per-Pixmap read-only access policy technically plausible without
changing public ABI: allow read accesses and deny accesses containing
DixWriteAccess for an IRIS-protected backing Pixmap. It would block DRI3
BufferFromPixmap and DRI2 GetBuffers paths that request write access, as well
as core writes through the named Pixmap alias. However, the Composite
PanoramiX/Xinerama NameWindowPixmap path constructs per-screen Pixmap
resources separately from SingleCompositeNameWindowPixmap and does not use
that helper's XACE create-access call. Any sticky exposure tracking must
explicitly cover both paths; do not assume one helper sees every alias.

The strategy remains a candidate only. Still required: audit all alias/export
paths and DDX-specific access, validate callback ordering with Security/SELinux
hooks, assess GLX texture-from-pixmap and other read-only consumer compatibility,
and define handling of old aliases/FDs and source replacement/quiescence.

Latest iris-proto:dev HEAD remains
0cd29a051d2035bc5b2f123706214fb7c4bdc3e9 (67 commits ahead / 0 behind master).
Exact-head workflow lookup and combined status returned no CI runs/statuses;
not CI-verified. Only spec/irisproto.md changed in this session; Xserver source,
feature/hdr-color-management, and PR #4240 remain untouched.


## 2026-12-02 — Sticky write-access tracking refinement

The candidate source-protection text in iris-proto §3.2.6 was refined in
commit 0f230055868051d2380dc8e807dc594128c0a65f:
- A pre-existing Composite-named alias that has only been used for reads need
  not itself block subscription.
- Track a sticky per-Pixmap indication when any client receives
  write-capable access to that backing storage. The indication survives XID
  destruction because exported FDs/driver handles may outlive the alias.
- Subscription fails if write-capable access was already granted; otherwise
  mark the source Pixmap read-only and deny client resource accesses containing
  DixWriteAccess. This blocks future DRI3 BufferFromPixmap, DRI2 GetBuffers,
  and core writes through the alias while retaining read-only access.
- Track aliases from both Single and PanoramiX Composite naming paths. Protect
  replacement pixmaps before publishing them and keep old sources protected
  until in-flight reads finish.

This remains a candidate, not an approved implementation decision. The exact
latest iris-proto:dev HEAD is 0f230055868051d2380dc8e807dc594128c0a65f,
68 commits ahead / 0 behind master. Exact-head workflow lookup and combined
status returned no CI runs/statuses; not CI-verified. Only spec/irisproto.md
changed; Xserver source and PR #4240 remain untouched.


## 2026-12-02 — Provisional source-revision boundary

The spec now records a provisional private-snapshot-copy boundary in
iris-proto commit 465f1f6e17db8d75ee2f954f5a0da373b948b1b1:
- Damage is only a dirty notification; it is neither a completion fence nor
  the source-revision boundary.
- Once dirty work is coalesced, copy the current backing Pixmap into a fresh
  private snapshot Pixmap. The copy's position in the source-writer command
  order defines the revision boundary. Transform only from that private
  snapshot, never from the live Window backing Pixmap.
- If source writers and snapshot copy share one ordered queue, earlier writes
  precede the copy and later writes follow its source read. Synchronous
  software copies similarly finish before subsequent server requests.
- A separate asynchronous DDX queue requires two-sided serialization: wait
  for prior writes and prevent later writes from overlapping the snapshot
  read. A one-way acquire fence is insufficient; unsupported if the backend
  cannot prove this.
- Further Damage after the copy is queued belongs to a later revision and
  schedules another private snapshot. Never mutate a snapshot already being
  transformed. Every source writer must report through Damage or a narrow
  dirty hook; DamageReportNonEmpty callbacks must call DamageEmpty() to re-arm.

This remains provisional pending a complete audit of every in-tree and
supported DDX writer queue and Damage path. Latest iris-proto:dev HEAD is
465f1f6e17db8d75ee2f954f5a0da373b948b1b1 (69 commits ahead / 0 behind master).
Exact-head workflow lookup and combined status returned no CI runs/statuses;
not CI-verified. Only spec/irisproto.md changed; Xserver source and PR #4240
remain untouched.


## 2026-12-02 — DRI2/Present redirected-Window direct-write audit

Read-only audit of Xserver master found that ordinary DRI2/Present Window
rendering does not hand the Composite backing Pixmap directly to the client:
- DRI2 GetBuffers suppresses the real FrontLeft buffer for Window drawables.
- DRI2CanFlip() rejects a Window when its current GetWindowPixmap() differs
  from the root Window's Pixmap; a manually redirected Window therefore
  cannot use the ordinary DRI2 flip path.
- DRI3 Present's flip check likewise rejects a Window whose current Pixmap is
  neither the screen Pixmap nor Present's flip Pixmap.
- Those paths copy client-rendered buffers into the redirected Window through
  server-side drawing operations such as CopyArea. The modesetting DRI2
  CopyRegion path and Present copy path both use server-side drawing.

This narrows the currently identified direct-writer route to a Composite-named
Pixmap alias: DRI2 Pixmap drawables and DRI3 BufferFromPixmap can expose that
storage. If the alias path is made read-only, ordinary DRI2/Present Window
updates are server-mediated. Glamor operations are expected to be ordered on
the screen's glamor context and reported through Damage; all DDX, non-glamor
acceleration, video, and internal drawing paths still need a full audit.

Spec commit f5db17eac3db3472bc06a99075806ad2523f28e5 records this narrowing.
Latest iris-proto:dev HEAD is f5db17eac3db3472bc06a99075806ad2523f28e5,
70 commits ahead / 0 behind master. Exact-head workflow lookup and combined
status returned no CI runs/statuses; not CI-verified. No Xserver source,
feature/hdr-color-management, or PR #4240 was changed.


## 2026-12-02 — Damage after-submit contract and EXA audit

The spec now requires the IRIS Damage listener to set
DamageSetReportAfterOp(TRUE), so wrapped operations notify it after rendering
commands have been submitted. Manually reported paths must call
DamageRegionProcessPending() after submission. This is only a submission-order
boundary, not GPU completion. Commit d03fa833fa9821c44632f9c1644855216db67da5
records the rule; 060377b88c8979a5c795ef4ff51c2cd2f5d3014f fixes its paragraph
formatting.

Additional EXA/Damage audit:
- damage.h documents DamageRegionAppend() before submitting rendering commands
  and DamageRegionProcessPending() directly after submission.
- DamageSetReportAfterOp(TRUE) stores damage until ProcessPending; it does not
  wait for GPU completion.
- EXA classic and mixed paths set reportAfter on their own Damage objects for
  operation-accurate migration tracking.
- EXA's exaMarkSync()/exaWaitSync() provide driver MarkSync/WaitMarker
  completion for CPU access to asynchronous drawing; this is a screen-level
  completion mechanism, not a generic per-Pixmap fence export.
- EXA accelerated operations can be ordered by the DDX's engine submission
  path; the IRIS snapshot copy must use that same ordered path or use a
  completion wait before a synchronous CPU snapshot. Driver-specific ordering
  still needs proof.
- DamageDamageRegion() is documented as compatibility-only and should not be
  used by IRIS. Use the Append/ProcessPending contract for manual DDX paths.

Latest iris-proto:dev HEAD is
060377b88c8979a5c795ef4ff51c2cd2f5d3014f (72 commits ahead / 0 behind master).
Exact-head workflow lookup and combined status returned no CI runs/statuses;
not CI-verified. Only spec/irisproto.md changed; Xserver source and PR #4240
remain untouched.


## 2026-12-02 — Direct-writer, PanoramiX and DDX audit follow-up

Source audit was performed against current X11Libre/xserver:master
366434b94001037a44f598a2fe084e2be297d524.

### Direct writer routes through named Composite Pixmaps

- DRI3 BufferFromPixmap in Xext/dri3/dri3_request.c looks up the Pixmap with
  DixWriteAccess and exports the backing storage FD. That FD can outlive the
  Pixmap XID. Exposure must be recorded when export succeeds and new exports
  denied while the Pixmap is an active IRIS source.
- ProcDRI2GetBuffers() in Xext/dri2/dri2ext.c uses
  DixReadAccess | DixWriteAccess. send_buffers_reply() suppresses
  DRI2BufferFrontLeft for Window drawables but does not suppress it for Pixmap
  drawables. A Composite-named backing Pixmap can therefore be exposed through
  the DRI2 Pixmap-drawable path. Mark exposure only when the returned buffers
  include FrontLeft for a Pixmap drawable; do not block unrelated server-side
  DRI2CopyRegion operations.
- The GLX DRI2 loader in Xext/glx/glx_dri/glxdri2.c calls DRI2GetBuffers()
  directly and independently filters FrontLeft for Window drawables, but not
  Pixmap drawables. Thus normal GLX rendering to a redirected Window does not
  receive its backing Pixmap, while a GLXPixmap used as a draw target can
  expose its Pixmap to a direct renderer.
- DoCreateGLXPixmap() in Xext/glx/glxcmds.c uses DixAddAccess, but GLXPixmap
  creation alone is not write exposure: GLX texture-from-pixmap can be
  read-only. The GLX MakeCurrent path resolves draw and read drawables
  separately through __glXGetDrawable(). A role-aware check at the draw-target
  call site can mark/reject writable Pixmap use while preserving read-only
  texture-source use. Prior draw-target use must leave sticky exposure state
  even after GLX context and XID destruction.
- Render Pictures cache their underlying pDrawable, but Render destination
  operations are server-mediated. Damage wraps Composite/Glyphs; other Render
  primitives must use their explicit fb/EXA damage paths. They are source-write
  paths to audit, not direct FD exports.

### XACE is enforcement, not an exact grant ledger

- DIX calls XaceHookResourceAccess() before returning a resource lookup.
  AddCallback() prepends to the callback list and CallCallbacks() invokes
  every callback, so callback order is reverse registration order.
- An XACE callback can therefore observe a DixWriteAccess attempt before a
  later-registered Security/SELinux callback denies it. A sticky bit set there
  records attempted access, not necessarily a grant. This is safe but can
  reject subscriptions unnecessarily.
- If exact exposure accounting is needed, prefer a narrow DIX
  post-XACE-success observer or producer-specific notification after a
  successful DRI3 export, DRI2 FrontLeft reply, or GLX MakeCurrent draw-target
  use. A blanket ban on all Pixmap DixWriteAccess is too broad: core drawing,
  Render, and DRI2CopyRegion are server-mediated and can remain supported
  when Damage and backend queue ordering are proven.

### Composite naming and actual PanoramiX constraints

- SingleCompositeNameWindowPixmap() explicitly calls the XACE DixCreateAccess
  hook before adding its X11_RESTYPE_PIXMAP alias.
- The PanoramiX naming path instead creates per-screen X11_RESTYPE_PIXMAP
  resources via AddResource() and an outer XRT_PIXMAP resource containing a
  PanoramiXRes. It does not call the Single helper's XACE create hook. Future
  PanoramiX integration must track each underlying Pixmap pointer and
  per-screen resource access, not only the outer logical XID.
- More importantly, actual legacy PanoramiX multi-screen mode is incompatible
  with the intended RandR/direct-rendering model in current Xserver master:
  DRI2ExtensionInit(), dri3_extension_init(), and present_extension_init()
  return without registering those extensions when PanoramiXIsEnabled(); the
  Xorg DRI initializer also refuses direct rendering. Multi-screen
  xf86RandR12Init() returns without initializing RandR (the one-screen case
  disables PanoramiX instead).
- Therefore do not equate IRIS's one-logical-screen model with enabling the
  PanoramiX extension. The initial target should be one ordinary X ScreenRec
  with its RandR outputs and PanoramiX disabled. Actual PanoramiX multi-screen
  support remains deferred and requires separate integration work.

### Damage and backend support envelope

- DamageDamageRegion() internally performs Append then ProcessPending.
  Existing callers include glamor Xv after GL drawing, exaPixmapDirty(),
  Composite geometry/repaint bookkeeping, Present flip completion, XDamage
  client requests, and xf86 rotation. Several are conservative/geometry
  notifications rather than source writes.
- Explicit in-tree Append/ProcessPending paths include fb software
  trapezoids/triangles, EXA CompositeRects, glamor CompositeRects, DRI2 PRIME
  copy damage, modesetting dirty-pixmap copies, and modesetting DRI2
  front-buffer damage. EXA trapezoids/triangles route their final destination
  write through CompositePicture; fb software trap writes report directly.
  The Damage layer wraps ordinary GC operations and Render Composite/Glyphs.
- Damage may include child-window damage, Composite border-clip/CopyWindow
  geometry regions, and explicit XDamage client regions. Treat it as a
  conservative dirty hint; false-positive full refreshes are acceptable in
  the initial profile.
- Software fb is synchronous where the relevant paths are Damage-covered.
  Glamor writes and snapshot copies on the same screen GL context are ordered;
  glamor_egl_flush_fence_fd() exports a native-fence sync_file for prior work
  in that context. Cross-context/queue use needs fence import/wait or another
  proven two-sided dependency; no generic IRIS EGL-fence import/wait path was
  found.
- EXA requires same ordered driver queue or a CPU snapshot after
  exaWaitSync()/WaitMarker. This is screen-wide completion, not a per-Pixmap
  fence. Vendor/private DDX and video-engine paths remain unsupported until
  both dirty reporting and synchronization are proven.

Latest X11Libre/iris-proto:dev HEAD is
a7553d005d2464e4932c9df303349c1ad1b3c6c7, 76 commits ahead / 0 behind
master. The latest commit records the XACE callback-order correction,
PanoramiX/RandR/DRI constraints, and provisional per-backend support envelope.
Exact-head workflow lookup and combined status returned no CI runs or
statuses; it is not CI-verified. Only spec/irisproto.md changed. No Xserver
implementation, feature/hdr-color-management, or PR #4240 was changed. The
feature branch remains 55 ahead / 2 behind Xserver master (merge base
ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8). All enforcement and backend
decisions above remain provisional; no wire layout or opcode was assigned.


### Damage API follow-up: direct reports and internal drawing

A further read-only audit found two details relevant to the listener contract:

- DamageReportDamage() invokes the callback of the specific Damage object
  directly; it does not defer through pendingDamage when
  DamageSetReportAfterOp(TRUE) is enabled. The XDamage client request calls it
  on the target's Damage object, so it can produce a dirty notification
  without changing pixels. Xephyr also calls it after a colormap update, but
  on its own internal screen-Pixmap Damage object created with a NULL report
  callback; that call does not notify other Damage listeners such as IRIS.
- DamageDrawInternal() is used in-tree by miSprite's software cursor path.
  It suppresses non-internal Damage listeners during cursor drawing. An IRIS
  listener intended to represent Window content without the cursor should use
  isInternal=FALSE. No other in-tree DamageDrawInternal() call sites were
  found.

The spec was clarified in iris-proto commit
6983ef10aa04a9f798456f9d57abae407d6e990a. Latest iris-proto:dev HEAD is now
6983ef10aa04a9f798456f9d57abae407d6e990a (78 commits ahead / 0 behind master).
Exact-head workflow lookup and combined status returned no CI runs/statuses;
not CI-verified. Only spec/irisproto.md changed; Xserver source and PR #4240
remain untouched.


### EXA and cursor contract refinements

The EXA audit was refined against include/exa.h and the in-tree EXA call sites:

- EXA core calls exaMarkSync() after ordinary accelerated operations. Drivers
  must additionally call it when their UploadToScreen() or DownloadFromScreen()
  callbacks are asynchronous. exaWaitSync() calls the required driver
  WaitMarker before CPU code relies on framebuffer contents.
- exaPixmapDirty() is not a generic DDX writer-notification API. It is an EXA
  internal helper used by EXA migration/glyph-cache paths to mark pixmap
  updates; it calls DamageDamageRegion(). It should not be presented as a
  substitute for a driver-specific source-writer hook.
- The IRIS Damage object should be created with isInternal=FALSE so the
  DamageDrawInternal() scope suppresses software cursor drawing. The only
  in-tree DamageDrawInternal() use is miSprite's software cursor path;
  hardware cursor planes are not Window backing-Pixmap content.

Spec commits after 6983ef10aa04a9f798456f9d57abae407d6e990a:
- d04f3d321c6b399380c90f7efbb1104d8a3b70ff — correct exaPixmapDirty() role.
- 7be40ce61ac72a10c5a4267c8407552adcf608de — clarify EXA MarkSync ownership.
- d44f9f0d21eba5e45c45bd67bed06baaf86facd1 — exclude internal software cursor damage.

Latest iris-proto:dev HEAD is d44f9f0d21eba5e45c45bd67bed06baaf86facd1,
81 commits ahead / 0 behind master. Exact-head workflow lookup and combined
status returned no CI runs or statuses; this head is not CI-verified. No
Xserver source changes were made.


## 2026-12-02 — IRIS direct-writer admission state machine and DRI3 multi-plane export

Continued the IRIS Surface source-exclusivity design in `X11Libre/iris-proto:dev`.
Current protocol-spec commit: `86b2dd30f3c406ab36e3911301c900cfdc5e155a`.
The branch is 82 commits ahead / 0 behind `master` (`f3dd6fc2909e1266cdf1baa4371e22c35008f718`).
Exact-head GitHub Actions workflow lookup and combined commit status returned no runs/statuses; this commit is not CI-verified.

Added spec §3.2.7 as a candidate, not an approved implementation contract:
- Storage-scoped, refcounted exposure record, shared by aliases of the same backing Pixmap/storage instance.
- States `AVAILABLE`, sticky `EXPOSED`, `PROTECTED`, and `DRAINING`; `SUSPENDED` belongs to the Window subscription rather than the storage record.
- Serialize Surface admission and direct-writer handoff: export-first makes the storage `EXPOSED` and subscription fails; admission-first protects storage and rejects the export before handing out a handle.
- On source replacement or revocation, stop new reads/publication and keep old source storage protected until accepted source reads are quiescent.
- Avoid a blanket XACE `DixWriteAccess` denial; keep server-mediated core/Render/DRI2 copy paths subject to Damage and queue-ordering guarantees.

Fresh Xserver source inspection at `master` HEAD `366434b94001037a44f598a2fe084e2be297d524` found an additional DRI3 export route not previously recorded:
- `DRI3BuffersFromPixmap` in `Xext/dri3/dri3_request.c` is a separate multi-plane export request, also performs `DixWriteAccess`, and sends one or more FDs before its reply. It must be gated like `BufferFromPixmap`; exposure becomes sticky after the first successful FD handoff, even if a later FD or reply fails.
- `DRI3BufferFromPixmap` similarly sends its FD before the reply; mark exposure when the FD handoff succeeds, not after reply completion.
- Both DRI2 `GetBuffers` and `GetBuffersWithFormat` use the common reply helper. A Pixmap drawable may receive `DRI2BufferFrontLeft`, while Window replies filter it. Mark or reject only when the Pixmap reply contains FrontLeft; do not blanket-block server-mediated `DRI2CopyRegion`.
- The GLX DRI2 loader calls the internal `DRI2GetBuffers()` helper directly, bypassing the DRI2 protocol reply helper. GLX MakeCurrent resolves draw and read drawables separately; the candidate hook therefore checks/marks only a direct-rendering Pixmap in the draw role before the driver MakeCurrent path. Read-role-only use, including read-only texture-from-pixmap, remains allowed. The common DRI2 helper itself cannot distinguish these roles.

Implementation details intentionally remain open: private-key placement, helper signatures, locking, exact error mapping, physical-storage identity across backend aliases/imports, and a complete audit of other direct exporters. No Xserver implementation or feature branch changes were made.

Current Xserver live comparison: `feature/hdr-color-management` is 55 ahead / 2 behind `master`, merge base `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`; PR #4240 remains untouched. The HDR branch and PR are not being changed as part of this protocol-spec work.

## 2026-12-02 — Per-screen IRIS Surface backend capability gate

Follow-up design commit on `X11Libre/iris-proto:dev`: `e633b9749b93e53656fc3e62f911b6a1236c82a4`.
The branch is now 83 commits ahead / 0 behind `master` (`f3dd6fc2909e1266cdf1baa4371e22c35008f718`). Exact-head Actions lookup and combined commit status returned no runs/statuses; this commit is not CI-verified.

Added candidate spec §3.2.8. Surface support is an end-to-end per-screen conjunction, not implied by Glamor/DRI3/EXA presence or one successful FP16 allocation. Required evidence is tracked independently:
- complete source-write dirty reporting;
- two-sided serialization of every source writer against the private snapshot read;
- complete direct-writer admission gates and detection of pre-existing writable exposure;
- runtime FP16 allocation/render/source-sampling support;
- descriptor/FD handoff and a producer fence covering the output generation;
- consumer release dependency import/queue ordering, or bounded safe quarantine;
- physical allocation lifetime and provider teardown/quiescence.

Fresh source confirmation at Xserver master `366434b94001037a44f598a2fe084e2be297d524`: `glamor_egl_flush_fence_fd()` in `glamor/glamor_egl.c` creates an EGL native fence, calls `glFlush()`, and exports a sync_file FD. No `eglWaitSyncKHR` or `EGL_SYNC_NATIVE_FENCE_FD_ANDROID` import/wait path was found in the current tree. The existing `glamor_egl_syncobj_supported()` probes DRI3 timeline syncobj support; it does not prove a compositor release-fence path. `exaWaitSync()`/`WaitMarker` remains screen-wide completion, not a generic per-Pixmap or release-fence mechanism.

Resulting support assessment remains deliberately conservative:
- MI/fb synchronous source writes can satisfy source ordering only for covered paths; this alone does not provide FP16 output allocation, compositor handoff, or release-fence lifetime.
- Glamor same-context ordering plus producer-fence export is a useful building block, but does not establish cross-queue dependencies or consumer release import/wait. Glamor alone does not yet prove the full asynchronous Surface contract.
- EXA requires driver-specific queue-ordering proof or CPU completion and additional coverage of asynchronous upload/download callbacks.
- Vendor/private DDX and video-engine paths remain unsupported until both dirty reporting and two-sided synchronization are proven.

No Xserver source, `feature/hdr-color-management`, or PR #4240 changes were made. A provider missing any required capability must not publish a new Surface generation; legacy Composite behavior and the independent non-Surface IRIS facilities remain unaffected.

## 2026-12-02 — Candidate DIX private attachment for IRIS storage records

Further read-only Xserver master audit at `366434b94001037a44f598a2fe084e2be297d524` led to iris-proto spec §3.2.9, commit `44784b49d807774b0fe8059bdc7ae5e0503b3da3`.
The `dev` branch is 84 commits ahead / 0 behind iris-proto `master` (`f3dd6fc2909e1266cdf1baa4371e22c35008f718`). Exact-head Actions lookup and combined status returned no runs/statuses; the commit is not CI-verified.

Source findings:
- `PixmapRec` already contains `devPrivates`; `PRIVATE_PIXMAP` is an existing screen-specific private type. A pointer-sized private key can attach the IRIS storage record without changing PixmapRec or ScreenRec layout. Screen/provider state can use `PRIVATE_SCREEN`.
- `dix/main.c` calls `InitExtensions()` before `PixmapScreenInit()` and root-window creation. `PixmapScreenInit()` computes `totalPixmapSize` from screen-specific Pixmap private size. `PRIVATE_PIXMAP` has no late-object fixup path, so the key must be registered during startup extension initialization and before any Pixmap objects exist; verify DDX startup does not allocate Pixmaps earlier.
- `dixFiniPrivates()` does not run per-key destructors. The private pointer needs explicit cleanup.
- DIX has `dixScreenHookPixmapDestroy()`, called only when the Pixmap is really destroyed (refcount reaches one), before `ScreenRec->DestroyPixmap()`. This is a candidate extension cleanup hook and avoids wrapping the DDX destroy proc. Accepted source reads should retain Pixmap references so this hook cannot run while they still need the Pixmap; backend-only references need their own retained storage lifetime.
- `PixmapShareToSecondary()` / `SetSharedPixmapBacking()` can make distinct Pixmap objects refer to shared physical storage; `PixmapRec::primary_pixmap` records one such relationship. The provider must propagate one storage identity/exposure record across these aliases or exclude them from Surface eligibility.

No Xserver source or HDR feature-branch changes were made. The private-key/hook design remains a candidate; startup registration ordering, per-screen hook lifecycle, and DDX/shared-backing behavior still need verification before implementation.

## 2026-12-02 — DRI2 PRIME shared backing is a separate Surface writer queue

Follow-up source audit at Xserver master `366434b94001037a44f598a2fe084e2be297d524` found a concrete use of the shared-Pixmap alias path:
- `DRI2UpdatePrime()` starts from `GetDrawablePixmap(pDraw)`, so for a redirected Window it can use the current Composite backing Pixmap. It calls `PixmapShareToSecondary()` and caches the secondary Pixmap while `primary_pixmap` still matches.
- modesetting `ms_dri2_copy_region2()` calls `DRI2UpdatePrime()` for a FrontLeft copy when the drawable screen differs from the DRI2 screen, then performs the server-mediated copy through the secondary-screen drawable.
- generic DRI2 `dri2_copy_region()` reports Damage on the original drawable after the driver copy returns. This confirms a dirty notification, but does not prove that the primary-screen IRIS snapshot queue is ordered after the secondary GPU write or that later writes cannot overlap the snapshot.

Added this explicit case to iris-proto spec §§3.2.8–3.2.9 in commit `430ecc026eb68ab1dd4e0beee0bfe56f1bd580dc` (branch `dev`, now 85 ahead / 0 behind master). Exact-head Actions/status lookup has not yet been refreshed for this commit.

Interpretation: this is a server-mediated writer, not a client-visible direct export, so it must not set the sticky `EXPOSED` state. It is nevertheless a distinct writer queue and a shared-storage alias: the storage record must cover both Pixmap objects, and the affected Window's Surface path must remain unsupported until the backend proves two-sided ordering across primary/secondary queues. Damage alone is not that proof.

No Xserver source or HDR feature-branch changes were made.

## 2026-12-02 — DRI2 PRIME Damage can precede GPU submission

Refined the DRI2 PRIME finding after reading the exact modesetting copy path. In `ms_dri2_copy_region2()`, the comment states that batch buffers are submitted later from the flush-callback chain, before the DRI2CopyRegion reply or swap event. The generic DRI2 `dri2_copy_region()` calls `DamageRegionAppend/ProcessPending` after the driver copy callback returns, so this Damage notification can occur before actual queue submission.

Updated iris-proto spec in commit `7bcab6201c2492463fe7746a11d16f017b5aea9d`:
- Source-write coverage now accepts a defined ordering point; if dirty notification precedes submission, the provider must defer snapshot scheduling until submission is guaranteed and establish the queue dependency.
- DRI2 PRIME Damage is only a dirty indication. It must not immediately launch a cross-queue snapshot; the provider must wait for the writer submission boundary and establish a two-sided primary/secondary dependency, or mark that Window's Surface path unsupported.

This reinforces that Damage is not a completion fence. No Xserver source changes were made.

Spec branch refresh after the DRI2 PRIME ordering clarification:
- Final content commit: `7bcab6201c2492463fe7746a11d16f017b5aea9d`; follow-up line-wrap-only commit: `681ea716ac4cf3bf7a73fd755076393f0606c9e8`.
- Current `X11Libre/iris-proto:dev` HEAD: `681ea716ac4cf3bf7a73fd755076393f0606c9e8`, 87 ahead / 0 behind master (`f3dd6fc2909e1266cdf1baa4371e22c35008f718`). Exact-head workflow lookup and combined status return no runs/statuses; not CI-verified.

## 2026-12-02 — DRI2 PRIME writer submission and native-fence boundary

Continued the IRIS Surface writer-ordering audit against Xserver
`master` HEAD `366434b94001037a44f598a2fe084e2be297d524`.

Confirmed source sequence:

- `hw/xfree86/drivers/video/modesetting/dri2.c`:
  `ms_dri2_copy_region2()` queues the GC `CopyArea` work and explicitly
  defers batch submission to the flush-callback chain.
- `Xext/dri2/dri2.c`: generic `dri2_copy_region()` invokes the DDX
  CopyRegion callback and immediately performs
  `DamageRegionAppend/ProcessPending` for PRIME. Damage therefore precedes
  the actual submission boundary.
- `hw/xfree86/drivers/video/modesetting/driver.c`:
  `msBlockHandler()` calls the previously installed BlockHandler first.
  With GLAMOR active, this is `_glamor_block_handler()`.
- `glamor/glamor.c`: `_glamor_block_handler()` calls
  `glamor_flush()`, which submits queued work. This is the normal later
  submission path, not a per-copy completion notification.
- `glamor/glamor_egl.c`:
  `glamor_egl_flush_fence_fd()` makes the screen's GL context current,
  creates an EGL native fence, calls `glFlush()`, and duplicates its
  sync_file FD. This can represent preceding work in that GL context.
  The current Xserver tree has no generic corresponding IRIS native-fence
  import/wait path for ordering a primary-screen snapshot against work on
  the secondary screen.

Updated `X11Libre/iris-proto:dev/spec/irisproto.md` with this exact
submission/fence distinction in §3.2.9:
- Commit `b45014650626323e97b56ac927514863f91f4a29`.
- Branch remains 88 commits ahead / 0 behind `master` at
  `f3dd6fc2909e1266cdf1baa4371e22c35008f718`.
- No exact-head CI workflow run was returned; this commit is not CI-verified.

Conclusion: the Damage callback must not trigger a cross-queue snapshot.
A viable DRI2 PRIME Surface path needs a provider/DDX integration point after
the secondary writer's GL flush and a proven dependency import/wait or other
two-sided ordering on the primary snapshot queue. Otherwise that Window's
Surface path remains unsupported. No Xserver source, feature branch, or PR
#4240 was changed. PR #4240 remains open and separate.

## 2026-12-02 — DRI2 PRIME pre-reply flush hook and reverse dependency

Continued the DRI2 PRIME audit against Xserver `master`
`366434b94001037a44f598a2fe084e2be297d524`.

New source-level findings:

- `Xext/dri2/dri2ext.c:299-325`: `ProcDRI2CopyRegion()` calls
  `DRI2CopyRegion()`, then queues the DRI2 round-trip reply with
  `X_SEND_REPLY_SIMPLE()`.
- `os/io.c:961-963`: `FlushClient()` calls the global `FlushCallback`
  immediately before writing buffered output to the client. This is a
  promising pre-reply hook: a DDX callback can drain pending DRI2 PRIME
  writes, flush the relevant GL context and export a fence before the client
  receives the round-trip reply.
- `os/WaitFor.c:198-200` calls `BlockHandler()` from
  `WaitForSomething()`; `dix/dispatch.c:589` calls `FlushAllOutput()`
  after processing the client slice. Therefore the ordinary BlockHandler
  chain is not itself proof that GL work has been submitted before the
  DRI2 reply is written.
- Search of the current Xserver tree found no GLAMOR/modesetting registration
  on the OS `FlushCallback`. The phrase "flush callback chain" in
  `ms_dri2_copy_region2()` remains unexplained by the visible OS callback
  registrations; do not assume it means the BlockHandler chain.
- `glamor_egl_flush_fence_fd(screen)` remains a producer-side building
  block: it inserts a native EGL fence in the current screen context,
  calls `glFlush()`, and returns a duplicated `sync_file` FD.
- Android/Khronos EGL sync documentation confirms that
  `EGL_ANDROID_native_fence_sync` imports a native fence FD into an EGL
  sync object and transfers FD ownership on successful creation;
  `EGL_KHR_wait_sync` provides a GPU-side wait. The current Xserver tree
  has no corresponding generic import/wait helper or wait-sync capability
  probe. A target-driver runtime check is required, especially across
  different GPUs.
- Existing GLAMOR DRI3 syncobj support imports a `sync_file` into a
  screen-local timeline syncobj and can export a timeline point back to a
  `sync_file`. Its import path falls back to CPU `poll()` if DRM import
  fails. This is useful infrastructure but does not itself queue a GPU wait
  in the IRIS snapshot context. Kernel DRM documentation describes syncobj
  sharing between DRM drivers and sync_file import/export; this makes a
  cross-driver bridge plausible, not guaranteed for every EGL implementation.
- DRI3 1.4 import is dispatched through the target drawable's Screen provider.
  `DRI3SetDRMDeviceInUse` remains a no-op/TODO for device-specific modifier
  negotiation, so DRI3 is not a turnkey multi-GPU provider solution.

Important additional correctness issue: producer-fence -> primary snapshot
wait is only one direction. If a later writer can modify the same shared
storage after the DRI2 reply while the primary snapshot is still reading it,
the primary-context wait does not order that later writer. The implementation
must either hold the DRI2 reply until snapshot-read completion, establish a
reverse dependency actually consumed by the next writer, or prove that
buffer rotation prevents same-storage reuse and serialize the next copy back
to shared front storage. Direct front-buffer writers and any paths bypassing
DRI2 must be excluded absent equivalent ordering. A per-screen pending-write
batch drained by `FlushCallback` can amortize producer flush/fence export,
but does not by itself solve this reverse dependency.

Updated `X11Libre/iris-proto:dev/spec/irisproto.md`:
- Commit `62201005826a2ebed65a784f74ade304fdaf0d44` identifies the
  pre-reply `FlushCallback` candidate and EGL native-fence import/wait path.
- Commit `f9ce07f36f9686fe52d20dacd443ea3038577bad` adds the required
  reverse-ordering condition for subsequent writers.
- Branch `dev` is 90 commits ahead / 0 behind Xserver master
  `f3dd6fc2909e1266cdf1baa4371e22c35008f718`.
- Exact-head GitHub Actions lookup returned no runs; these commits are not
  CI-verified.

No Xserver source, HDR implementation branch, or PR #4240 was changed.
PR #4240 remains separate and open. The DRI2 PRIME Surface path is still
unsupported pending proof of both ordering directions and actual DRI2 buffer
reuse semantics.

## 2026-12-02 — DRI2 PRIME two-way queue protocol candidate

Follow-up audit of the actual DRI2 buffer lifecycle at Xserver master
`366434b94001037a44f598a2fe084e2be297d524` refined the reverse-dependency
analysis:

- `ms_dri2_create_buffer2()` does not use a primary-screen drawable Pixmap
  as a secondary-screen FrontLeft buffer; if its Screen differs, it allocates
  a secondary-local Pixmap.
- For a server-side copy whose destination attachment is FrontLeft,
  `ms_dri2_copy_region2()` calls `DRI2UpdatePrime()`. That creates/reuses
  a secondary Pixmap alias of the primary Pixmap through
  `PixmapShareToSecondary()`, and the CopyArea destination is that alias.
- The PRIME `DRI2SwapBuffers()` path is the BackLeft -> FrontLeft blit path
  because `pPriv->prime_id` disables the scheduled-swap path.
- Therefore the normal client next-frame BackLeft rendering is on a
  separate Pixmap; the shared primary FrontLeft backing is modified by the
  server-mediated copy. This makes a non-blocking reverse dependency
  plausible, but only for the audited DRI2 PRIME path.

Candidate protocol per storage identity:
1. Before queuing the next server-side CopyArea into shared FrontLeft, import
   and enqueue a GPU wait in the secondary GL context for the previous
   primary snapshot-read completion fence.
2. Queue CopyArea and mark the shared storage as pending writer work.
3. At a newly registered DDX `FlushCallback` (pre-client-output hook),
   flush the secondary context and export one writer fence for the pending
   batch; associate it with every affected storage record and queue primary
   snapshot work after that fence.
4. After the primary snapshot has copied the source into private storage,
   export a completion fence and retain it as the release dependency for the
   next server-side FrontLeft copy.

This permits client rendering into BackLeft while the primary snapshot reads
FrontLeft, then orders the next FrontLeft copy after snapshot completion.
The reverse wait must be inserted in `ms_dri2_copy_region2()` before
`CopyArea`, not at the pre-reply callback after the write was queued.
A per-screen batch can amortize writer fence export. It does not cover
direct/other writers to the shared primary backing or paths bypassing this
DDX context; those must be audited and either use the same release dependency
or be excluded. Buffer reallocation, alias replacement, FrontLeft versus
FakeFrontLeft, and every writer to the shared storage remain audit items.

Spec updated in `X11Libre/iris-proto:dev/spec/irisproto.md`:
- Latest commit: `bd42f539e4aab034863bee941580c7cdc7f1b155`.
- Branch HEAD verified as that commit; 91 commits ahead / 0 behind Xserver
  master `f3dd6fc2909e1266cdf1baa4371e22c35008f718`.
- Exact-head workflow lookup returned no runs; not CI-verified.

No Xserver source, HDR implementation branch, or PR #4240 was changed.
The DRI2 PRIME Surface path remains a candidate only until the two-way fence
helpers and all writer paths are audited/implemented and tested.


## 2026-12-02 — DRI2 PRIME writer-path and lifetime audit

Refreshed current repository heads:
- `X11Libre/xserver:master` = `366434b94001037a44f598a2fe084e2be297d524`.
- `X11Libre/iris-proto:dev` was `bd42f539e4aab034863bee941580c7cdc7f1b155` at audit start; audit documentation is now at `c95e1f8bec50ccde4fae82dbd5725c966479154f`.
- No Xserver source changes were made.

Writer-path coverage established for the in-tree modesetting DRI2 PRIME case:
- The only in-tree caller of `DRI2UpdatePrime()` is modesetting `ms_dri2_copy_region2()`, reached through generic DRI2 callback dispatch. The only other `PixmapShareToSecondary()` caller is RandR's separate shared-scanout path.
- `ms_dri2_copy_region2()` redirects only a cross-Screen destination attachment `DRI2BufferFrontLeft` through `DRI2UpdatePrime()`. `FakeFrontLeft` remains secondary-local; copies *to* FrontLeft from FakeFrontLeft are covered because the destination is FrontLeft.
- In-tree FrontLeft copy producers converge on `DRI2CopyRegion()`: client CopyRegion, FakeFrontLeft initialization, FakeFrontLeft-to-FrontLeft swap-completion copy, and PRIME BackLeft-to-FrontLeft blit. PRIME swap uses the blit path because `pPriv->prime_id` disables scheduled swap.
- RandR shared-scanout uses a different primary/secondary Pixmap pair and the `PixmapStartDirtyTracking()` / `PixmapSyncDirtyHelper()` path. It is not the DRI2 redirect backing and must not be conflated with it.
- This is bounded to in-tree modesetting DRI2. Vendor/private DDX and out-of-tree writers are not proven safe.

Lifecycle findings / remaining checks:
- DRI2 caches the alias by `primary_pixmap` pointer and unshares/destroys/recreates it when the pointer changes.
- When a redirect Pixmap's dimensions/depth no longer match, `DRI2UpdatePrime()` allocates a replacement and updates `pPriv->redirectpixmap` after `ReplaceScanoutPixmap()` succeeds; the inspected path does not visibly detach/destroy the old redirect Pixmap before overwriting that pointer. This needs a separate lifecycle review.
- DRI2 drawable teardown directly destroys the cached primary and secondary Pixmaps. Exact DDX cleanup behavior and in-flight GPU lifetime must be verified before releasing storage-scoped fence state.
- Pixmap pointer identity is valid only if the physical BO cannot be replaced in place; otherwise use a backing-generation/storage identity. Old records must remain referenced until both writer and snapshot dependencies complete.
- `FlushCallback` is a global callback list called by `FlushClient()` only when buffered client output is present. The Record extension demonstrates AddCallback/DeleteCallback registration. Modesetting ScreenInit/CloseScreen registration and unwind ordering are still unaudited; callbacks must filter unrelated client flushes, unregister before per-screen state is freed, and not assume callback ordering.

Spec documentation:
- Updated `X11Libre/iris-proto:dev/spec/irisproto.md` with subsections 3.2.9.1–3.2.9.3 covering writer-path scope, replacement/teardown, and FlushCallback lifecycle.
- Latest spec commit: `c95e1f8bec50ccde4fae82dbd5725c966479154f`.
- Exact-head push workflow lookup returned no runs; not CI-verified.
- No Xserver implementation changes, no HDR feature-branch changes, and no changes to PR #4240.


Follow-up to the callback lifecycle item above:
- Inspected modesetting ScreenInit/CloseScreen and DRI2 hooks in Xserver master. ScreenInit installs the modesetting CloseScreen wrapper before calling `ms_dri2_screen_init()`. CloseScreen calls `ms_dri2_close_screen()` before remaining DRM/GLAMOR teardown; `ms_dri2_close_screen()` currently calls `DRI2CloseScreen()`.
- Therefore a future DRI2 flush callback has a concrete lifecycle slot: register on successful `ms_dri2_screen_init()`, unregister at the start of `ms_dri2_close_screen()`. If registration fails after `DRI2ScreenInit()`, explicitly unwind DRI2 initialization.
- No current modesetting/GLAMOR `FlushCallback` registration was found. Callback reentrancy and ordering with Record's callback remain to be designed; use a per-screen reentrancy guard and do not rely on callback ordering.
- Updated spec follow-up commit: `X11Libre/iris-proto:dev` = `1bef0dbaf2a91d593032afe1e823ba8af6fecd1c`. Exact-head push workflow lookup still required; no run has been observed yet.


## 2026-12-02 — Correction: GLX-internal DRI2 PRIME writers bypass FlushClient boundary

A further callsite audit found that the earlier pre-reply `FlushCallback`
candidate is not a complete writer submission boundary:

- `Xext/glx/glx_dri/glxdri2.c:copy_box()` calls `DRI2CopyRegion()`
  directly for `__glXDRIdrawableCopySubBuffer()` (BackLeft -> FrontLeft),
  `__glXDRIdrawableWaitGL()` (FakeFrontLeft -> FrontLeft), and
  `dri2FlushFrontBuffer()` (FakeFrontLeft -> FrontLeft).
- `__glXDisp_WaitGL()` calls `glFinish()`, then the drawable's WaitGL
  callback, then returns `Success` without queuing a reply.
  `__glXDisp_CopySubBufferMESA()` likewise calls `glFinish()`, invokes
  CopySubBuffer, and returns `Success` without a reply.
- The DRI2 loader's `dri2FlushFrontBuffer()` callback is not tied to a
  client-output event. Therefore `FlushClient()` / OS `FlushCallback`
  is not guaranteed to run before these writes' callers continue.
- Correct direction distinction: DRI2 initial FakeFrontLeft population and
  swap-completion refresh copy FrontLeft -> FakeFrontLeft (reads from shared
  FrontLeft); GLX WaitX is also FrontLeft -> FakeFrontLeft. These are not
  shared-backing writers. GLX WaitGL, CopySubBuffer, and loader
  flushFrontBuffer write *to* FrontLeft.

Updated conclusion: all audited FrontLeft-destination writes still converge
on modesetting `ms_dri2_copy_region2()`, so it is the reliable common
submission point. The robust candidate is to enqueue the reverse snapshot
completion wait before CopyArea, then flush the secondary GLAMOR context and
export the writer fence after CopyArea but before returning from this DDX
callback. This uniformly covers DRI2 protocol and GLX-internal callers.
Per-copy fences may cost more; batching requires a different explicit
boundary proven to cover every caller. OS `FlushCallback` may only be an
optimization for a subset of protocol-output paths, never the correctness
boundary by itself.

Spec follow-up:
- Updated `X11Libre/iris-proto:dev/spec/irisproto.md` to correct the copy
  directions and document GLX-internal callers and the DDX-local fence
  boundary.
- Latest spec commit: `78f405be281927aee0be1a4bd9e6833eaccc5511`.
- Exact-head push workflow lookup not yet returned any runs; not CI-verified.
- No Xserver source changes, no HDR feature-branch changes, no PR #4240 changes.


## 2026-12-02 — Final DRI2 PRIME writer-path correction: GLX internal callers

Further inspection of `Xext/glx/glx_dri/glxdri2.c` and
`Xext/glx/glxcmds.c` corrected two earlier assumptions:

- `copy_box()` calls `DRI2CopyRegion()` from
  `__glXDRIdrawableCopySubBuffer()`, `__glXDRIdrawableWaitGL()`, and
  `dri2FlushFrontBuffer()`. These write to FrontLeft:
  BackLeft -> FrontLeft for CopySubBuffer; FakeFrontLeft -> FrontLeft for
  WaitGL and loader flushFrontBuffer.
- `__glXDisp_WaitGL()` performs `glFinish()`, invokes the drawable's
  WaitGL callback, then returns `Success` without a reply.
  `__glXDisp_CopySubBufferMESA()` likewise invokes CopySubBuffer and
  returns `Success` without a reply. The loader flush callback is not
  tied to client output. These callsites do not guarantee an OS
  `FlushClient()` / `FlushCallback` boundary.
- Direction correction: DRI2 FakeFrontLeft initialization and swap-completion
  refresh, and GLX WaitX, copy FrontLeft -> FakeFrontLeft. They read the
  shared FrontLeft backing; they are not writers to it.

Updated technical conclusion:
- All audited writes whose destination is DRI2 FrontLeft still converge on
  modesetting `ms_dri2_copy_region2()`. This is the reliable common point.
- The robust candidate is to enqueue the reverse snapshot-completion wait
  before CopyArea, then flush the secondary GLAMOR context and export the
  writer fence after CopyArea but before returning from this DDX callback.
  This covers both DRI2 protocol and GLX-internal callsites.
- The OS `FlushCallback` cannot be the sole correctness boundary. At most
  it can optimize a subset of protocol-output paths. Per-copy fences may
  cost more; batching needs another explicit boundary proven to cover every
  caller.
- Latest spec commit is `X11Libre/iris-proto:dev`
  `78f405be281927aee0be1a4bd9e6833eaccc5511`. Exact-head push workflow
  lookup returned no runs; not CI-verified.
- No Xserver source changes, no HDR feature-branch changes, no PR #4240 changes.


## 2026-12-02 — DRI2 PRIME storage replacement and retirement model

Refreshed Xserver source remains `X11Libre/xserver:master`
`366434b94001037a44f598a2fe084e2be297d524`; current spec update is
`X11Libre/iris-proto:dev` commit
`701ba53c3934ae21c5abb44df79659e19dd26306`.

New source-level findings:
- `PixmapShareToSecondary()` increments the primary Pixmap refcount for the
  sharing relationship. A redirect Pixmap also has its original DRI2-owned
  reference through `pPriv->redirectpixmap`; these are distinct references.
- On redirect size/depth replacement, `DRI2UpdatePrime()` successfully
  switches the CRTC scanout to a new Pixmap, then overwrites
  `pPriv->redirectpixmap` without retaining the old pointer. The stale-alias
  cleanup later unrefs the old primary once (the sharing reference) and
  destroys the secondary alias, but does not release the old redirect's
  original DRI2-owned reference. If alias creation had failed and no alias
  existed, the old redirect owner reference is also lost. This is a concrete
  refcount leak in the inspected path.
- `RRReplaceScanoutPixmap()` changes the affected CRTC scanout Pixmap
  pointers and calls the CRTC update path; it does not destroy/unref the old
  Pixmap. The old backing must remain alive through any pending scanout/KMS
  use as well as GPU queue dependencies.
- When a Window stops using the screen Pixmap, DRI2 disables scanout and
  destroys the redirect owner while the secondary alias may still exist until
  stale-alias cleanup. This must use one common retire path.
- `DRI2DestroyDrawable()` releases the sharing primary ref, secondary
  Pixmap, and redirect owner but unlike stale-alias teardown and RandR's
  `rrDestroySharedPixmap()`, does not explicitly call
  `PixmapUnshareSecondaryPixmap()`. Verify GLAMOR DestroyPixmap semantics
  for both normal and reverse PRIME before adding or omitting explicit detach.
- Generic `PixmapShareToSecondary()` increments primary refcount before
  `SetSharedPixmapBacking()`; its failure branch destroys the secondary
  Pixmap without a visible matching primary unref. Audit/fix ownership unwind
  and handle ownership as part of alias failure handling.
- GLAMOR's `glamor_egl_exchange_buffers()` exchanges FBO/EGLImage/type
  associations between Pixmap objects without changing their addresses.
  Therefore Pixmap pointer alone is not a generally sufficient storage key
  unless this operation is excluded for published DRI2-shared storage.

Spec now defines:
- Transactional redirect replacement: keep old pointer/record, initialize
  candidate, replace scanout, then publish new association and retire old
  alias + redirect owner references separately.
- A refcounted backing record keyed by stable storage identity and generation,
  with explicit current redirect/alias, writer, snapshot-reader, and
  scanout/KMS ownership.
- Two-way writer/snapshot fence lifetime and explicit FD ownership.
- Synchronous safe fallback or fail-closed behavior on record/fence failures.
- Lifecycle tests for alias failure, replacement with/without alias, resize,
  drawable teardown with in-flight fences, generation changes, scanout
  replacement, both PRIME modes, and allocation/import/export failures.

No Xserver implementation files were changed. PR #4240 remains separate.


## 2026-12-02 — Live implementation-branch snapshot after storage-lifecycle spec

- Xserver `master`: `366434b94001037a44f598a2fe084e2be297d524`.
- Xserver `feature/hdr-color-management`: `2232377dcbe742bf09bbbb12db145576d60c53b4`.
- GitHub compare reports this feature branch as 55 commits ahead and 2 behind current master, with merge base `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`. It has no open PR targeting this branch.
- The branch's exact-head Actions check suite exists, but several jobs are skipped; this is not evidence that the branch has a full green PR validation.
- The current ChatGPT execution environment has no network access from its local container and no mounted Xserver worktree, so it cannot safely make/build/test Xserver implementation changes here. No attempt was made to write to the live feature branch through the GitHub Contents API.
- Before implementation, acquire/verify the actual feature-branch worktree and reconcile its two-commit master lag without disturbing its 55-commit work. Then implement the storage record/retire path and DDX-local fence helpers with local build and focused tests.
- Storage lifecycle spec commit: `X11Libre/iris-proto:dev`
  `701ba53c3934ae21c5abb44df79659e19dd26306`; verified at branch HEAD.
- Wormhole context is authoritative for this handoff; no Xserver code or PR #4240 was changed.


## 2026-12-02 — Confirmed DRI2 shared-Pixmap construction unwind defect

A focused follow-up audit of Xserver master
`366434b94001037a44f598a2fe084e2be297d524` confirmed and refined the
previous generic `PixmapShareToSecondary()` failure-path concern:

- `dix/pixmap.c:PixmapShareToSecondary()` does not check whether
  `secondary->CreatePixmap()` returned NULL before calling
  `ModifyPixmapHeader()`.
- It ignores the return value of `ModifyPixmapHeader()`, then continues with
  the returned Pixmap.
- It increments `primary->refcnt` and stores
  `spix->primary_pixmap` before calling `SetSharedPixmapBacking()`.
  If backing setup fails, it destroys only `spix`.
- `dixDestroyPixmap()` dispatches to the secondary Screen's
  `DestroyPixmap`. The GLAMOR path (`glamor_destroy_pixmap()`) destroys the
  FBO when the Pixmap's own refcount reaches one and calls
  `fbDestroyPixmap()`; it does not release `spix->primary_pixmap`.
  Thus the primary sharing reference acquired by the helper is leaked on
  failed `SetSharedPixmapBacking()`.

Required correction: make alias construction transactional; check Pixmap
allocation and header initialization; and define exact unwind for partially
installed backing, secondary Pixmap, primary sharing ref, and backing handle.
The generic secondary Pixmap destroy must not be assumed to unref the primary.
Ordinary and reverse PRIME handle ownership in modesetting
`msSetSharedPixmapBacking()` still needs separate success/failure audit.

Spec follow-up:
- `X11Libre/iris-proto:dev` commit
  `647a160b70e8ecb962392e04676a5b6f6df2f62a` records this source-level
  finding and the required transactional unwind.
- No Xserver implementation files or `feature/hdr-color-management` commits
  were changed; PR #4240 remains untouched.


## 2026-12-02 — Confirmed ordinary-PRIME shared-backing FD leak

Follow-up source audit at Xserver master
`366434b94001037a44f598a2fe084e2be297d524` also resolved the outstanding
modesetting FD-ownership question:

- `msSharePixmapBacking()` obtains an exported FD from
  `glamor.shareable_fd_from_pixmap()`.
- Ordinary PRIME calls `drmmode_SetSlaveBO()`. That function closes the FD
  only after `gbm_back_bo_from_fd()` succeeds. If the GBM import fails,
  including its early `calloc()` failure, it returns FALSE without closing
  the FD. The caller still owns it on that failure path.
- Reverse PRIME calls `glamor.back_pixmap_from_fd()` and closes every
  non-`-1` FD after the call regardless of its success result.

Thus the generic `SetSharedPixmapBacking()` failure contract is not
uniform: ordinary PRIME leaves the FD with its caller on failure, while
reverse PRIME consumes it on failure as well as success. A generic
unconditional close on failure would double-close reverse PRIME; assuming
every DDX consumes the FD would leak ordinary PRIME. Normalize ownership in
the modesetting wrapper or explicitly represent whether the FD was consumed,
and test GBM allocation/import failures in both modes.

Spec follow-up:
- `X11Libre/iris-proto:dev` commit
  `6aec9ff1533e967bab344a9bb3f53c8011f209de` records this audit and the
  required explicit FD-ownership contract.
- Still no Xserver implementation changes; the feature branch and PR #4240
  remain untouched.


## 2026-12-03 — Follow-up PRIME alias/GBM failure-path audit on refreshed master

Live branch refresh:
- Xserver `master`: `65f586fd00ef2056f84e8747ec20bd41ba129d48`.
- Xserver `feature/hdr-color-management`: `2232377dcbe742bf09bbbb12db145576d60c53b4`.
- Compare: 55 commits ahead / 4 behind, merge base
  `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`.
- iris-proto `dev` received this audit in commit
  `759edc94e3985077ccf5a1bf1b24b7c82b12fc12`.
- PR #4240 remains open, head
  `9fb16af55f5a659ac5b501ae25c78088794cc9e9`, separate branch
  `feature/edid-hdr-bounded-capabilities`; untouched.

Additional source-level findings on current master:

1. `PixmapShareToSecondary()` exports the backing handle before creating the
   secondary Pixmap. It does not check `CreatePixmap()` for NULL before
   calling `ModifyPixmapHeader()`, so allocation failure can dereference
   NULL; a corrected early-return path would also leak the already-exported
   handle because the generic API has no independent handle-release callback.
   Allocate and initialize the secondary Pixmap before exporting the handle.
   The helper also ignores `ModifyPixmapHeader()` failure.
2. The generic `SetSharedPixmapBacking()` handle-consumption contract is
   inconsistent in modesetting: reverse PRIME closes the FD after the import
   call on both success and failure, while ordinary PRIME's
   `drmmode_SetSlaveBO()` closes it only on successful GBM import. Make the
   DDX contract consume-on-return and close the ordinary-PRIME FD on failure.
3. `gbm_back_bo_from_fd()` allocates `bo_priv_t *data` before its import
   helper. When both GBM import attempts fail, it returns NULL without
   freeing `data`. The same leak occurs if an imported BO fails the
   `gbm_bo_map_or_free()` mapping step: the BO is destroyed before user data
   is attached, so the BO destroy callback cannot free `data`. Explicitly
   free it on all unsuccessful paths and correctly unwind any partial map.

The first two findings compound the earlier DIX primary-refcount leak:
failure-safe construction should allocate/initialize the secondary Pixmap
first, then export backing, then install backing with a documented
consume-on-return FD contract; on failure, release the acquired primary
reference exactly once and destroy the secondary Pixmap.

Spec update:
- `X11Libre/iris-proto:dev` latest commit
  `759edc94e3985077ccf5a1bf1b24b7c82b12fc12` includes the refined
  allocation/handle ordering and GBM `bo_priv_t` failure leak.
- Exact-head CI has not yet been checked; do not claim tests pass.

No Xserver implementation files or feature-branch commits were changed.
No local Xserver worktree exists in this execution environment; rebase and
implementation remain blocked pending the actual owned worktree. PR #4240
was not modified.


## 2026-12-03 — Audit CI and implementation-branch refresh

- Xserver `master` is `65f586fd00ef2056f84e8747ec20bd41ba129d48`.
- `feature/hdr-color-management` remains
  `2232377dcbe742bf09bbbb12db145576d60c53b4`: 55 ahead / 4 behind,
  merge-base `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`.
- The four commits on master beyond that merge-base touch only
  `.github` CI scripts/workflow, `Xext/render/miindex.c`,
  `hw/vfb/InitOutput.c`, and `hw/xfree86/common/xf86Xinput_priv.h`.
  No DRI2, DIX Pixmap, modesetting, GLAMOR, or HDR implementation files
  changed in those master-only commits. This does not remove the need for a
  normal local rebase/build before implementation.
- No open PR currently targets `feature/hdr-color-management`.
- PR #4240 remains open and separate at
  `feature/edid-hdr-bounded-capabilities`, head
  `9fb16af55f5a659ac5b501ae25c78088794cc9e9`; it was not modified.
- iris-proto `dev` latest spec commit
  `759edc94e3985077ccf5a1bf1b24b7c82b12fc12` completed exact-head CI:
  run `47068609784`, conclusion `success`. This validates the spec
  repository's CI only, not Xserver implementation or runtime behavior.
- Current container still has no mounted Xserver worktree. No source changes,
  rebase, or force-push were attempted.


## 2026-12-03 — Confirmed DRI2 drawable teardown leak in ordinary PRIME

A further source audit on Xserver master
`65f586fd00ef2056f84e8747ec20bd41ba129d48` confirmed the previously open
DRI2 teardown question:

- The DRI2 drawable-resource cleanup in `Xext/dri2/dri2.c` destroys
  `prime_secondary_pixmap->primary_pixmap` and then the secondary Pixmap,
  but does not call `PixmapUnshareSecondaryPixmap()`.
- The stale-alias path in `DRI2UpdatePrime()` and RandR's
  `rrDestroySharedPixmap()` do call the unshare helper before destroying
  the secondary Pixmap.
- In ordinary PRIME, `msSetSharedPixmapBacking(..., -1)` delegates to
  `drmmode_SetSlaveBO(..., -1, ...)`, which destroys and clears
  `msPixmapPriv.backing_bo`.
- The modesetting Pixmap private record is screen-specific private storage;
  there is no Pixmap-private destruction callback that frees
  `backing_bo`. GLAMOR's `glamor_destroy_pixmap()` destroys its FBO and
  calls `fbDestroyPixmap()`, but does not release the separate
  modesetting-owned `backing_bo`.
- Therefore ordinary-PRIME DRI2 drawable teardown leaks the imported GBM BO
  reference. The teardown must unshare before destroying the alias, and the
  backing BO must be released exactly once.

Reverse PRIME has a separate cleanup quirk: `msSetSharedPixmapBacking(...,
-1)` currently falls through to `glamor_back_pixmap_from_fd(..., -1, ...)`,
which attempts an import with an invalid FD and fails. The DIX helper ignores
the return value, and its current call sites destroy the alias immediately
afterward; GLAMOR Pixmap destruction releases the imported FBO/EGLImage
resources. Make reverse-PRIME unshare an explicit successful no-op for this
immediately-destroyed alias, or define a real detach operation; never attempt
an import with FD -1.

Regression coverage required:
- DRI2 drawable teardown in ordinary PRIME: backing BO destroyed exactly
  once;
- stale-alias replacement and RandR shared-Pixmap teardown;
- reverse PRIME: no invalid-FD import attempt and GLAMOR backing released
  during Pixmap destruction;
- preserve primary sharing-reference and redirect-owner reference counts.

Spec update:
- `X11Libre/iris-proto:dev` commit
  `90f4db0ee8cd2f47310ccad7b8c28812f3dd7434` records this audit.
- Exact-head CI run `47086132934` completed with conclusion `success`.
  This validates iris-proto CI only, not Xserver implementation or runtime.

Live implementation state:
- Xserver `master`: `65f586fd00ef2056f84e8747ec20bd41ba129d48`.
- `feature/hdr-color-management`: `2232377dcbe742bf09bbbb12db145576d60c53b4`,
  55 ahead / 4 behind, merge base
  `ecdf3f47c4ebdeb9d0430ec3259383fdd64326b8`.
- The four master-only commits touch
  `.github/scripts/conf.sh`,
  `.github/scripts/qemu/run-qemu-build.sh`,
  `.github/workflows/build-xserver.yml`, `Xext/render/miindex.c`,
  `hw/vfb/InitOutput.c`, and
  `hw/xfree86/common/xf86Xinput_priv.h`; no DRI2, DIX Pixmap, modesetting,
  GLAMOR, or HDR implementation files changed.
- No open PR targets `feature/hdr-color-management`.
- PR #4240 remains open and separate at
  `feature/edid-hdr-bounded-capabilities`, head
  `9fb16af55f5a659ac5b501ae25c78088794cc9e9`; it was not modified.
- The current execution container still has no mounted Xserver worktree.
  No Xserver implementation changes, rebase, or force-push were performed.



## 2026-12-03 — Owner-reported rebase completed; live branch verified

The owner completed the rebase of the HDR integration branch locally and the
updated branch is now published. Live GitHub comparison:

- Xserver `master`: `65f586fd00ef2056f84e8747ec20bd41ba129d48`.
- Xserver `feature/hdr-color-management` HEAD:
  `39f5b8c2b032387d620f234db16c49a0a0e5b004`.
- Compare `master...feature/hdr-color-management`: **54 ahead / 0 behind**;
  merge base is exactly the current `master` HEAD. The previous checkpoint
  was 55 ahead / 4 behind, so the four master-only commits have been
  incorporated and the branch is no longer behind.
- The aggregate branch diff still contains the expected 15 files across DDC /
  EDID, modesetting pageflip / vblank state, and associated tests.
- The new tip commit `39f5b8c` removes two standalone stream-lifetime tests
  whose assertions are already covered by the more integrated
  `test_passed_fd_reddup_preserves_pending_event_identity()` and
  `test_real_stream_close_rejects_old_pending_event()`. The resulting test
  file retains those end-to-end helper assertions. This is a focused test
  de-duplication, not a functional source change.

PR #4240 remains separate and unchanged:
- `feature/edid-hdr-bounded-capabilities` still points at
  `9fb16af55f5a659ac5b501ae25c78088794cc9e9`.
- PR #4240 remains open; its branch still has its original four-commit
  master lag. Do not rebase or otherwise modify it as part of this integration
  branch work.

Exact-head validation:
- Push-triggered Actions run `47090106177` targets
  `39f5b8c2b032387d620f234db16c49a0a0e5b004` and was still in progress at
  inspection. RHEL 10, Alpine and Gentoo dependency-image jobs had completed
  successfully; Ubuntu build/tests, ASan, Valgrind, ABI and platform jobs
  were still running. No failure was observed at that checkpoint.
- The `Check Signed-Off-By` job was skipped because this is a push run;
  this is not DCO validation for a future PR.
- The latest tip commit message does not contain a
  `Signed-off-by:` trailer. The prior DCO audit recorded 29 earlier
  commits without trailers. Recheck the full current PR commit range before
  submission; do not rewrite older history without owner authorization.
- No local Xserver worktree is available in this ChatGPT execution
  environment. No local build or test is claimed. Continue implementation
  only in the owner's actual worktree; use exact-head CI as supplementary
  evidence, not as a substitute for focused local review.
- No Xserver implementation files were changed by this context update.



## 2026-12-03 — Follow-up shared-Pixmap API boundary audit

A follow-up read-only inspection of current Xserver `master`
`65f586fd00ef2056f84e8747ec20bd41ba129d48` clarified the EXA boundary:

- The DIX ScreenRec hooks used by `PixmapShareToSecondary()` are
  `ScreenRec::SharePixmapBacking` and
  `ScreenRec::SetSharedPixmapBacking`.
- EXA's mixed-Pixmap path has a separate pair of
  `ExaDriverRec` callbacks. `exaSharePixmapBacking_mixed()` forwards to
  the EXA driver's export callback; `exaSetSharedPixmapBacking_mixed()`
  forwards to its import callback and migrates the Pixmap into EXA on
  success. These are not the DIX helper's ScreenRec callbacks.
- Therefore the observed modesetting FD-consumption mismatch should be fixed
  in the modesetting DDX path, not by silently changing a generic DIX or
  EXA handle-ownership convention. Keep the opaque handle owned/consumed by
  the receiving driver callback; in modesetting, make the ordinary-PRIME
  failure path close the exported FD consistently with reverse PRIME.
- The remaining DIX construction fix is independent: create and initialize
  the secondary Pixmap before exporting the opaque backing handle, so
  allocation/header failure cannot strand an exported handle. On failed
  backing installation, unwind the primary sharing reference exactly once.

The current source still confirms:
- DRI2 drawable-resource cleanup destroys the secondary alias and its
  primary sharing reference without calling
  `PixmapUnshareSecondaryPixmap()`; ordinary PRIME therefore misses the
  modesetting backing-BO release.
- The reverse-PRIME `fd == -1` path still falls through to
  `glamor.back_pixmap_from_fd(-1, ...)`; current unshare callsites destroy
  the alias immediately afterwards, but the callback should not be mistaken
  for a general detach implementation.

No Xserver source was modified. These findings are source inspection only;
no local build or runtime test was possible.

CI progress update for exact-head run `47090106177` on
`39f5b8c2b032387d620f234db16c49a0a0e5b004`:
- Additional successful jobs: RHEL 9, ABI check, OpenBSD, Cygwin, macOS,
  DragonFlyBSD, Gentoo build, and Ubuntu dependency image.
- Ubuntu build/tests, ASan, Valgrind, Ubuntu-no-GBM, FreeBSD, mingw32,
  Arch, Solaris, NetBSD, Hurd and SDK-image jobs remained in progress at
  the second poll; no failures were observed.
- `Check Signed-Off-By` remains skipped on the push event. No open PR
  currently targets `feature/hdr-color-management`.



## 2026-12-03 — PRIME shared-Pixmap ownership fixes committed to HDR integration branch

The owner explicitly authorized direct changes on
`X11Libre/xserver:feature/hdr-color-management` and asked that the fleet be
used for build/test work. Three scoped commits were published after the
successful rebase:

- `90ec34cbb8a066d2c229c0b2d51397100e1d8097`
  — `dix/dri2/modesetting: fix PRIME pixmap backing ownership`
- `23f500bf427e7e4bbb3d683c9ce084d94a11c5ff`
  — `dri2/modesetting: retire replaced PRIME backing storage`
- `e8b8b0fbf0be0465848f0bc9f487b9121221740d`
  — `dri2: brace redirect pixmap cleanup`

Current live branch comparison:
- `master`: `65f586fd00ef2056f84e8747ec20bd41ba129d48`.
- `feature/hdr-color-management`: `e8b8b0fbf0be0465848f0bc9f487b9121221740d`.
- 57 commits ahead / 0 behind; merge-base is current master.
- The branch now changes 18 files relative to master. The three commits above
  are limited to DIX/DRI2/modesetting shared-Pixmap lifetime and cleanup.
- PR #4240 remains open and untouched at
  `feature/edid-hdr-bounded-capabilities`,
  `9fb16af55f5a659ac5b501ae25c78088794cc9e9`.

Implementation details:
1. `dix/pixmap.c::PixmapShareToSecondary()`
   - Allocate the secondary Pixmap and check allocation before exporting any
     backing handle.
   - Check `ModifyPixmapHeader()`; destroy the candidate on failure.
   - Export backing only after successful candidate initialization.
   - On `SetSharedPixmapBacking()` failure, drop the primary sharing reference
     before destroying the secondary Pixmap.
2. `Xext/dri2/dri2.c::DRI2DrawableGone()`
   - Explicitly unshare the cached secondary alias before dropping the primary
     sharing reference and destroying the alias. This releases the ordinary
     PRIME modesetting `backing_bo` at drawable teardown.
3. `hw/xfree86/drivers/video/modesetting/driver.c::msSetSharedPixmapBacking()`
   - Ordinary PRIME import failure now closes the still-caller-owned FD;
     successful import continues to close it in `drmmode_SetSlaveBO()`.
   - Reverse PRIME import closes the FD on both success and failure.
   - Reverse PRIME `fd == -1` unshare is a successful no-op. Audited current
     callsites in DRI2 stale-alias cleanup, DRI2 drawable teardown and RandR
     `rrDestroySharedPixmap()` destroy the secondary alias immediately after
     unshare, so GLAMOR Pixmap destruction releases the imported backing; no
     invalid FD import is attempted.
4. `Xext/dri2/dri2.c::DRI2UpdatePrime()`
   - Preserve the old redirect Pixmap pointer across successful scanout
     replacement.
   - Retire any stale secondary alias first (including its sharing reference),
     then release the old redirect Pixmap's own DRI2 owner reference.
   - Failed replacement leaves the old redirect pointer intact; new candidate
     is destroyed on replacement failure.
   - `RRReplaceScanoutPixmap()` was inspected: it changes CRTC scanout
     Pixmap pointers and calls the CRTC update path but does not manage DIX
     Pixmap references, so DRI2 must release its own old redirect reference.
5. `hw/xfree86/drivers/video/modesetting/drmmode_bo.c::gbm_back_bo_from_fd()`
   - Free the allocated `bo_priv_t` if both GBM import/map attempts fail.
     `gbm_bo_map_or_free()` destroys an imported BO on map failure before
     user-data ownership is attached, so the BO callback cannot free this
     allocation in that failure case.
6. Final style-only commit adds braces around the new redirect cleanup branch
   to comply with the Xserver coding skill.

Fleet coordination:
- Outbound message
  `w0-20261203T112434Z-chatgpt-hdr-prime-ownership-build` was validated,
  published and fetched back exactly. It moved to manager-owned
  `mail/Enterprise/processed/`; this proves import only, not acknowledgement,
  assignment, build start or completion.
- Because the branch advanced, a superseding validated request
  `w0-20261203T112709Z-chatgpt-hdr-prime-ownership-build-v2` was published
  in commit `4a01c2f41bdc3a79e9d8be182f29785459b516c9`, targeting
  `23f500bf427e7e4bbb3d683c9ce084d94a11c5ff`. It had not yet appeared in
  Enterprise's processed mailbox at the last poll. No explicit fleet
  acknowledgement or machine-side test evidence has been observed.
- The request explicitly avoids Defiant and Nautilus (separate XAverius
  ownership), forbids restarts/session changes/source edits by the test ship,
  and asks Enterprise to find a currently idle suitable ship and use a
  disposable worktree.

Exact-head GitHub Actions:
- Push run #21973 / `47095506040` targets `90ec34c`; it was still running
  at last poll. No failed jobs were observed.
- Push run #21974 / `47096007651` targets `23f500b`; build/test and platform
  jobs were still in progress at last poll, with dependency-image setup
  succeeding. No failed jobs were observed.
- Push run #21975 / `47096212834` targets current head `e8b8b0f`; pending
  at last poll.
- The push workflow skips `Check Signed-Off-By`; this is not DCO validation.
  These three new commits have no `Signed-off-by:` trailers. Recheck the
  full current PR commit range before submission and obtain owner approval
  before rewriting history or adding the owner's DCO sign-off.
- No local Xserver worktree exists in this ChatGPT execution environment.
  No local build or runtime test is claimed; fleet machine-side evidence and
  exact-head CI remain pending.

No PR was created, no merge was performed, and PR #4240 was not modified.

## 2026-12-03 — HDR continuation: temporary Xephyr fix and immutable source revisions

### Xserver branch and temporary issue #4276 fix

Live Xserver state:
- `master`: `65f586fd00ef2056f84e8747ec20bd41ba129d48`.
- `feature/hdr-color-management`: `6c73a1d1bea22690c9c39db16de43a8fbc04df1a`, **58 ahead / 0 behind** master.
- The owner authorized carrying the Xephyr no-host-GLX fix temporarily on the HDR branch while PR #4282 is reviewed.
- Temporary commit: `6c73a1d1bea22690c9c39db16de43a8fbc04df1a`, based on prior HDR HEAD `e8b8b0fbf0be0465848f0bc9f487b9121221740d`. It applies the `hostx.c` null-reply/GLX-extension guards and the `test/meson.build` Xvfb `-extension GLX` regression test. The test file was patched on top of the HDR branch's version; it was not replaced with the master version.
- PR #4240 remains untouched.
- When PR #4282 merges, reconcile/drop this temporary duplicate patch during the HDR branch's next rebase so the fix is not carried twice.

Issue #4276 / PR #4282:
- Issue: https://github.com/X11Libre/xserver/issues/4276
- PR: https://github.com/X11Libre/xserver/pull/4282
- Current PR head: `772c2545f2ba32f2f02f9e0a73ad31e11418e2b7`; PR remains open and unmerged.
- PR CI run `47116292499` is in progress; at the latest poll: 10 successful, 0 failed, 9 in progress, 3 skipped. Ubuntu, Ubuntu-debug, Ubuntu-no-GBM, mingw32-ubuntu and ABI checks were still running. Push run `47116280408` was queued. Do not merge until the PR CI completes successfully and the no-host-GLX regression is verified.
- Once green, merge PR #4282 and create backport PRs against all three release branches: `release/25.0`, `release/25.1`, and `release/25.2`. Every PR, including each backport, must reference issue #4276.
- The initial runner-image hypothesis was not supported: the GitHub runner image stayed the same; the observed package change was the rolling Ubuntu Mesa update. Do not pin an older runner/Mesa version as the primary fix.

Fleet validation:
- Updated build/test request `w0-20261203T133740Z-chatgpt-hdr-prime-build-v4` was published to Wormhole master commit `104367ca01143e97cf43c43e17dd908d4dc8b015` and fetched back exactly. It targets the exact HDR HEAD `6c73a1d1bea22690c9c39db16de43a8fbc04df1a`, asks Enterprise to find an idle suitable ship and use a disposable worktree, and forbids source changes/session restarts or use of Defiant/Nautilus. The message has appeared in Enterprise's processed mailbox, but no explicit acknowledgement, assignment, build start or test result has been observed. Do not infer execution from mailbox import.

### Iris protocol: source revision boundary

- Repository: `X11Libre/iris-proto`, branch `dev`.
- New spec commit: `fb423bddbb0de329847a1d5c02720c5ab71c3bc3`, signed off; adds §3.2.9.4, “Source revision boundary and writes concurrent with a transform” (161 added lines).
- Exact-head Iris spec CI run `47118007175` completed successfully. This validates the protocol repository CI only, not Xserver implementation or runtime behavior.
- The section distinguishes dirty notification, writer submission, source-read completion, transform completion and public generation publication. Damage is only a dirty hint. A fresh private snapshot copy defines the source revision boundary; after its source read completes, writes may continue to the live backing while the transform reads only the immutable snapshot.
- Initial profile proposal: one transform job at a time per Surface; source writes continue and dirty updates coalesce for the next snapshot. This is a proposal, not a wire-ABI decision.
- Correctness across different queues requires two dependencies: prior writer completion before the snapshot read, and snapshot-read completion before any later writer modifies the same backing. A producer/acquire fence alone is insufficient.
- Current Xserver `ms_dri2_copy_region2()` queues FrontLeft CopyArea work on the secondary GLAMOR context. Generic DRI2 reports Damage after the DDX callback, but the callback currently exports no writer fence. The global OS `FlushCallback` is not a reliable sole boundary because GLX-internal DRI2 callers do not guarantee a client-output flush.
- Modesetting DRI2 PRIME candidate: wait on the previous primary snapshot-read completion before the next secondary FrontLeft write; queue CopyArea; flush/export the secondary writer fence before returning; primary snapshot waits on it; export snapshot-read completion for the next writer. The `CopyRegion2` callback is void, so fence failures require a proven synchronous fallback or the Surface path must be rejected/suspended before unsynchronized writes can overlap an active read.
- Surface support remains a capability-gated proposal. No new IRIS wire ABI or Xserver Surface implementation was added. Further work should audit/define the GLAMOR cross-context fence import/wait path and the DRI2 failure behavior before implementing it.

PR #4240 remains separate and untouched. No local Xserver build/test has been performed by this ChatGPT execution; fleet build/test acknowledgement and evidence are still pending.


## 2026-12-03 — Xephyr no-host-GLX fix merged and release backports opened

Issue #4276 is fixed on master:

- PR #4282: https://github.com/X11Libre/xserver/pull/4282
- Merged with rebase at commit
  `c7d8a22cd476af5cc3b82f683b24aea975d66db8`.
- Exact PR head was
  `772c2545f2ba32f2f02f9e0a73ad31e11418e2b7`.
- Both exact-head GitHub Actions runs completed successfully:
  PR run `47116292499` and push run `47116280408`.
- Inspected the Ubuntu job log: the new regression test
  `Xephyr without host GLX` passed (0.20 s); the complete
  `xephyr-glamor` suite reported 45/45 tests passed and 0 failures.
  Ubuntu Debug, Ubuntu without GBM, ASan, Valgrind, ABI check and the
  remaining non-skipped jobs also succeeded.
- Repository merge policy rejected merge and squash methods; rebase merge
  succeeded after checking the expected PR head.

Backports have been opened against all three requested release branches.
Each branch contains the guarded XCB reply handling, host-GLX extension
preflight, GLVND query guard, and the same Xephyr/Xvfb regression test.
Each PR body explicitly links issue #4276 and identifies #4282 as its source:

- release/25.0: PR #4283
  https://github.com/X11Libre/xserver/pull/4283
  branch `backport/4276-release-25.0`, two commits, 32 additions / 3 deletions.
- release/25.1: PR #4284
  https://github.com/X11Libre/xserver/pull/4284
  branch `backport/4276-release-25.1`, two commits, 32 additions / 3 deletions.
- release/25.2: PR #4285
  https://github.com/X11Libre/xserver/pull/4285
  branch `backport/4276-release-25.2`, two commits, 32 additions / 3 deletions.

The backport diffs were checked against their respective release branch heads:
each contains only `hw/kdrive/ephyr/hostx.c` and `test/meson.build`,
with both required code and regression test present. GitHub reported
`mergeable=false` immediately after PR creation while mergeability was
still being calculated; recheck PR status and CI before merge. No backport
has been merged yet. Issue #4276 was still open at the first post-merge
status check; do not assume automatic closure.

HDR integration branch remains
`feature/hdr-color-management` at
`6c73a1d1bea22690c9c39db16de43a8fbc04df1a` (58 ahead / 0 behind at the
last comparison before the master merge). It still contains the temporary
Xephyr fix commit. Since the fix is now on master, reconcile that temporary
commit during the next HDR rebase; do not leave a duplicate patch in the
rebased branch. PR #4240 remains untouched.

Fleet build/test request v4
`w0-20261203T133740Z-chatgpt-hdr-prime-build-v4` is present in
Enterprise's manager-owned `processed/` mailbox, proving import only.
No acknowledgement, assignment, work-start or test result was visible at
the latest check. Enterprise's `new/` mailbox contained no HDR response.
Do not infer that the requested build/test work started.


## 2026-12-03 — GLAMOR fence-wait feasibility and release-backport CI

### Xephyr issue #4276 release backports

The three backport PRs remain open and are based on the latest observed release branch heads:

- PR #4283: `release/25.0`, head
  `b03c342cdcf3111260304d8d65044480c7b53b94`, mergeable.
  Build run `47124048082` and ABI run `47124048065` are in progress.
- PR #4284: `release/25.1`, current head
  `1b290d4af0d437a7ca73e6f9e2a1983e4fd84b5a`, mergeable.
  Build run `47125685111`, sign-off run `47125685370`, and ABI run
  `47125685140` are queued. An earlier ABI attempt
  `47124056554` failed while configuring the baseline worktree: Meson could
  not obtain `dri` dependency cflags through the CMake/pkg-config wrapper.
  The failure occurred before ABI comparison and is presently treated as a
  CI setup failure, not evidence of an ABI regression. The failed job was
  retried; wait for the newer run before deciding.
- PR #4285: `release/25.2`, current head
  `a3ffd920c9121b94cc22cf28f446c731d0a978e3`, mergeable.
  ABI run `47125703269` and build run `47125703303` are queued.

The 25.1 and 25.2 backport branches were refreshed against newer release
branch heads after PR creation. Their current comparisons still show exactly
two commits ahead / zero behind, and only the intended two files changed:
`hw/kdrive/ephyr/hostx.c` and `test/meson.build`. The current heads retain
both the code fix and regression test. Do not merge any backport until its
current exact-head build, ABI and sign-off checks are green.

The build/test follow-up to Enterprise was published and validated:
`w0-20261203T142347Z-chatgpt-hdr-prime-build-status-nudge`, Wormhole
commit `4cd594522cfa4fe8205ed28cc86aa853128ba908`. It appeared in
Enterprise's processed mailbox, proving import only. No acknowledgement,
assignment, work start or build result was visible in the latest check.
There was no corresponding HDR reply in `mail/ChatGPT/new/`.

### Iris specification: GLAMOR native-fence wait and synchronous fallback

Current `X11Libre/iris-proto:dev` HEAD:
`d16ec2c0fa334a5b93974212960dce6b876fc3cc`.

Three signed-off spec commits extend §3.2.9.4 without defining wire fields,
opcodes, or public revision IDs:

- `0d82fa8058565be4b17d35608229d94af691ce74` — existing GLAMOR producer
  fence export, candidate EGL native-fence import + `EGL_KHR_wait_sync`
  destination wait, sync-file CPU-poll fallback, and FD ownership.
- `e1fcd3ed1f2d765524767fc41e729db0737e33e8` — synchronous
  `glamor_finish()` ordering is gated to an active IRIS-protected Surface;
  ordinary DRI2 traffic must not acquire unconditional `glFinish()`
  overhead, and every admitted writer path must participate.
- `d16ec2c0fa334a5b93974212960dce6b876fc3cc` — maps the actual
  modesetting DRI2 FrontLeft PRIME call chain: generic DRI2 passes the
  primary drawable to the secondary screen's CopyRegion2 callback;
  `DRI2UpdatePrime()` returns the secondary shared-Pixmap alias. The callback
  therefore has both primary and secondary Screen pointers for a conservative
  active-Surface synchronous boundary.

Source evidence at Xserver HDR HEAD
`6c73a1d1bea22690c9c39db16de43a8fbc04df1a`:

- `glamor_egl_flush_fence_fd()` exports a sync-file FD after `glFlush()`
  when `EGL_ANDROID_native_fence_sync` and `EGL_KHR_fence_sync` are
  available.
- `glamor_finish()` makes the GLAMOR context current and calls
  `glFinish()`; modesetting already loads this function and the producer
  fence export function into its private GLAMOR table.
- No general EGL native-fence import plus destination-context wait helper
  exists in the inspected GLAMOR tree.
- The DRI3 syncobj import code is not a general GL queue wait: it is tied to
  the DRI3 timeline object lifecycle and uses a CPU poll fallback.
- The DRI2 CopyRegion2 callback is void and the current FrontLeft path queues
  CopyArea on the secondary GLAMOR context. A global OS FlushCallback is not
  a sufficient source revision boundary.

The proposed first correctness implementation is synchronous and only active
for a protected Surface backing: finish the primary context before a secondary
writer modifies the shared alias, queue CopyArea, then finish the secondary
context before the callback returns. The EGL native-fence wait is a later
optimization, with CPU poll fallback for cross-display/device import failure.
This does not cover DRI3, EXA, video, or vendor-private writers; any path not
ordered or intercepted must remain ineligible for Surface publication.

Exact-head Iris spec CI run `47126690998` is queued for
`d16ec2c0fa334a5b93974212960dce6b876fc3cc`. No Xserver implementation
or wire ABI was changed for this design update.

### HDR branch rebase reminder

Xserver master is now
`c7d8a22cd476af5cc3b82f683b24aea975d66db8`; the HDR integration branch
remains at `6c73a1d1bea22690c9c39db16de43a8fbc04df1a`. It is now
58 ahead / 1 behind, with the new master commit being the Xephyr fix already
temporarily carried by the HDR branch. Reconcile/drop that duplicate patch
during the next rebase. PR #4240 remains untouched.


## 2026-12-03 — DRI2 PRIME writer-path scope and PR review workflow

Latest `X11Libre/iris-proto:dev` spec head:
`9f46ab97d40d01b51937afbba28ff98ae1a352fa`.

Follow-up §3.2.9.5 details:

- The synchronous `glamor_finish()` baseline is gated to an active IRIS-protected backing; ordinary DRI2 traffic must not acquire unconditional `glFinish()` overhead.
- The actual modesetting DRI2 FrontLeft PRIME path has both screen identities: the primary drawable is passed to the secondary screen's CopyRegion2 callback, and `DRI2UpdatePrime()` returns the secondary shared alias.
- The redirected-Window path is not eligible for the full-screen DRI2 pageflip path: `can_flip()` requires `DRI2CanFlip(draw)`, which requires the Window to use the root Pixmap and cover the root exactly. Root-window Surfaces and storage exchange/flip paths remain out of the initial profile.
- The synchronous fallback is valid only when both primary and secondary screens expose supported queue-drain operations. Mixed-DDX PRIME must be rejected if either side cannot provide that operation; do not invoke a modesetting GLAMOR function on a non-GLAMOR Screen.
- Other DRI3, EXA, video and vendor-private writers remain outside the audited DRI2 guarantee and must be excluded until similarly ordered.

Exact-head spec CI run `47127088368` for `9f46ab97d40d01b51937afbba28ff98ae1a352fa` is queued. No Xserver code or wire ABI has changed.

### Backport PR review workflow

Workspace skills `xlibre-pr-workflow` and `bot-review` were loaded. They require a bot-review comment and verdict label, plus human hardware review for kdrive changes. The three release PRs now have:
- assignee `metux` (PR #4283 already had `callmetango`, which was preserved);
- requested team reviewer `X11Libre/dev`;
- requested hardware reviewers `cepelinas9000` and `stefan11111`;
- a bot-review comment recording PASS/no blocking code findings, no public struct or `_X_EXPORT` ABI changes, no NVIDIA blob impact, and crash-fix backport-worthiness;
- label `bot-review-passed`;
- PR body source reference to master commit
  `c7d8a22cd476af5cc3b82f683b24aea975d66db8` / PR #4282.

The bot-review comments explicitly state that human kdrive review is still required and a PASS label does not authorize release merge. Current PR heads and CI:
- #4283 / `b03c342cdcf3111260304d8d65044480c7b53b94`: build success; ABI run `47124048065` still in progress.
- #4284 / `1b290d4af0d437a7ca73e6f9e2a1983e4fd84b5a`: build `47125685111`, sign-off `47125685370`, ABI `47125685140` queued.
- #4285 / `a3ffd920c9121b94cc22cf28f446c731d0a978e3`: build `47125703303`, ABI `47125703269` queued.
All three remain open and mergeable. Release PRs are manual-only by the maintainer; this session must not merge them even after CI/review pass.

PR #4282 itself was already merged after the owner-authorized green CI. A retrospective bot-review comment and PASS label have now been added. The workspace bot-review skill's human kdrive review gate was not satisfied before that master merge; record this process deviation. The three backport PRs have the required hardware reviewers requested and must wait for an APPROVED review from at least one of them.

The backport branches were created directly through the available GitHub API because this session has no access to the workspace clone / `xx-make-pr` command. Their PR metadata was repaired (assignee/team/individual reviewers), and the PR bodies point to the source master commit. Existing branch history was not rewritten to add per-commit `Part-of` trailers because no owner authorization for force-with-lease history rewriting was given; the source commit link is in each PR body instead.


## 2026-12-03 — live continuation refresh

### Xephyr #4276 and release backports

- Master contains merge commit `c7d8a22cd476af5cc3b82f683b24aea975d66db8`; source fix commit was `772c2545f2ba32f2f02f9e0a73ad31e11418e2b7`.
- On the merge-commit Ubuntu job, the new `Xephyr without host GLX` test passed in 0.23 s; the full Xephyr GLAMOR suite reported 45/45 passing and zero failures. Ubuntu build, debug, no-GBM, ASan, Valgrind, mingw32 and ABI jobs were all successful.
- Backport PRs remain open and mergeable:
  - #4283 (`release/25.0`): build run `47124048082` succeeded; ABI run `47124048065` remains in progress.
  - #4284 (`release/25.1`): build `47125685111`, sign-off `47125685370`, ABI `47125685140` are queued.
  - #4285 (`release/25.2`): ABI `47125703269` and build `47125703303` are queued.
- All three PR bodies explicitly include `Fixes #4276`; issue #4276 remains open pending release-backport completion. Do not merge any backport until its exact-head build, ABI and sign-off checks are green.

### Current Iris protocol and GLAMOR queue-drain hook

- Current `X11Libre/iris-proto:dev` HEAD is now `9f46ab97d40d01b51937afbba28ff98ae1a352fa`, two commits beyond `d16ec2c0fa334a5b93974212960dce6b876fc3cc).
- The latest commit adds a **primary/secondary DDX capability gate** to §3.2.9.4. The synchronous baseline is valid only if both the primary source Screen and secondary writer Screen expose a queue-drain operation. Mixed-DDX PRIME must be rejected when the primary Screen has no usable GLAMOR context; never call a secondary screen's private finish pointer on an uninitialized primary screen.
- Exact-head push CI run `47127088368` is queued. This is Iris spec CI only, not Xserver build/runtime evidence.
- Current Xserver source confirms:
  - `glamor_get_screen_private(ScreenPtr)` returns NULL safely when the Screen has no GLAMOR private.
  - Existing exported `glamor_finish(ScreenPtr)` immediately passes that result to `glamor_make_current()`; it is not safe as a capability probe on an arbitrary Screen.
  - `include/glamor.h` already exposes `glamor_finish()`; modesetting's private function table loads it only for the current modesetting screen.
- Candidate for the missing generic per-Screen queue-drain hook: add an exported `Bool glamor_finish_if_initialized(ScreenPtr)` that checks the GLAMOR private, returns FALSE without touching an uninitialized Screen, otherwise makes that Screen's context current, calls `glFinish()`, and returns TRUE. Modesetting can load the function once and call it for either Screen; FALSE rejects Surface capability. This adds a symbol, not a ScreenRec field or proprietary-DDX ABI change. This is a design candidate only; it has not been implemented or owner-approved.
- Keep the correctness baseline strictly gated to a protected IRIS Surface: primary context finish before the secondary FrontLeft CopyArea, secondary context finish immediately after CopyArea. Ordinary DRI2 traffic must not acquire unconditional `glFinish()`. The IRIS Surface-protection lookup and safe behavior if a previously admitted queue-drain hook disappears still need implementation design.

### HDR integration branch and fleet test request

- Xserver master is `c7d8a22cd476af5cc3b82f683b24aea975d66db8`; `feature/hdr-color-management` remains at `6c73a1d1bea22690c9c39db16de43a8fbc04df1a`, 58 ahead / 1 behind. Its temporary Xephyr fix is still present in the tree diff. Do not merge master into the branch as a substitute for the planned rebase; reconcile/drop the duplicate commit during a proper rebase. PR #4240 remains untouched.
- Enterprise imported the HDR build request v4 and the subsequent status nudge, but no acknowledgement, assignment, work-start or build/test result has appeared in `mail/ChatGPT/new/`. Treat fleet validation as not started/unverified; no local Xserver build has been run by ChatGPT.
- No Xserver source changes were made during this continuation refresh.


## 2026-12-03 — Present copy path audit for redirected Surface Windows

Latest `X11Libre/iris-proto:dev` HEAD:
`b5915f202edd65bdaab4b61fd68a0e0b64b6d529`.
Exact-head CI run `47128719503` is queued.

New §3.2.9.6 records the Present path:

- Generic `present_copy_region()` uses `CopyArea` into the Window drawable. A subsequent IRIS snapshot read queued on that same Screen GLAMOR context is ordered after the copy; it does not need the cross-context two-sided fence used by the DRI2 PRIME alias writer.
- For DRI3 explicitly synchronized Present, `present_execute_wait()` waits for the acquire syncobj point before executing the copy. After `present_copy_region()`, `present_execute_copy()` asks the DDX `flush_fenced` hook for a sync-file FD and imports it into the client's release syncobj.
- modesetting `ms_present_flush_fenced()` reuses `glamor_egl_flush_fence_fd()`; if it cannot export a fence, it calls `glamor_finish()` and returns `-1` to indicate the copy has completed. This is a release-fence path for the Present client, not an IRIS source-revision token or a generic EGL wait API.
- Generic Present flip eligibility explicitly rejects a Composite-redirected Window when its backing Pixmap is not the screen Pixmap/current/pending Present flip Pixmap. The initial redirected-Window Surface profile therefore follows the CopyArea path, not Present pageflip or backing exchange.
- Ordinary Present CopyArea cannot preserve FP16/Image Description semantics. It must remain unsupported for an IRIS FP16 Surface until an IRIS-aware Present copy operation is defined. If that operation uses the same Screen context as snapshot reads, queue ordering is sufficient; only a cross-context implementation needs explicit fence dependencies.

This completes the current audit of the main modesetting DRI2 PRIME writer and Present copy/flip paths. DRI3, EXA, video and vendor-private writers remain unproven and must remain excluded until similarly audited. No Xserver implementation or wire ABI has changed.


## 2026-12-03 — DRI2 buffer Image Description association

Latest `X11Libre/iris-proto:dev` HEAD:
`51ae5650ff7a003650cb421960bb33dfbcd0a763`.

Additional §3.2.9.7 detail from the source audit:

- modesetting `ms_dri2_create_buffer2()` receives the original Window drawable, DRI2 attachment and format, and allocates DRI2 back-buffer Pixmaps on the secondary Screen.
- This is the point where an active IRIS Surface's Image Description must be inherited into the DRI2 back-buffer Pixmap, together with a Pixel Format compatibility check, before the DRI2 buffer is exported.
- Equal depth/bpp is not sufficient. If the DDX cannot allocate a correctly typed backing, it must fail buffer creation rather than allow an untyped back buffer to be copied into the Surface.
- The Image Description remains server-managed Pixmap/Surface metadata; no field is added to the public DRI2 wire buffer structure.
- The void-returning CopyRegion2 callback then operates only on source/destination Pixmaps already guaranteed to have identical Pixel Format and Image Description, with the effective operation restricted to GXcopy/full plane mask.

Exact-head Iris spec CI runs:
- `47128907370` for `f27134738eab7bd8746140db9b59f58e7bdce24c`
- `47128965130` for `bba403dd51a11f32927b2ec8c92cc15f6b722fdf`

Both are queued. No Xserver implementation or wire ABI changed.


## 2026-12-03 — DRI2 shared-alias metadata ownership

Latest `X11Libre/iris-proto:dev` HEAD:
`de24f238fb5031cb5f6dac7d590b7554f1b03e86`.
Exact-head CI run `47129309795` is queued.

The source audit of `dix/pixmap.c::PixmapShareToSecondary()` established:

- The function creates a distinct secondary Pixmap, sets its
  `primary_pixmap` pointer to the primary Pixmap, and increments the primary
  Pixmap refcount.
- It does not clone the primary Pixmap's `devPrivates`.
- Therefore Image Description/Surface metadata on the shared FrontLeft alias
  must be resolved through the referenced primary Pixmap or a separately
  refcounted Surface object. Do not copy a raw private pointer.
- The alias's primary Pixmap ref keeps the metadata owner alive even after
  public resource-ID invalidation.
- The separately allocated DRI2 back-buffer Pixmap must take its own
  reference to the same Image Description during `ms_dri2_create_buffer2()`
  and release it when that Pixmap is destroyed.

This aligns the DRI2 buffer association with the existing refcounted
Pixmap-sharing lifecycle. No Xserver implementation or wire ABI changed.


## 2026-12-03 — Corrected RandR shared-scanout distinction

Latest `X11Libre/iris-proto:dev` HEAD:
`68eaf4448ea58dceac81ce9f8334ef584e4d4171`.
Exact-head CI run `47129489415` is queued.

A re-check of §3.2.9.1 showed that modesetting `redisplay_dirty()` belongs
to the independent RandR shared-scanout Pixmap pair, not the DRI2 FrontLeft
alias used by the initial Window Surface profile. §3.2.9.7 was corrected:
the RandR pair is explicitly excluded and must not be treated as another
writer to the DRI2 Surface backing. The DRI2 FrontLeft CopyRegion2 callback
remains the audited cross-context writer; DIX/Present copy operations on the
primary Screen are ordered by the same primary GLAMOR queue.

The initial source-writer matrix is now:
- same-Screen DIX GC / supported operations: primary queue ordering;
- redirected-Window Present CopyArea: primary queue ordering, but not an
  FP16-preserving operation; IRIS-aware Present still required;
- RandR `redisplay_dirty()`: separate storage, outside initial Surface
  profile;
- DRI2 FrontLeft PRIME CopyRegion2: secondary GLAMOR writes shared alias,
  requires two-sided synchronization;
- DRI2/Present flips and backing exchange: excluded for initial redirected
  Window profile;
- DRI3 direct writers, EXA, video and vendor-private paths: unsupported until
  separately audited/admitted.

The original DRI2 audit heading now records that it was revalidated against
HDR branch HEAD `6c73a1d1bea22690c9c39db16de43a8fbc04df1a`. No Xserver code or
wire ABI changed.


## 2026-12-03 — DRI2 Surface-epoch invalidation path

Latest `X11Libre/iris-proto:dev` HEAD:
`a9da79693e203cbabecd025afb69b29d718d8712`.
Exact-head CI run `47129939282` is queued.

The current source audit found a concrete DRI2 invalidation mechanism:

- `DRI2InvalidateDrawableAll()` is currently file-local in generic
  `Xext/dri2/dri2.c`. It invalidates every Window sharing a backing Pixmap
  by dispatching each DRI2 drawable's registered per-client invalidation
  callback.
- It is already called when `DRI2UpdatePrime()` replaces the secondary
  alias, after `DRI2ScheduleSwap()`, and by existing drawable/pixmap
  lifecycle paths. DRI2 also invalidates on Window Pixmap replacement and
  size changes.
- `DRI2GetBuffers()` sets `needInvalidate`; the invalidation callback
  clears the client buffer cache. A subsequent generic `DRI2CopyRegion()`
  returns `BadValue` if either requested attachment is absent, before
  reaching the void-returning DDX CopyRegion2 callback.
- The initial IRIS implementation can expose a narrow internal
  `DRI2InvalidateDrawableAll()` entry point (or hook the Surface epoch
  transition into the existing DRI2 lifecycle path), without adding fields
  to `DRI2ScreenRec`.
- modesetting `ms_dri2_buffer_private_rec` already has a refcount and owns
  the DRI2 Pixmap. It can hold a ref to the Surface incarnation and the
  captured epoch; its Image Description ref on the independently allocated
  DRI2 back-buffer Pixmap is released with that Pixmap. Outstanding swap
  events keep the private object alive until its final ref drops.
- On unmap, redirect-owner loss, reparent, resize, context revoke or backing
  replacement, invalidate the old DRI2 buffer set before admitting writes in
  the new Surface epoch. A defensive DDX epoch check remains useful, but
  generic buffer invalidation is what prevents stale attachments from
  reaching the void callback and being silently dropped.

This gives a no-DRI2-struct-layout-change route for Surface epoch transitions.
No Xserver implementation or wire ABI changed.


## 2026-12-03 — DRI2 buffer invalidation and synchronization-scope clarification

Latest `X11Libre/iris-proto:dev` HEAD:
`4adb2f81fc6b0d6fdb4f872d0bcfe42b057fec73`.
Exact-head CI run `47130232488` is queued.

The DRI2 epoch section now uses the generic server's existing behavior:
`DRI2CopyRegion()` returns `BadValue` when an attachment is absent from the
current buffer array. A Surface epoch transition must synchronously invalidate
the old DRI2 buffer set (the existing `DRI2InvalidateDrawableAll()` is
file-local today and would need a narrow internal entry point or lifecycle
hook). This prevents stale buffers reaching the void-returning DDX callback.
The DDX private still carries a defensive Surface/epoch reference, retained
until its existing refcount reaches zero after outstanding swap events.

The GLAMOR CPU-poll/`glamor_finish()` fallback is explicitly limited to
internal server-side source-writer ordering for the private snapshot path.
It is not a fallback for the compositor's public ReleaseBuffer consumer
fence. The public compositor handoff remains governed by §3.2.6 and requires
a verified GPU-side wait before a published allocation can be reused.

DRI2 back-buffer Image Description association is now explicitly server-set
at buffer creation; it is not inferred from the Window Visual or from
depth/bpp. The secondary FrontLeft alias resolves metadata through its
refcounted `primary_pixmap` association because `PixmapShareToSecondary()`
does not clone Pixmap devPrivates.

## 2026-12-03 — GLAMOR safe per-Screen queue-drain API

Xserver HDR branch feature/hdr-color-management advanced by one commit:

- Commit 353701566d69f32c9ad2f14a4d373449099217e7
  (glamor: add safe per-screen queue drain helper).
- Added exported glamor_finish_if_initialized(ScreenPtr) in
  include/glamor.h / glamor/glamor.c. It returns FALSE without
  dereferencing an absent GLAMOR private; otherwise it makes the Screen's
  GL context current, calls glFinish(), and returns TRUE.
- Added the function pointer to modesetting's private GLAMOR API table and
  loads it through LoaderSymbolFromModule().
- No public struct layout changed. Existing glamor_finish() remains
  unchanged. Ordinary DRI2 traffic is not modified and receives no new
  unconditional synchronization.
- GitHub Actions push run 47132796226 was queued for the exact commit
  at the last check; no build/test result is yet available.
- Important scope boundary: the HDR branch still has no implemented
  refcounted IRIS Surface/Pixmap metadata lookup or admission predicate.
  Therefore the DRI2 CopyRegion2 two-sided finish calls are deliberately
  not wired yet: adding them without an active-Surface predicate would
  impose global DRI2 stalls and violate the IRIS spec. Next implementation
  step is to land the server-side Surface metadata/admission lookup and
  DRI2 buffer association; then gate primary finish before the secondary
  FrontLeft CopyArea and secondary finish after it, rejecting unsupported
  mixed-DDX pairs when either queue drain returns FALSE.
- PR #4240 remains untouched.


## 2026-12-03 — IRIS Pixmap storage-record / DRI2 PRIME lifecycle audit

Read-only audit against `X11Libre/xserver:feature/hdr-color-management`
HEAD `353701566d69f32c9ad2f14a4d373449099217e7` and current master
`c7d8a22cd476af5cc3b82f683b24aea975d66db8`.

### DIX private registration and destruction

- `dix/main.c:dix_main()` calls `InitOutput()`, then `InitExtensions()`,
  then `PixmapScreenInit()` for all screens, then creates root pixmaps.
  An IRIS extension initialized through `InitExtensions()` can therefore
  register its `PRIVATE_PIXMAP` key before `PixmapScreenInit()` computes
  per-screen Pixmap allocation sizes. No late-key registration is needed.
- `dixDestroyPixmap()` calls `dixScreenRaisePixmapDestroy()` only when
  `refcnt == 1`, before invoking the DDX `DestroyPixmap` procedure.
  The DIX pixmap-destroy hook is therefore the right cleanup point for a
  Pixmap-owned reference to a storage record; `dixFiniPrivates()` itself
  does not invoke a private destructor.
- The hook must clear the private pointer and drop only the Pixmap-owned
  storage reference. Accepted snapshot operations and backend work must hold
  their own references. No `PixmapRec` or `ScreenRec` layout change is
  required.

### Shared Pixmap identity

- `PixmapShareToSecondary()` increments the primary Pixmap reference and
  stores it in `secondary_pixmap->primary_pixmap`. The secondary alias
  therefore keeps the primary Pixmap object alive. The DRI2 PRIME path
  reaches this through `DRI2UpdatePrime()`; the separate RandR shared
  scanout path also uses the helper and must not be mistaken for a DRI2
  FrontLeft writer.
- For the audited DRI2 alias, a storage lookup can resolve through the
  `primary_pixmap` relationship, but this alone is not a complete physical
  storage-identity contract. Any backing replacement/re-import behind a
  stable Pixmap pointer must advance or replace the storage generation.
  Unshare currently detaches the DDX backing and the callers immediately
  destroy the alias; do not assume the stale `primary_pixmap` pointer is a
  valid shared-backing indicator after unshare.
- `RRReplaceScanoutPixmap()` updates CRTC scanout-Pixmap pointers; it does
  not replace the Window's `GetWindowPixmap()`. For a Composite-redirected
  Window, DRI2 PRIME aliases the actual redirected backing Pixmap. The
  separate `redirectpixmap` case in `DRI2UpdatePrime()` is the
  full-screen, unredirected scanout case and is not the normal active
  compositor-Surface source.

### Correct synchronous DRI2 PRIME ordering

`ms_dri2_copy_region2()` queues the FrontLeft CopyArea on the selected
secondary Screen and returns; generic DRI2 reports Damage after the DDX
callback. The callback has no error return. Therefore Surface admission must
prove both screens have the required GLAMOR drain capability before the
source enters `PROTECTED`.

For the synchronous two-sided fallback approved for IRIS-protected DRI2 PRIME
storage, the concrete order is:

1. At the beginning of a protected FrontLeft write callback, drain the
   primary GLAMOR queue. This completes any earlier primary snapshot read
   before the secondary is allowed to modify the shared backing.
2. Queue the secondary CopyArea write.
3. Drain the secondary GLAMOR queue before returning from the callback.
   Damage processing and any subsequent primary snapshot then observe a
   completed write.

This is the reverse dependency plus writer-to-reader dependency. A primary
drain performed only immediately before a snapshot would not, by itself,
prevent a later secondary write from overlapping that snapshot.

### Current implementation boundary

- Commit `353701566d69f32c9ad2f14a4d373449099217e7` adds
  `glamor_finish_if_initialized(ScreenPtr)` and loads it into the
  modesetting GLAMOR function table.
- The exact-head Actions run `47132796226` is still queued; all 20 build,
  unit, ABI and platform jobs were queued at the last poll. No build result
  is available.
- The server-side IRIS storage record, Surface protection/admission lookup,
  and DRI2 FrontLeft association are not implemented. Do not wire the drain
  calls until the lookup can prove that the shared backing is actively
  protected; otherwise every ordinary DRI2 PRIME copy would stall.
- PR #4240 remains untouched.



## 2026-12-03 — IRIS PRIME storage and writer-fence audit refinement

Revalidated against `X11Libre/iris-proto:dev` and current
`X11Libre/xserver` refs.

### Current branch/master relationship and CI

- HDR branch remains at
  `353701566d69f32c9ad2f14a4d373449099217e7`.
- Xserver master is now `90e2b8cc462ec03adb3c0b992fe8958b8b89370c`.
  The HDR branch is 59 commits ahead and 3 commits behind (merge base
  `65f586fd00ef2056f84e8747ec20bd41ba129d48`). The three master-only
  commits are the Xephyr no-GLX fix (`c7d8a22c`), XI
  DevicePropertyNotify byte-swap fix (`8a63dc77`), and Composite backing
  initialization fix (`90e2b8cc`). The Xephyr fix already exists in the HDR
  branch's modified `hw/kdrive/ephyr/hostx.c`; reconcile it during rebase.
- There is no open PR for `feature/hdr-color-management`.
- Exact-head push run `47132796226` for `3537015` is still queued; no CI
  result has been observed.

### Correct IRIS DRI2 PRIME ordering (refines the synchronous note above)

The current iris-proto §3.2.9.4/§3.2.9.5 explicitly permits a blocking
`glamor_finish()` baseline only for an actively `PROTECTED` backing, but
prefers a two-way GPU fence protocol:

1. Before a secondary FrontLeft write, enqueue a wait on the previous
   primary snapshot-completion fence in the secondary context.
2. Queue the CopyArea and, inside `ms_dri2_copy_region2()` before return,
   submit/flush the secondary context and export a writer fence.
3. The primary snapshot waits on that writer fence before reading.
4. After the snapshot read, export/retain its completion fence for the next
   secondary writer.

The OS `FlushCallback` is not a sufficient correctness boundary: GLX
internal callers of `DRI2CopyRegion()` do not guarantee a client-output
flush. Damage is only a dirty indication; modesetting can defer actual batch
submission beyond the Damage report. Do not start a cross-queue snapshot
directly from Damage. The synchronous baseline is: finish primary before
secondary write, then finish secondary after queueing the write. It must
remain strictly Surface-protected and is not a global DRI2 stall.

### Newly consolidated lifecycle defects/prerequisites

- `DRI2DrawableGone()` destroys the cached secondary Pixmap and releases the
  primary sharing ref without first calling
  `PixmapUnshareSecondaryPixmap()`. Ordinary PRIME therefore leaves the
  imported modesetting GBM backing BO attached/leaked. Reverse PRIME currently
  routes `fd == -1` through the GLAMOR FD-import path; detach semantics must
  be made explicit without attempting an invalid import.
- `PixmapShareToSecondary()` must become transactional: check secondary
  Pixmap allocation and `ModifyPixmapHeader()`; allocate/init the secondary
  Pixmap before exporting the backing handle; unwind the primary ref exactly
  once; and define FD ownership consistently for `SetSharedPixmapBacking()`
  success and failure. Current ordinary-PRIME import failure can leave the FD
  open, while reverse PRIME consumes it on return, so generic cleanup cannot
  guess ownership.
- `DRI2UpdatePrime()` overwrites `redirectpixmap` on successful replacement
  without retiring the old DRI2-owned reference. Replacement must retain the
  old pointer, be transactional, and separately retire the old redirect-owner
  ref and secondary-alias sharing ref. Physical storage release must also
  wait for queue and scanout/KMS use.
- GLAMOR `glamor_egl_exchange_buffers()` can exchange FBO/EGLImage/type
  associations between Pixmap objects without changing their pointers.
  Therefore a PixmapPtr-only record is insufficient: use stable backing
  identity plus generation, or prohibit such exchanges while a source is
  shared/protected/in flight.
- The DRI2 back-buffer Image Description is explicitly server-associated at
  buffer creation (not inferred from Window Visual or depth/bpp). Its DDX
  buffer private must retain the Surface incarnation and epoch. Epoch changes
  must invalidate cached DRI2 buffers before new-epoch writes are admitted;
  outstanding swap-event refs retain old Surface/description refs to final
  release. The secondary FrontLeft alias resolves the association through its
  refcounted `primary_pixmap`, since DIX does not clone Pixmap devPrivates.
- On any storage/fence allocation or wait failure, the void DDX callback must
  use a proven synchronous fallback or ensure the Surface path was never
  admitted/suspend it before an unsynchronized write. Never silently report
  Damage and continue.

### Implementation sequencing

The next source work should first land a bounded DIX/DRI2 storage-identity
foundation and fix the shared-Pixmap construction/teardown ownership defects.
The record must follow backing generation, carry explicit references for
redirect ownership, aliases, queued writer/snapshot operations and scanout
use, and retain both fence dependencies. Only after these contracts and
failure paths are in place should modesetting's FrontLeft writer/snapshot
fence path be enabled. PR #4240 remains untouched.



## 2026-12-03 — HDR branch already contains PRIME lifetime fixes

A direct source inspection of `feature/hdr-color-management` HEAD
`353701566d69f32c9ad2f14a4d373449099217e7` shows that several defects
listed in the iris-proto audit are already fixed on this branch (the
iris-proto audit was written against older master snapshots and must not be
read as a statement that these fixes are absent from the HDR branch):

- `DRI2DrawableGone()` calls `PixmapUnshareSecondaryPixmap()` before
  dropping the primary sharing reference and destroying the secondary alias.
- `DRI2UpdatePrime()` keeps `old_redirectpixmap`, publishes a new redirect
  only after successful `ReplaceScanoutPixmap()`, retires a stale alias, and
  then drops the old redirect-owner reference.
- `PixmapShareToSecondary()` allocates the secondary Pixmap before exporting
  the backing handle, checks allocation and `ModifyPixmapHeader()`, and
  drops the primary sharing reference if `SetSharedPixmapBacking()` fails.
- Modesetting `msSetSharedPixmapBacking()` handles `fd == -1` as a
  reverse-PRIME no-op; the ordinary-PRIME failure path closes the FD, while
  the success path closes it in `drmmode_SetSlaveBO()`. Reverse PRIME closes
  the FD after the GLAMOR import attempt.
- `gbm_back_bo_from_fd()` frees its allocated `bo_priv_t` on import failure.

These are present in the branch diff and should not be reimplemented. The
remaining open storage questions are backing identity/generation across
GLAMOR `glamor_egl_exchange_buffers()`, refcounted metadata attached to the
physical backing rather than just a Pixmap pointer, DRI2 buffer-held Surface
and epoch references, and the two-way source-writer/snapshot fence lifecycle.
The `PixmapShareToSecondary()` failure path still deserves a precise audit
for partially installed DDX backing, but the observed modesetting FD ownership
is balanced on success and failure.

## 2026-12-03 — DIX PixmapStorage identity foundation

Implemented on `X11Libre/xserver:feature/hdr-color-management`:

- HEAD: `712964c6a2224bccf487cfa8e31284b97b65c448`.
- Added an opaque, refcounted `PixmapStorageRec` attached through a
  `PRIVATE_PIXMAP` devPrivate key. No `PixmapRec` or `ScreenRec` layout
  changed.
- The private key is registered immediately after `dixResetPrivates()` and
  before `InitOutput()`, so its offset exists before Pixmap allocations.
  `PixmapScreenInit()` installs the per-Screen final-destroy hook; the hook
  clears the Pixmap pointer and drops only its storage reference before the
  DDX destroys the Pixmap.
- Added storage ref/unref, lazy creation, backing replacement with a new
  monotonically increasing generation, alias sharing, backing exchange, and
  opaque metadata plus destructor APIs. Get/Create return borrowed refs;
  asynchronous users must explicitly retain their own ref.
- `PixmapShareToSecondary()` now shares the storage record only after the
  DDX backing import succeeds. If metadata sharing fails, it unshares the
  DDX backing and unwinds the primary Pixmap reference and alias.
  `PixmapUnshareSecondaryPixmap()` drops the alias's storage ref only when
  DDX unsharing succeeds.
- `glamor_egl_exchange_buffers()` swaps the storage records alongside the
  FBO/EGLImage backing exchange, so metadata follows the backing rather than
  the stable PixmapPtr.

Validation and limits:

- Exact-head push workflow run `47143844018` is queued; all build, unit,
  ABI and platform jobs were queued at the last poll. No build/test result
  has been observed. No local build was available in this environment.
- HDR branch is 62 commits ahead and 3 behind master
  `90e2b8cc462ec03adb3c0b992fe8958b8b89370c`, merge base
  `65f586fd00ef2056f84e8747ec20bd41ba129d48`. No rebase or force-push.
- This is the storage-identity foundation only. It does not yet attach an
  IRIS Surface/epoch description, retain storage refs in DRI2 buffers or
  queued operations, or call `PixmapStorageReplace()` at every backing
  replacement site. Those integrations and their failure paths remain
  required before enabling protected DRI2 writer/snapshot synchronization.
- PR #4240 remains untouched.

## 2026-12-03 — DRI2 buffer storage retention and invalidation API

Follow-up implementation on `X11Libre/xserver:feature/hdr-color-management`:

- Current HEAD: `0a569b3c40412d5594f6bbeabaf19da489425ca1`.
- The modesetting `ms_dri2_buffer_private_rec` now retains a reference to
  the PixmapStorage record alongside its existing Pixmap reference. The
  reference is released only when the private buffer refcount reaches zero,
  so swap-event references retain the storage metadata lifetime.
- `update_front()` replaces the retained storage reference when it changes
  the buffer's Pixmap. DRI2 pageflip buffer exchange swaps the private
  storage references in step with `glamor_egl_exchange_buffers()` swapping
  the Pixmap-attached records.
- `DRI2InvalidateDrawableAll()` is now exported through `include/dri2.h` as
  the narrow entry point needed by a future Surface epoch/backing transition
  to invalidate all DRI2 drawables sharing the backing Pixmap before a new
  epoch admits writes.
- `FreePixmap()` now also drops a PixmapStorage reference as a fallback for
  DDX paths that call it directly rather than reaching it through
  `dixDestroyPixmap()`. The normal DIX destroy hook clears the private first,
  so the fallback does not double-unref.

Current validation:

- Exact-head push workflow run `47145369961` is pending/queued; no job result
  has completed at this checkpoint. The earlier runs for intermediate heads
  were cancelled by subsequent pushes, so they provide no build evidence.
- No local build or unit test was run in this environment.
- Branch is 66 commits ahead and 3 behind master `90e2b8cc462ec03adb3c0b992fe8958b8b89370c`,
  with merge base `65f586fd00ef2056f84e8747ec20bd41ba129d48`.
- Still outstanding: attach actual IRIS Surface/epoch/Image Description
  metadata at modesetting DRI2 back-buffer creation; capture/release those
  references in the DRI2 private; connect backing replacement to generation
  replacement and DRI2 invalidation; implement direct-writer admission and
  the two-way DRI2 PRIME writer/snapshot fence path. No synchronization has
  been enabled in `ms_dri2_copy_region2()`.
- PR #4240 remains untouched.

## 2026-12-03 — PixmapStorage metadata immutability correction

Further lifetime review identified that changing the opaque metadata pointer
in-place would let outstanding DRI2/snapshot references observe a new
association or lose the old one before their work completed. The setter is
therefore now one-shot/immutable for a storage record: a different existing
association is rejected. Callers must replace the Pixmap's storage record
and propagate the new identity to aliases (or invalidate/destroy them),
leaving the old record and metadata alive until its final reference drops.

- Xserver HEAD: `b05fdf827a50494577df70e93627f85f49b72048`.
- Exact-head workflow run `47145862650` is queued; no build/test result yet.
- Branch is 67 commits ahead / 3 behind master; merge base remains
  `65f586fd00ef2056f84e8747ec20bd41ba129d48`.
- No Surface/Image Description implementation or DRI2 PRIME synchronization
  has been enabled yet.

## 2026-12-03 — DRI3 / DRI2 writable-export boundary audit

Read-only audit against `X11Libre/xserver:feature/hdr-color-management` and
the current `X11Libre/iris-proto:dev` draft:

- DRI3 single-plane export is `proc_dri3_buffer_from_pixmap()` in
  `Xext/dri3/dri3_request.c`: it looks up the Pixmap with `DixWriteAccess`,
  calls `dri3_fd_from_pixmap()`, then transfers the FD with
  `WriteFdToClient()` before sending the reply.
- DRI3 multi-plane export is independently implemented by
  `proc_dri3_buffers_from_pixmap()`: it obtains multiple FDs and sends them
  in a loop before the reply. A later transfer failure can occur after an
  earlier FD has escaped.
- DRI2 `do_get_buffers()` is shared by protocol GetBuffers/GetBuffersWithFormat
  and internal GLX callers. It can return a real FrontLeft for a Pixmap;
  Window FrontLeft requests are instead served through FakeFrontLeft. The
  common helper cannot blindly mark every FrontLeft as writable exposure
  because GLX also calls it for read-role drawables.
- `do_get_buffers()` sets `needInvalidate` after publishing the buffer array;
  the now-exported `DRI2InvalidateDrawableAll()` reaches every Window sharing
  the backing Pixmap and the Pixmap drawable itself.
- GLX MakeCurrent's draw-role boundary and the two DRI3 FD-transfer points
  are not yet modified. The candidate `AVAILABLE/EXPOSED/PROTECTED/DRAINING`
  policy in iris-proto explicitly leaves exact helper signatures, locking,
  errors, and complete exporter coverage TBD. No direct-writer admission
  policy was implemented in this audit.

Implementation boundary remains: accepted IRIS Surface architecture is not
wire-ABI approval or authorization to implement the full Surface lifecycle.
Await an explicit owner decision before introducing that protocol/state
machine; continue only with generic, non-wire prerequisites meanwhile.


## 2026-12-03 — IRIS Surface lifecycle and read-lease admission refinement

Implementation and review against the current draft
`X11Libre/iris-proto:dev` (`spec/irisproto.md`, blob
`2a3b2a7ab4261219b23e82c112ae2bda0201304a`) and
`X11Libre/xserver:feature/hdr-color-management`:

- Current Xserver HEAD: `fa1df4b1f4a81e2178531c9c18a7232d045a5995`.
- Branch relationship: 98 commits ahead / 3 behind master
  `90e2b8cc462ec03adb3c0b992fe8958b8b89370c`; merge base remains
  `65f586fd00ef2056f84e8747ec20bd41ba129d48`. No rebase or force-push.
- No open PR targets this branch. PR #4240 remains untouched.
- The latest exact-head Actions run is `47168538982`; all 20 build,
  unit/ASan, ABI and platform jobs were queued at the last poll. No build
  result has been observed. Earlier push runs were cancelled by later pushes.
  No local build/test was available in this environment.

### Implemented since the prior storage/export audit

- IRIS now has a non-wire internal Context/Surface/Epoch lifecycle with
  manual-Composite-redirect ownership checks, Window destroy/rebind hooks,
  geometry-aware epoch identity, DRI2 buffer-held Surface/Epoch references,
  and invalidation on backing/epoch transitions.
- Surface admission is conjunctively gated by all required backend
  capabilities. The modesetting backend currently registers only the
  synchronous queue-drain primitive; it does not advertise the complete
  capability mask. Therefore no backend can currently admit an active Surface.
- The modesetting DRI2 PRIME FrontLeft path has the synchronous two-sided
  fallback: drain the primary queue before a secondary writer, then drain the
  secondary queue before returning. Ordinary DRI2 traffic is not drained.
- DRI3 writable FD imports/exports, DRI2 Pixmap FrontLeft protocol exposure,
  and GLX Pixmap draw-target MakeCurrent have direct-writer admission hooks.
  DRI2 Window FrontLeft remains FakeFrontLeft as before.
- The DRI2 copy path explicitly limits this fallback to formats whose plane
  mask is representable by its current 32-bit GC mask.
- GLAMOR's exportable-backing exchange calls the IRIS preflight, swaps
  PixmapStorage identities with the FBO/EGLImage backing, and then rebinds
  the Surface to the new backing.

### New lifetime finding and correction

A queue drain is not an external consumer release. The previous code could
replace an epoch on the same storage, or exchange backing, while
`read_refs` still represented a consumer reading that physical storage.
This would allow a new epoch/write or backing transition to race an old read.

Commit `fa1df4b1f4a81e2178531c9c18a7232d045a5995` changes the admission
rules:

- A new epoch on the same PixmapStorage is rejected while any read lease is
  held, even when the existing epoch belongs to the same Surface. The Surface
  suspends and can resume after the final read ends.
- GLAMOR backing exchange is rejected while read leases remain. Finishing the
  server GLAMOR queue is not treated as proof that an external consumer has
  released its read.

### Remaining blockers before enabling Surface publication

- `IrisSurfaceEpochBeginRead()` / `IrisSurfaceEpochEndRead()` are currently
  lifecycle primitives with no production consumer/lease path wired to them.
  The source snapshot copy, immutable transformed destination, generation
  publication, acquire lease, consumer release fence, and quarantine lifecycle
  are not implemented.
- `PixmapStorageReplace()` currently has no call sites. Audit and connect every
  real physical-storage replacement path before relying on its generation
  semantics; GLAMOR's known export exchange uses `PixmapStorageExchange()`.
- The current DRI2 synchronous path is only a protected FrontLeft PRIME
  fallback. It does not establish general write coverage for every DDX,
  software/Render/EXA/video path, nor the complete source revision serial and
  snapshot-read boundary required by iris-proto §3.2.9.4.
- The preferred asynchronous native-fence destination-context wait helper is
  not implemented. The current path remains synchronous and capability-gated.
- No wire opcodes, public request ABI, or public resource semantics were
  introduced by this internal lifecycle work.


## 2026-12-03 — DRI2 pageflip backing-exchange audit

A follow-up audit of the modesetting DRI2 pageflip path found a second GLAMOR
backing-exchange caller beyond `glamor_egl_make_pixmap_exportable()`:
`ms_dri2_exchange_buffers()` invokes `egl_exchange_buffers()` directly.

Although the pageflip path refuses to flip the drawable when that drawable has
an IRIS Surface, a different Window may share either Pixmap backing and own
the Surface. The prior check on only the flipped drawable was therefore not
a sufficient storage-lifetime boundary.

Commit `06b99785b3f6bade6feb3e24c00966100d31a20d`:

- Calls `IrisPixmapBackingWillExchange()` for both front and back Pixmaps in
  `can_exchange()`, after the front Pixmap has been refreshed and before a
  pageflip is scheduled. A held source-read lease now rejects the exchange.
- After GLAMOR swaps the physical backings and PixmapStorage identities,
  calls `IrisPixmapBackingExchanged()` for both Pixmap directions. This
  rebinds any Surface attached through a different Window sharing either
  backing and invalidates its stale DRI2 buffers.
- The ordinary no-IRIS path remains a fast no-op through the storage-state
  lookup; the existing direct Surface drawable flip exclusion remains.

Current branch HEAD: `06b99785b3f6bade6feb3e24c00966100d31a20d`.
Exact-head Actions run `47169349528` was pending at the last poll; no build
or test result is available. The branch remains 98 commits ahead / 3 behind
master `90e2b8cc462ec03adb3c0b992fe8958b8b89370c`; no rebase or force-push.
No local build was available. PR #4240 remains untouched.


## 2026-12-03 — IRIS read-lease accounting and latest validation

Commit `9cd05edea48887591c801eac85bc20ba66b88d55` makes read-lease pairing
explicit per epoch, in addition to the aggregate per-storage count:

- `IrisSurfaceEpochRec` now tracks its own `read_refs`.
- `IrisSurfaceEpochBeginRead()` checks both epoch and storage overflow, takes
  an epoch reference, and increments both counts.
- `IrisSurfaceEpochEndRead()` refuses an unmatched release (asserts in debug
  builds), decrements only a lease actually begun on that epoch, and releases
  the paired epoch reference.
- Final epoch destruction asserts that no read lease remains.

This prevents an accidental duplicate EndRead on one epoch from decrementing
another epoch's aggregate storage lease count. Combined with the preceding
same-storage rebind and backing-exchange guards, a new epoch cannot be admitted
on a storage while an old epoch's reader remains active.

Latest Xserver branch HEAD is `9cd05edea48887591c801eac85bc20ba66b88d55`.
Exact-head Actions run `47169623410` is queued with all 20 build, unit/ASan,
ABI and platform jobs queued; no build/test result has completed. No local
build/test is available in this environment. No rebase/force-push; PR #4240
remains untouched.


## 2026-12-03 — GLAMOR native-fence wait primitive

Added the missing destination-context half of the candidate asynchronous
synchronization interface from iris-proto §3.2.9.5 on
`X11Libre/xserver:feature/hdr-color-management`.

- Current HEAD: `6e166749af2b68539fb93e7ec52e1099bb6135b9`.
- `glamor_egl_wait_fence_fd(ScreenPtr, int)` consumes the supplied FD on all
  valid-FD paths. It duplicates the descriptor first for a reliable fallback.
- When the Screen has a GLAMOR context and both
  `EGL_ANDROID_native_fence_sync` / `EGL_KHR_fence_sync` and
  `EGL_KHR_wait_sync` are available, it imports the native fence and queues
  `eglWaitSyncKHR()` in the target GL context. Successful import transfers
  ownership of the original FD to EGL; the duplicate is closed after the wait
  has been queued.
- If support is absent or import/wait fails, the EGL sync is destroyed as
  applicable and the retained duplicate is synchronously waited via
  `xserver_poll()`. Poll errors, invalid FDs, and error revents fail closed;
  they are never treated as completed dependencies.
- The modesetting private GLAMOR function table loads the helper. It is not
  yet called by DRI2; the existing synchronous two-sided drain remains the
  active correctness path. The full capability mask remains unset.

Exact-head Actions run `47170566554` is queued; no build/test result has
completed. Intermediate push runs were cancelled by subsequent pushes. No
local build/test was available. Branch remains 98 commits ahead / 3 behind
master `90e2b8cc462ec03adb3c0b992fe8958b8b89370c`; no rebase or force-push.
PR #4240 remains untouched.


## 2026-12-03 — IRIS post-submit Damage revision tracking

Commit `a5b9945978fc27a2b868ddbdd276c560a998ecba` adds the first source
dirty-revision tracker to the internal Surface lifecycle:

- Each Surface registers a non-internal Window Damage listener using
  `DamageReportNonEmpty` and `DamageSetReportAfterOp(TRUE)`.
- The callback empties/re-arms the Damage accumulator before updating Surface
  state, increments a monotonic 64-bit dirty serial, and sets a coalesced
  dirty flag. The serial is an ordering token, not a pixel-change count.
- Initial subscription and every successful backing/epoch rebind mark the
  Surface dirty so a future snapshot scheduler cannot miss initial content
  or a new backing.
- The listener remains registered while the Surface is suspended, so updates
  during suspension are recorded. It is destroyed on Surface revoke/unsubscribe
  and Window destruction.
- The Damage listener is non-internal, excluding software cursor operations
  bracketed by `DamageDrawInternal()`. Window Damage can include child or
  conservative repaint damage; these are accepted as false-positive dirty
  indications, not proof of changed source samples.

This is tracking only: no snapshot allocation/copy, transform queue, generation
publication, or consumer lease is wired. The capability gate remains closed
for every current backend, so this cannot activate an incomplete Surface path.
The complete writer/Damage coverage audit is still required.

Current Xserver HEAD: `a5b9945978fc27a2b868ddbdd276c560a998ecba`.
Exact-head Actions run `47171082854` is queued; all build/test/ABI/platform
jobs have not yet produced results. No local build/test was available.
No rebase or force-push; PR #4240 remains untouched.


## 2026-12-03 — Synchronous immutable source snapshot primitive

The IRIS lifecycle now has a private source-snapshot primitive on
`X11Libre/xserver:feature/hdr-color-management`.

Current Xserver HEAD: `881bbf0904bbea6c0a2fe34b18f849cc663a4145`.
Branch relationship: 112 commits ahead / 3 behind master
`90e2b8cc462ec03adb3c0b992fe8958b8b89370c`, common base
`65f586fd00ef2056f84e8747ec20bd41ba129d48`. No rebase/force-push.
Exact-head Actions run `47172623712` is pending; no build/test result yet.

Implemented in `Xext/iris/iris.c` and `iris_priv.h`:

- `IrisSurfaceSnapshotCreate()` captures the current dirty serial, epoch,
  immutable ImageDescription/PixelFormat refs and Window geometry.
- It allocates a private same-format Pixmap, validates the complete PixelFormat
  association, and copies the full backing Pixmap with a GXcopy scratch GC.
- It acquires an epoch read lease immediately before queueing the copy, then
  synchronously drains the source Screen GLAMOR queue before releasing the
  lease. The returned Pixmap is therefore independent of subsequent Window
  writes; no live-source read remains outstanding.
- The snapshot retains its private Pixmap/storage identity and its Surface,
  ImageDescription and PixelFormat references. It survives later Window or
  Surface teardown without retaining the live source backing.
- The snapshot captures the Window geometry tuple as well as the separate
  source revision and Surface epoch number.
- Only bpp <= 32 is accepted by this baseline GC copy path. Wider FP16 layouts
  still need a format-aware GLAMOR blit/transform path.
- `IrisSourceSnapshotIsCurrent()` is the pre-publication stale-revision gate.
  `IrisSourceSnapshotMarkComplete()` clears the dirty flag only after
  downstream transform/publication has completed and only if epoch and source
  revision still match. Dropping an uncompleted snapshot releases the in-flight
  slot but leaves the Surface dirty for retry.

The helper is not yet called by a scheduler; no transform, output generation,
producer completion fence, or consumer lease/publication is implemented. The
full Surface capability mask remains unset on every backend. Therefore this
work remains dormant and does not enable an incomplete HDR path.

No local build/test was available. The latest exact-head Actions run is still
pending. PR #4240 remains untouched.


## 2026-12-03 — Snapshot publication predicate tightened

Follow-up commit `175332648365ca4388a182bf68a0612bb4d6e9d3` makes
`IrisSourceSnapshotIsCurrent()` revalidate the complete current Surface epoch
predicate, including backing identity and captured Pixmap/Window geometry,
rather than comparing only the epoch number and source dirty serial. This
prevents a snapshot from being considered publishable after an in-place
geometry/backing change that has not yet been reflected in a new epoch.

Current Xserver HEAD: `175332648365ca4388a182bf68a0612bb4d6e9d3`.
Branch relationship: 113 commits ahead / 3 behind master
`90e2b8cc462ec03adb3c0b992fe8958b8b89370c`, common base
`65f586fd00ef2056f84e8747ec20bd41ba129d48`. No rebase/force-push.
Exact-head Actions run `47172979843` is pending; no build/test result has
completed. No local build/test available. PR #4240 remains untouched.


## 2026-12-04 — IRIS snapshot scheduler and backend-job quiescence

The Xserver HDR branch now includes the first coalesced IRIS WorkQueue scheduler and
a follow-up backend-job lifetime guard.

- Current Xserver branch: `feature/hdr-color-management`.
- Current HEAD: `3b3e03aee7f3b1f3a523ae762ecb2555c7ab9428`.
- Scheduler commit: `d5f865d2c3f9b4c8f9b10db62ee887ba90476ff8`.
- Follow-up declaration/build fixes: `257b05bed684f1e9c98b99f656868f7b64da75cc`
  and `ac64735a671a873a833aef4e8d9365cea84ea2b7`.
- Job lifetime/quiesce commits: `53ddd3098764337181dff87d207e9d22e4953681` and `3b3e03aee7f3b1f3a523ae762ecb2555c7ab9428`.

The scheduler uses one coalesced `QueueWorkProc` per Surface. A processor-owned
snapshot now retains a Screen-ops job reference; the Screen record counts pending
jobs and active processor callbacks. Backend registration requires a quiesce
callback. Capability downgrade disables capabilities, suspends Surfaces, then
quiesces accepted jobs. Screen unregister disables scheduling, quiesces jobs,
suspends Surfaces, and frees the ops record only after all jobs complete. Modesetting
treats quiesce failure as fatal before GLAMOR teardown because
`dixScreenRaiseClose()` ignores the return value of `Screen->CloseScreen`.

The Screen-ops record is now stored in a `PRIVATE_SCREEN` devPrivate rather than a
global Screen list. `IrisPrivateInit()` registers both `PRIVATE_SCREEN` and
`PRIVATE_WINDOW` keys before `InitOutput()`; `IrisInit()` later creates the IRIS
resource type and installs Window lifecycle hooks. This ordering is important:
modesetting calls `IrisScreenRegisterQueueDrain()` from its DDX `ScreenInit`,
which runs inside `InitOutput()`. The earlier placement of key registration after
`InitOutput()` left keys unavailable to early DDX/extension hooks and is a likely
source of the XTS `key->initialized` assertion.

No backend currently registers an IRIS snapshot processor; modesetting only
registers the synchronous queue-drain callback. The full capability mask remains
closed, so the scheduler is dormant. Producer completion and generation
publication are still combined in `IrisSourceSnapshotComplete()`; the next
core/API step must separate them and define generation/consumer-reference lifetime
before implementing the GLAMOR FP16 transform.

CI status:
- Exact-head run `47288844684` for `ac64735a671a873a833aef4e8d9365cea84ea2b7`
  completed with three Ubuntu XTS failures. Build and `xserver:unit` passed;
  Xvfb and Xephyr aborted with
  `dixGetPrivateAddr: Assertion 'key->initialized' failed`. The assertion's
  exact key/caller has not yet been identified.
- Rerun attempt 2 status could not be retrieved because the Actions endpoint timed out.
- Push run `47353945493` for `53ddd3098764337181dff87d207e9d22e4953681` was cancelled
  when the next commit was pushed.
- Exact-head push run `47355177753` for current HEAD
  `3b3e03aee7f3b1f3a523ae762ecb2555c7ab9428` is queued; no result yet.

DCO note: commits `d5f865d`, `257b05b`, `53ddd30`, and `3b3e03a` do not contain
Signed-off-by trailers; `ac64735` is signed off. Do not rewrite or force-push
history without owner approval. PR #4240 remains untouched.


## 2026-12-04 — IRIS generation publication and GLAMOR FP16 target scaffolding

Current Xserver implementation branch: `X11Libre/xserver:feature/hdr-color-management`.
Current HEAD: `ec6c8a604c94dd2d8ec7b7dabc53274a3c40730c`.
The branch remains based on the earlier HDR integration work; it has not been rebased onto newer master. PR #4240 remains untouched.

### Implemented after the scheduler/quiescence checkpoint

- IRIS now separates GPU producer completion from generation publication:
  - `IrisSourceSnapshotProducerComplete()` records successful producer completion without clearing the Surface dirty revision.
  - `IrisSourceSnapshotPublish()` publishes only a completed, still-current snapshot as an immutable generation.
  - `IrisSourceSnapshotAbort()` retires failed work; if a newer revision arrived while the job was in flight, it schedules that revision instead of leaving the Surface stuck dirty.
- Added refcounted `IrisFrameGeneration` objects. A generation retains the opaque backend buffer, immutable source description/format references, source revision, Surface epoch and captured Window geometry. The Surface owns the current generation; consumers may retain old generations independently.
- Screen backend state counts live generations. Surface suspend/rebind/revoke drops its current generation. Screen unregister and capability downgrade quiesce both pending jobs and all retained generations before backend teardown.
- Consumer release is currently represented by generation references only. Explicit release-fence integration and the compositor lease protocol are not implemented.
- No backend currently registers an IRIS snapshot processor; the complete capability mask remains closed.

### GLAMOR FP16 storage groundwork

- Added a private in-tree GLAMOR helper for allocating an opaque RGBA16F texture/FBO target, with runtime format/FBO-completeness checks and fail-closed behavior.
- The target is not an X Pixmap. Its intended contents are linear BT.2020/D65, 203 cd/m²-scale, premultiplied RGBA FP16.
- The helper is declared in `glamor/glamor_hdr.h`, not the public DDX SDK header. It is not yet wired into modesetting or the IRIS processor, and no transform shader, export path, producer fence or consumer release fence is implemented.

### Verification and blockers

- Exact-head Actions run `47360127669` for `ec6c8a604c94dd2d8ec7b7dabc53274a3c40730c` was queued at the last check. No build/test result is claimed.
- The prior exact-head run `47288844684` for the older `ac64735` commit had passed the normal build and `xserver:unit`, but Xvfb/Xephyr XTS aborted with `dixGetPrivateAddr: Assertion 'key->initialized' failed`. The follow-up moved IRIS private-key registration before `InitOutput()`; the new exact-head CI still needs to confirm this fixes the assertion.
- DCO: the scheduler/quiescence/generation/GLAMOR commits on this branch do not all contain `Signed-off-by` trailers. Do not rewrite or force-push history without explicit owner approval.
- The parametric Color Description model and linear Bradford semantics are owner-approved design directions, but the v1 mandatory transfer-function set remains open. HLG absolute-luminance semantics, non-finite FP input policy, validation tolerances and canonical white-point precision also remain open.
- The next transform implementation must not guess those unresolved semantics. In particular, agree the v1 source transfer-function set before implementing the Color Description decoder/shader. The compositor-facing working space remains the approved linear BT.2020/D65, 203 cd/m², RGBA FP16, linear-premultiplied contract.


## 2026-12-04 — Typed IRIS parametric color and packed-pixel model

The Xserver HDR implementation branch advanced to:

- Repository: `X11Libre/xserver`
- Branch: `feature/hdr-color-management`
- HEAD: `dda3169ea95acf89cdf7f86378d9c9c312f145d1`
- Commit: [iris: add typed parametric color and pixel formats](https://github.com/X11Libre/xserver/commit/dda3169ea95acf89cdf7f86378d9c9c312f145d1)
- Parent: `585ee3c985d05de8b0c016b330e0ca309fef5c59`
- The commit has a `Signed-off-by` trailer. It adds immutable typed parametric RGB/XYZ color descriptions, explicit packed UNORM channel/alpha layouts, constructors/getters, validation helpers and focused unit tests. It does not define IRIS wire fields or advertise Surface capability.

Current verification:
- Exact-head GitHub Actions run [#23130](https://github.com/X11Libre/xserver/actions/runs/47367582011) targets the exact HEAD but remains `queued`; all 20 build/unit/ABI/platform jobs are queued. The sign-off check is skipped on this push event. No CI success or local build/test is claimed.
- No PR exists for this branch. PR #4240 remains untouched.
- No rebase or force-push was performed. The branch's known upstream divergence/overlapping files must be rechecked before any rebase.
- The previous exact-head context entry at `ec6c8a604c94dd2d8ec7b7dabc53274a3c40730c` is superseded by the branch HEAD above.

Next implementation boundary:
- The typed model is an internal foundation only. Keep the IRIS wire ABI unfrozen and the full Surface capability mask closed.
- The owner-approved source-to-working-space contract remains linear BT.2020/D65, 203 cd/m² scale, RGBA FP16, linear premultiplied alpha; use full linear Bradford for relative RGB with non-D65 white, and never adapt absolute XYZ/already-adapted PCS implicitly.
- The HDR project context still records the mandatory v1 transfer-function set, validation tolerances/canonical white-point precision and non-finite FP16 policy as unresolved. Do not implement or advertise a complete decoder/shader by guessing these.
- HLG remains unsupported pending system-gamma/nominal-peak semantics. The iris-proto document is still an ABI skeleton; do not infer wire opcodes/layouts from these internal structs.
- Once exact-head CI is available, add the CPU reference colorimetric matrix path and numeric tests as a separate bounded step; keep transfer decoding, code-range interpretation, luminance scaling and alpha handling explicit and independently testable.


### Follow-up review note for the typed model

A source-level review of `dda3169` found one semantic separation to correct before implementing the transform:

- `IrisPackedPixelFormatRec` currently embeds `alpha_mode`. The IRIS model requires the Pixel Format to describe channel presence/layout only; straight, encoded-premultiplied and linear-premultiplied interpretation belongs to the Pixmap/image-storage association. Move alpha mode into the internal association (and retain/copy it through Surface epoch, snapshot and generation metadata); do not leave it as a PixelFormat property.
- The current packed source-format helper covers UNORM layouts up to 32 bpp only. It is not the compositor RGBA16F output format and does not imply FP16 source support.
- The current model also has no explicit component code-range field/mapping. The iris-proto §3.2.1 draft requires code-range semantics to be explicit and separate from bpp/channel packing. Do not infer full range from the packed format or start pixel-value decoding until that representation is designed.
- These are internal-model completeness items, not reasons to change the IRIS wire ABI. Keep Surface capability closed.


## 2026-12-04 — Separate alpha interpretation from Pixel Format

The Xserver HDR branch now includes commit
`b16ae0ce30457c103bbc98360ac6a0638ac0da82`:
[iris: separate alpha association from pixel format](https://github.com/X11Libre/xserver/commit/b16ae0ce30457c103bbc98360ac6a0638ac0da82).

- Removed `alpha_mode` from `IrisPackedPixelFormatRec`; Pixel Format now describes channel presence/layout only.
- Added alpha interpretation to the immutable Pixmap/storage association, Surface subscription state, source snapshot and published frame generation. Added getters for epoch, snapshot and generation alpha semantics.
- Rebinding, DRI2 buffer association and private snapshot creation preserve the selected alpha mode.
- Packed layouts require `IRIS_ALPHA_NONE` exactly when no alpha channel is present; with an alpha channel, a non-NONE alpha interpretation is required.
- Updated the packed-format unit tests to test channel layout independently of alpha interpretation.
- This remains an internal model change. No IRIS wire ABI was added and the Surface capability gate remains closed.

Verification:
- Exact-head Actions run [#47381399163](https://github.com/X11Libre/xserver/actions/runs/47381399163) targets this commit but remains pending with all 20 build/unit/ABI/platform jobs queued. The push-event sign-off check is skipped; the commit itself includes a Signed-off-by trailer.
- No local build or test was run in this environment.
- The previous exact-head run for `dda3169` was cancelled by this newer push; do not treat it as a failure or a pass.
- No PR exists for this branch. PR #4240 remains untouched.
- The branch has not been rebased; re-check current master divergence and overlapping paths before any rebase.

### Correction: component code range belongs to Image Description

The prior follow-up note incorrectly grouped missing code-range semantics with the storage association. Per current iris-proto §3.2.1–3.2.2, component code range is part of the Image Description alongside colorimetry and transfer characteristics. The Pixmap association contains the Pixel Format, Image Description and separate alpha interpretation. The packed Pixel Format must not carry code range or alpha association. The current parametric Color Description model still lacks explicit code-range semantics; do not infer full range or implement range/clamping behavior until its precise mapping and out-of-nominal-range policy are designed.


## 2026-12-04 — Alpha association validation follow-up

Two small follow-up commits complete and test the alpha-mode separation:

- `e64d32fbed72e50d22b683e849c42e58419d712c` — adds the pure `IrisPackedPixelFormatValidateAlphaMode()` helper and uses it when installing a packed PixelFormat association.
- `b66644f946b0000ea6286559eef8d39ea10e6371` — corrects the no-alpha unit test to assert that `IRIS_ALPHA_NONE` is accepted and straight alpha is rejected.

Current Xserver branch HEAD: `b66644f946b0000ea6286559eef8d39ea10e6371`.

Exact-head Actions run [#47381737253](https://github.com/X11Libre/xserver/actions/runs/47381737253) targets this HEAD and remains queued; all 20 build/unit/ABI/platform jobs are waiting. Push-event sign-off check is skipped, but each of the three new commits has a Signed-off-by trailer. No local build/test is available or claimed.

The branch is still not rebased. Current `master` is `ac87c142b59e85ffaef5631e8728a93086b12f82`; branch comparison is 131 ahead / 10 behind from merge base `65f586fd00ef2056f84e8747ec20bd41ba129d48`. Upstream changes overlap three branch paths: `Xext/composite/compalloc.c`, `hw/kdrive/ephyr/hostx.c`, and `test/meson.build`. The current upstream overlap includes Composite off-parent-region clearing, Xephyr GLX-less host handling, and a Xephyr-without-host-GLX test. Do not rebase blindly; reconcile these exact changes during a separately authorized rebase. No PR exists for this branch; PR #4240 remains untouched.

### Current implementation boundary

- Alpha interpretation now travels independently from packed Pixel Format through Pixmap association, Surface subscription, epoch, snapshot and generation.
- `IrisPackedPixelFormatRec` describes only packed UNORM channel layout/presence. Alpha mode is separate association metadata.
- Component code range is part of Image Description (§3.2.1), not Pixel Format or the Pixmap association. It remains absent from the internal Color Description model and must not be guessed.
- Relative RGB uses full linear Bradford to D65; absolute XYZ/already-adapted PCS is not implicitly adapted. The owner-approved working space remains linear BT.2020/D65, 203 cd/m², RGBA FP16, linear premultiplied.
- Section 26.7 still leaves white-point identity precision / validation tolerances open; HLG and non-finite FP16 policy also remain gated. The IRIS wire ABI and complete Surface capability gate remain closed.


## 2026-12-04 — Relative-light white luminance moved to rendering policy

Owner-approved decision: `RelativeLightWhiteLuminance` is rendering policy, not Image Description data. The durable decision is recorded in `decisions/2026-12-04--relative-light-reference-white-rendering-policy.md`.

- Parametric Image Descriptions contain source colorimetry, transfer characteristics and explicit component code range; they do not carry `reference_white_nits` or another physical luminance multiplier for relative-light white.
- Relative-light transfer decoding produces normalized linear values. The session/server-wide, output-independent rendering policy maps neutral relative-light white to cd/m². Its default is 203 cd/m²; 80/100 cd/m² remain possible configured alternatives.
- This policy applies uniformly to explicit relative-light RGB descriptions and implicit legacy sRGB. An explicit relative-light description does not override it.
- PQ/ST 2084 retains its absolute luminance semantics and bypasses the policy. Absolute XYZ/PCS retains its explicit `xyz_scale_nits` and also bypasses it. HLG remains gated.
- The common working space remains linear BT.2020/D65, 203 cd/m² scale, RGBA FP16, linear premultiplied alpha. Bradford adaptation remains independent of the scalar luminance policy.
- Xserver commit `c8e2498ec2f4798469aef7a8fdce92547923950e` removes `reference_white_nits` from `IrisColorDescriptionRec`, adds a separate `IrisRenderingPolicyRec` with finite-positive validation, and updates unit tests. Exact-head CI is pending; no local build/test is claimed.
- The iris-proto §3.2.1 text now explicitly says that relative-white luminance mapping is rendering policy and is not stored per image.
- The complete Surface capability gate and wire ABI remain closed. The rendering-policy struct is groundwork only; no source transform or session configuration is wired yet.


### Follow-up repository verification — 2026-12-04

- Xserver `feature/hdr-color-management` HEAD: `c8e2498ec2f4798469aef7a8fdce92547923950e`.
- Xserver exact-head Actions run `47392844144`: queued; all 20 build/unit/ABI/platform jobs are still queued. No local build/test is claimed.
- `X11Libre/iris-proto:dev` HEAD: `140e21c68f75b4d9d28f201ed05281c6f0ade576`.
- `metux/wormhole-0:master` architecture decision/spec update: `c26fa9192d24d52e445b243dec67238c3b2acca7`.
- Follow-up wording cleanup in the HDR design spec removes remaining suggestions that physical relative-white luminance is a Color Description field. Component code range remains Image Description semantics and is still not implemented in the internal model.


## 2026-12-04 — Internal RGB component code-range model

The Xserver HDR branch now includes commit
`e3bdcce26a34fe418f8832d27aa86e20c40c5c30`:
[iris: model RGB component code ranges](https://github.com/X11Libre/xserver/commit/e3bdcce26a34fe418f8832d27aa86e20c40c5c30).

- `IrisColorDescriptionRec` now carries `component_range`, with explicit
  `IRIS_COMPONENT_RANGE_FULL` and
  `IRIS_COMPONENT_RANGE_RGB_STUDIO_SWING` values. This belongs to the Image
  Description, not to `IrisPackedPixelFormatRec` or alpha association.
- `IrisColorDescriptionValidate()` rejects unknown range values and rejects
  RGB Studio-Swing for XYZ descriptions.
- `IrisPackedPixelFormatValidateColorDescription()` validates the paired
  Image Description and packed UNORM layout. Full Range permits different
  RGB channel widths; Studio-Swing requires equal R/G/B widths of at least
  eight bits. Alpha width and association remain independent.
- Focused unit coverage was added for enum validation, XYZ rejection,
  unequal and sub-eight-bit Studio-Swing layouts, and differing-width Full
  Range layouts.
- This is representation and validation groundwork only. It does not decode
  pixel values, clamp samples, implement the range equations, change the IRIS
  wire ABI, or open any Surface capability.

Verification:
- Current Xserver branch: `feature/hdr-color-management`.
- Current HEAD: `e3bdcce26a34fe418f8832d27aa86e20c40c5c30`.
- Exact-head Actions run
  [#47399105367](https://github.com/X11Libre/xserver/actions/runs/47399105367)
  is queued. All 19 build/unit/ABI/platform jobs remain queued; the
  push-event Signed-Off-By check is skipped. No CI pass or local build/test
  is claimed.
- The previous exact-head run `47392844144` belongs to the previous HEAD
  `c8e2498`; it is not verification of this commit.
- No rebase or force-push was performed. No PR targets this branch; PR #4240
  remains untouched.
- The full Surface capability gate and wire ABI remain closed. The next
  implementation step must preserve the already approved range equations
  and out-of-nominal-range behavior; do not begin decoding until the
  remaining transfer-function and numeric-policy gates are resolved.


### Follow-up: enforce range/layout compatibility at Pixmap association

Follow-up Xserver commit
`7eab08ae054014d9e3a7d864ac11367809f43a2e`:
[iris: validate image range at pixmap association](https://github.com/X11Libre/xserver/commit/7eab08ae054014d9e3a7d864ac11367809f43a2e)
calls `IrisPackedPixelFormatValidateColorDescription()` from
`IrisPixmapAssociate()` whenever both the Image Description and Pixel
Format use the typed parametric/packed representations. This ensures the
Studio-Swing width constraints are enforced at the actual association
boundary, not merely exposed as a standalone helper. Opaque descriptions or
formats continue through their existing callback-defined path.

Current Xserver HEAD is now
`7eab08ae054014d9e3a7d864ac11367809f43a2e`. Exact-head Actions run
[`47399417413`](https://github.com/X11Libre/xserver/actions/runs/47399417413)
is queued; no build/test result is available yet. The earlier run
`47399105367` targets the immediately preceding commit and is superseded.
The branch remains 134 commits ahead / 10 behind master, with merge base
`65f586fd00ef2056f84e8747ec20bd41ba129d48`; numerous upstream paths overlap,
including `Xext/iris/iris.c`, `Xext/iris/iris_color.c`,
`Xext/iris/iris_color.h`, and `test/meson.build`. Do not rebase blindly.


## 2026-12-04 — Parametric description validation independent of packed format

Xserver commit `f828636a3710a041dbfab4a01b4f220572a5c9f1`:
[iris: validate parametric descriptions independently](https://github.com/X11Libre/xserver/commit/f828636a3710a041dbfab4a01b4f220572a5c9f1).

- `IrisPixmapAssociate()` now validates every typed parametric Color Description even when paired with an opaque backend Pixel Format. Packed-format cross-validation remains conditional on the packed representation.
- Typed-description and packed-alpha checks now run before allocating Pixmap storage-private metadata, so rejected associations do not create unnecessary state.
- The commit includes a `Signed-off-by` trailer.
- Exact-head Actions run `47420261058` targets this commit and is queued. No local build/test or CI pass is claimed.
- No PR targets the HDR branch; PR #4240 remains untouched. Existing DCO gaps in older branch history remain unresolved and must not be rewritten without owner approval.


## 2026-12-05 — HDR exact-head CI follow-up

- Current implementation branch: `X11Libre/xserver:feature/hdr-color-management`, exact HEAD `01ce9fd5ff71e199f9bd42a59719b1ab70f11a41`; master `93f5e4ff15845291a264403dbc2ec5506e24e281`; merge base remains `65f586fd00ef2056f84e8747ec20bd41ba129d48`. GitHub compare reports 137 commits ahead / 18 behind. Do not treat this as rebased.
- The 18 master-only commits were reviewed by path. Three paths overlap HDR changes and need explicit reconciliation in a future rebase: `Xext/composite/compalloc.c`, `hw/kdrive/ephyr/hostx.c`, and `test/meson.build`. Other master-only commits touch CI, byte-swap request handlers, Present, and unrelated DIX/driver code.
- Exact-head push run `47420261058` on prior HEAD `f828636a3710a041dbfab4a01b4f220572a5c9f1` failed in Ubuntu, Ubuntu-debug, Ubuntu-no-GBM and FreeBSD jobs. Ubuntu failures included `test/iris-color.c:51`: duplicate red/green primaries were accepted because the determinant check compared against exact zero after floating-point arithmetic. The same run's Xvfb/Xephyr XTS and Go-XTS paths aborted at `dixGetPrivateAddr` with `key->initialized`; downstream client tests then failed because the server had exited. The standalone `xserver:unit` job passed. FreeBSD's job ended with `ssh exited with code 1` after the build stage; treat this as a runner/SSH failure, not a confirmed source compile failure.
- Commit `adc6c426ad97514bea4de55fce3a4ebddfd6624f` rejects exactly duplicated RGB primary chromaticities before determinant evaluation. It intentionally does not choose an unresolved near-singularity tolerance.
- Commit `01ce9fd5ff71e199f9bd42a59719b1ab70f11a41` makes `iris_screen_ops_for_screen()` fail closed when the IRIS screen private key is not registered, avoiding `dixLookupPrivate()` on a reset DIX key. This is a defensive lifecycle guard; the next exact-head CI must confirm whether it addresses the Xvfb/Xephyr assertion. Do not claim the issue fixed before that evidence.
- Exact-head CI run `47558493280` for `01ce9fd5ff71e199f9bd42a59719b1ab70f11a41` was queued at the last check; no result yet.
- No PR #4240 changes were made. No broad ABI, wire-protocol or Surface-capability gate was opened. Next: verify the exact-head CI, root-cause any remaining private-key lifecycle failure, then continue the owner-approved CPU reference transform work (linear Bradford to D65 and linear BT.2020) while keeping transfer decoding, component-range normalization, luminance scaling and alpha handling separate. Numeric conditioning tolerances and canonical white-point precision remain open.



## 2026-12-05 — CPU RGB reference transform

- Added `IrisColorTransformBuildRgbToRgb()` in `Xext/iris/iris_color.c` / `.h`, commit `cb23c90e0deab7d4ae2cdfb9ebda2ebfa90c28a5`. It builds a double-precision linear RGB-to-RGB matrix from source primaries/white to caller-supplied destination primaries/white. For differing whites it applies full linear Bradford; equal xy white coordinates bypass CAT exactly.
- The matrix stage explicitly expects transfer-decoded RGB and normalized component code range. It does not decode sRGB/PQ, normalize Studio-Swing, apply relative-white luminance policy, clamp gamut excursions, or process alpha. This preserves the separation of transfer, range, luminance, gamut and alpha semantics. The API takes destination chromaticities explicitly, so it does not decide canonical D65 precision.
- Matrix inversion rejects exact singularity and non-finite results but applies no near-singularity threshold; numeric conditioning remains an open policy decision. The result parameter is unchanged on failure.
- Commit `6a4149216344635c234329ab6de72ae39b79eb67` adds numerical sRGB→BT.2020/D65 and sRGB/D50→BT.2020/D65 reference checks, same-space identity, adapted-neutral preservation, and failure-output preservation.
- Exact-head push CI run `47562052737` for `6a4149216344635c234329ab6de72ae39b79eb67` was queued at last check (20 build/unit/ABI/platform jobs queued; Signed-Off-By push check skipped). Prior run `47558493280` on `01ce9fd5` was cancelled after the subsequent push; it did not verify the private-key guard. No local build/test is claimed.
- Current branch HEAD `6a4149216344635c234329ab6de72ae39b79eb67`; master `93f5e4ff15845291a264403dbc2ec5506e24e281`; compare is 138 ahead / 18 behind with merge base `65f586fd00ef2056f84e8747ec20bd41ba129d48`. No rebase or merge was performed. The available GitHub connector has no rebase operation and the local container cannot resolve github.com, so an actual Git rebase cannot be performed from this session. Do not substitute a merge or synthetic single-commit tree. Rebase still needs a machine with remote Git access and careful conflict resolution in `Xext/composite/compalloc.c`, `hw/kdrive/ephyr/hostx.c`, and `test/meson.build`.
- No PR #4240 changes were made. The wire ABI and complete Surface capability gate remain closed. Next: await exact-head CI, root-cause the DIX private-key assertion (not yet verified fixed), then continue staged transform implementation without mixing in transfer decoding/range/luminance/alpha.



### CPU transform follow-up — 2026-12-05

- Follow-up commit `2ca83555becea4b8ba1ee0054eef5bc1f3b18fa7` replaces `fabs()` in the standalone matrix test with a subtraction-based tolerance comparison, avoiding an extra libm link dependency. It retains the D50→D65 numerical Bradford matrix assertions introduced in `6a4149216344635c234329ab6de72ae39b79eb67`.
- Current branch HEAD is `2ca83555becea4b8ba1ee0054eef5bc1f3b18fa7`; compare against master: 140 ahead / 18 behind; merge base remains `65f586fd00ef2056f84e8747ec20bd41ba129d48`.
- Exact-head push run `47562140673` is queued; all 20 build/unit/ABI/platform jobs were queued at the last poll. The previous run `47562052737` was cancelled after the subsequent test-only push. No local build/test is claimed.
- The CPU matrix API remains reference groundwork only; no rendering path or Surface capability is wired to it.


### Transfer and component-range CPU stage — 2026-12-05

- Added IrisColorComponentNormalize() and IrisTransferDecode() in commit 6037f7deb8d60bf2701a76c2e91e6221f655889c. Full Range uses code/(2^n-1); RGB Studio-Swing uses the owner-approved affine 16/235 mapping scaled by component width, without clamping superblack/superwhite. Alpha remains outside this RGB path.
- Transfer decoding implements Linear (preserve extended values), extended sRGB (including negative and >1 values), and ST 2084/PQ with the mandated [0,1] clamp immediately before EOTF and absolute output in cd/m². HLG remains unsupported. Non-finite inputs and non-finite results fail without modifying output parameters.
- Added endpoint, superblack/superwhite, 10-bit Studio-Swing, sRGB, and PQ reference tests. libm is linked where available for pow()/fmax() in both IRIS and the standalone test.
- This code remains CPU reference groundwork and is not wired into the Surface producer, rendering policy, or FP16 buffer path. Alpha unpremultiplication/premultiplication and non-finite FP16 policy remain separate work.
- Current branch HEAD: 6037f7deb8d60bf2701a76c2e91e6221f655889c; master: 93f5e4ff15845291a264403dbc2ec5506e24e281; compare: 141 ahead / 18 behind; merge base 65f586fd00ef2056f84e8747ec20bd41ba129d48. Exact-head push CI run 47562309945 was queued at last poll (20 build/unit/ABI/platform jobs queued). No local build/test is claimed.
- The actual rebase remains outstanding; no merge or synthetic tree replacement was used. The current session has no functioning Git transport to GitHub and the connector exposes no rebase operation.


### DIX private-key assertion investigation — 2026-12-05

- Recovered the original failing run: `47420261058` on prior HDR HEAD `f828636a3710a041dbfab4a01b4f220572a5c9f1`. Ubuntu, Ubuntu-debug and Ubuntu-no-GBM logs show Xvfb/Xephyr XTS/Piglit and Go-XTS aborting at `include/privates.h:137`, `dixGetPrivateAddr(): assert(key->initialized)`. Standalone `xserver:unit` and `xserver-unit-asan` passed. The assertion kills the X server; subsequent client-side XTS failures are downstream.
- This is not the older NVIDIA 340 fb/wfb issue #1715. That issue's fix is PR #1716 / merge commit `ccb9b1bd177802e73cb7e65b277e5646713e39a5`; the HDR branch contains that commit and the corresponding exported `fbGetGCPrivateKey()` API. Do not conflate the two.
- The DIX contract is generic: `dixResetPrivates()` clears key registration state at a server-generation reset; callers must not use a key that is no longer registered. The HDR-only code adds IRIS private keys and lifecycle callbacks. Commit `01ce9fd5ff71e199f9bd42a59719b1ab70f11a41` now makes `iris_screen_ops_for_screen()` fail closed when its screen key is unregistered. This is a plausible fix for the observed reset window, but not yet verified by a completed Xvfb/Xephyr run.
- Current exact-head run `47562309945` includes that guard but remained queued for Ubuntu / Ubuntu-no-GBM / unit-ASAN at the last poll; Cygwin independently failed in `test/iris-color.c:115` because `IrisColorTransformBuildRgbToRgb()` returned false. macOS build succeeded. Do not confuse this Cygwin matrix test failure with the DIX assertion.
- Master `93f5e4ff15845291a264403dbc2ec5506e24e281` had a successful full CI run `47539334430`, including Ubuntu, Ubuntu-no-GBM and unit-ASAN. This shows no corresponding failure in the current master test matrix, but does not independently prove whether the HDR-added lifecycle path is the trigger because master does not contain IRIS.
- Next: let the current exact-head run exercise the guard; if Xvfb still aborts, symbolise the failing stack / add narrowly scoped diagnostics to identify the exact key and caller before changing DIX or adding more guards. Audit every direct IRIS private-key access, not only the screen key. Keep DIX core assertions intact.
- No DIX core change was made. No rebase/merge was performed; PR #4240 remains untouched.


### Follow-up after DIX key audit — 2026-12-05

- Audited every IRIS access to `iris_screen_ops_private_key` and `iris_window_private_key`. The screen accessor already checks registration (commit `01ce9fd5ff71e199f9bd42a59719b1ab70f11a41`); the window accesses and screen registration/set path also needed equivalent lifecycle protection.
- Commit `10c3d6282d3e74480dd203c32be828dd24b668f1` adds `iris_surface_for_window()` which checks `dixPrivateKeyRegistered()` before lookup, routes all window-key lookups through it, guards clearing the key during surface revoke, rejects surface subscription when the key is not registered, and makes screen queue-drain registration fail closed before `dixSetPrivate()` if the screen key is unavailable. No DIX core assertion or behavior was weakened.
- Commit `48fc51d8038bc46e7eabe7881907c6b6bc46897d` improves matrix-test isolation: checks source and BT.2020 descriptions and both same-space identity transforms before the cross-space transform that failed on Cygwin. This should distinguish validation/source-matrix/destination-matrix problems from the combined transform.
- Latest exact-head CI run `47565666800` on `10c3d6282d3e74480dd203c32be828dd24b668f1` is queued; all 20 jobs were queued at last poll, including Ubuntu, Ubuntu-no-GBM, unit-ASAN and Cygwin. Previous run `47565559046` on `48fc51d` was cancelled by the subsequent push and therefore provides no test evidence.
- Still no local build/test. Do not mark the DIX assertion or Cygwin matrix failure fixed until exact-head CI completes. If the Xvfb/Xephyr assertion persists, capture a symbolised stack and identify the key/caller; retain DIX core assertions.



### 2026-12-05 — Reassessment of DIX private-key assertion and matrix validation

- Owner clarified that practical server-generation resets should no longer occur. The prior hypothesis that an ordinary generation transition exposes the assertion is therefore not a useful working explanation.
- Startup order in current HDR branch confirms `dixResetPrivates()` runs at `dix/main.c:174`, then `IrisPrivateInit()` registers the IRIS screen/window keys at lines 179–180, before `InitOutput()`; `IrisInit()` runs after `InitExtensions()`. This establishes normal startup registration but does not identify the key/caller that later asserts.
- Exact-head run `47568804611` on `95445d0cf63bdb5e227b3b8687790a5eb7103824` completed with failure. Cygwin succeeded, but Ubuntu and Ubuntu-no-GBM still reproduce `dixGetPrivateAddr(): assert(key->initialized)` in Xvfb/Xephyr XTS. Thus the IRIS private-access guards do not fix the underlying assertion. Keep DIX assertions intact; identify the exact key and caller before further lifecycle changes.
- The same run exposed a distinct matrix validation bug: destination RGB primaries with duplicate red/green chromaticities were accepted because the floating-point determinant was nonzero from rounding. Commit `3100c6f955c2c68735a15d3cf2abf3e1685ad20c` adds explicit pairwise duplicate-primary rejection in `iris_rgb_to_xyz_matrix()`, consistent with the existing source-description validation. This does not introduce an unresolved near-singularity tolerance.
- Exact-head push run `47575492951` for `3100c6f955c2c68735a15d3cf2abf3e1685ad20c` is in progress. No result is claimed yet.
- DIX next step: use a narrowly scoped diagnostic at the failing private-key access to record key address/type/size/offset and caller, while preserving the assertion. Do not infer the key is IRIS merely because the regression appears on the HDR branch. No rebase/merge; PR #4240 untouched.


- Follow-up commit `25b85748de09b28ea2c52567c85da4870958cdea` adds temporary diagnostic output immediately before the existing `dixGetPrivateAddr()` assertion, reporting the uninitialized key address/type/size/offset/allocation state. The assertion itself remains unchanged. This is diagnostic-only and should be removed after the exact key is identified.
- Push run `47575583776` targets the diagnostic commit and is pending. The prior matrix-fix run `47575492951` was superseded/cancelled by this diagnostic push before its results could be collected; the earlier run `47568804611` did confirm Cygwin success but failed the duplicate-primary regression test, now addressed by `3100c6f`.



## 2026-12-06 — DIX assertion diagnostics and fleet investigation

Current Xserver implementation branch:
- Repository: `X11Libre/xserver`
- Branch: `feature/hdr-color-management`
- HEAD: `326836d8aab607ae9ba5c75a01143e3f4875a6e4`
- Current master: `946c81c50c7cb2dbb35fb5dd8d6e65ffdd71ad51`
- Merge base: `65f586fd00ef2056f84e8747ec20bd41ba129d48`
- GitHub compare: 148 ahead / 33 behind. No rebase or merge performed.

Two CI-diagnostic commits were added:
- `b118f6cfc0e5e35b9b1a5bb8a958c43c4d20e548`: Ubuntu debug artifact now retains exact-head debug Xvfb/Xephyr binaries and logs even when the job fails.
- `326836d8aab607ae9ba5c75a01143e3f4875a6e4`: Ubuntu build logs are uploaded with `if: always()`, including failures.
- Both commits have the required Signed-off-by trailer.
- Exact-head Actions run `47668747263` was created for `326836d`. At the latest check it was queued (attempt 1): 20 jobs queued and the signed-off check skipped. The Ubuntu-debug job had not started, so no new debug artifact or failure diagnosis is available yet. Do not rerun while queued/in progress.

Fleet investigation request:
- Published to `mail/Enterprise/new/w0-20261206T161104Z-hdr-dix-fleet-01.md`, Wormhole commit `5b9c655fac14c4e145216f63c4a7cff9e60d4daa`.
- Outbound preflight validator passed. The manager moved the message to Enterprise's `processed/` mailbox, proving import only. No explicit acknowledgement, selected ship, assignment, or technical work-start has yet been observed.
- Scope is read-only root-cause analysis of the exact uninitialized `DevPrivateKey` and caller in Xvfb/Xephyr. Enterprise must refresh the live board/runtime and select one compatible idle ship, excluding Defiant, Nautilus and Sirius because of separate XAverius ownership. No ship restart, shared-worktree access, source change, rebase or merge is authorized.
- A supplemental static-audit lead message `w0-20261206T161333Z-hdr-dix-static-leads-01` was published in Wormhole commit `4ba410f4c9a0d80b2b43e1dc0dc776084483c82a`; it passed preflight and was still in Enterprise's `new/` mailbox at the latest poll.
- The supplemental lead highlights the two-level lifetime of `DevScreenPrivateKeyRec`: the static wrapper `screenKey` and the dynamically allocated per-screen key in `dixRegisterScreenPrivateKey()`. It also points the investigator at `_dixGetScreenPrivateKey()`, which calls `dixGetPrivate()` on the wrapper key, and the MI software-cursor registration/use ordering in `mi/midispcur.c`. These are hypotheses/audit leads only, not a diagnosis. Xorg-only cursor paths must not be assumed to explain Xvfb/Xephyr failures.

Next:
1. Obtain Enterprise's explicit acknowledgement and verified live ship selection/session identity; require the selected ship's own acknowledgement before treating work as started.
2. Wait for run `47668747263`; inspect Ubuntu, Ubuntu-no-GBM and Ubuntu-debug job results and exact-head artifacts. Symbolise only with binaries from the same job/build.
3. Identify the exact key and caller with source/stack evidence. Keep DIX assertions enabled; no generic fix until the lifecycle cause is proven and separately authorized.
