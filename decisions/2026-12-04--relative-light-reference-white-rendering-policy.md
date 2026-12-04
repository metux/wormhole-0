# Decision: relative-light white luminance belongs to rendering policy

**Date:** 2026-12-04  
**Status:** Accepted  
**Scope:** XLibre HDR source encoding, IRIS Image Description, and source-to-working-space rendering

## Decision

1. An Image Description describes source encoding only: colorimetry, transfer characteristics/output light domain, and explicit component code range. It MUST NOT carry a physical luminance multiplier for relative-light white.
2. Relative-light transfer decoding produces normalized linear values. A separate rendering policy maps neutral relative-light source white to absolute luminance in cd/m².
3. The v1 policy is session/server-wide, output-independent, and applies uniformly to explicit relative-light RGB descriptions and implicit legacy sRGB sources. The default is 203 cd/m²; lower configured values such as 80 or 100 cd/m² remain possible.
4. PQ/ST 2084 already produces absolute luminance and bypasses the relative-light policy. Absolute-colorimetric XYZ/PCS preserves its explicit absolute scale and also bypasses the policy.
5. The common compositor working space remains linear BT.2020/D65 with neutral RGB=1 equal to 203 cd/m², RGBA FP16 and linear premultiplied alpha.
6. Changing the relative-light rendering policy, if runtime changes are supported, requires complete regeneration/publication of affected relative-light source generations. It must not produce mixed old/new mappings. Absolute PQ and XYZ sources are not affected solely by this policy change.

## Rationale

The source encoding and the physical rendering luminance are distinct semantics. A relative-light transfer function defines normalized light relative to source white; it does not, by itself, define the physical cd/m² assigned to that white in a particular composition environment. Storing that scale in each Image Description would make a rendering decision part of immutable source encoding, duplicate session policy across images, and diverge from the IRIS Image Description model.

The policy is independent of chromatic adaptation. Bradford adapts chromaticity/white-point relationships; the rendering policy supplies a scalar luminance mapping. A scalar commutes with the linear color matrices, but the implementation must use one defined convention.

## Consequences

- Remove `reference_white_nits` from the internal parametric RGB Color Description.
- Represent relative-white luminance separately as rendering-policy state; validate it as finite and positive.
- Do not let an explicit relative-light Image Description override the session rendering policy.
- Keep component code range in Image Description and separate from Pixel Format.
- Do not apply the relative-light policy to PQ or absolute XYZ/PCS.
- Keep the full IRIS Surface capability gate closed until the complete transform and lifecycle are implemented and tested.

## Supersedes

This decision supersedes the earlier wording in HDR specification sections 24.4, 25 and 26.3 that assigned per-Color-Description reference-white luminance to relative SDR sources, and the earlier statement that explicit Color Descriptions override the legacy SDR reference-white setting.
