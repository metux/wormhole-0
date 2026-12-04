# Owner decision: RGB component code-range semantics

**Date:** 2026-12-04  
**Status:** Approved for v1 design; wire ABI and implementation remain open.

## Decision

The IRIS Image Description explicitly identifies the component code range for RGB source samples. The range is source-encoding semantics, independent of Pixel Format, packed channel layout, component bit depth, and alpha association. The server must never infer it from output state or an implementation default.

### Full Range

For an unsigned UNORM component of width `n` bits and stored integer code `c`:

`x = c / (2^n - 1)`

Full Range is available for every otherwise-supported UNORM channel width. RGB channels may have different widths when Full Range is selected.

### Restricted Range

The only v1 restricted encoding is conventional RGB Studio Swing. It is valid only when R, G, and B have equal widths `n >= 8`. With `s = 2^(n - 8)`, nominal black is `16*s`, nominal white is `235*s`, and:

`x = (c - 16*s) / (219*s)`

Unequal RGB widths or widths below 8 bits make a Restricted Range description invalid. YCbCr and chroma-range semantics are not included.

### Out-of-nominal values

Range normalization is affine and does not clamp. Restricted Range codes below nominal black produce values below 0; codes above nominal white produce values above 1. The transfer function then handles these values as follows:

- Linear preserves all normalized values.
- sRGB uses the extended piecewise decoding function for all real inputs: `x <= 0.04045 ? x / 12.92 : ((x + 0.055) / 1.055)^2.4`.
- PQ clamps the normalized input to [0, 1] immediately before the ST 2084 EOTF, mapping superblack to 0 cd/m² and superwhite to 10,000 cd/m².
- Any future transfer function must define out-of-[0,1] behavior before being enabled with Restricted Range; otherwise the combination is rejected.

No later source-to-working transform may clamp negative or above-1 linear RGB merely because of gamut conversion or nominal working-space white. The PQ EOTF input clamp above is the explicit exception.

Alpha is independent: RGB range selection does not affect alpha, which is normalized from its own full representable UNORM range and handled according to the separate alpha association.

Implicit legacy integer RGB sRGB uses Full Range. Explicit Image Descriptions carry the range explicitly.

## Rationale

This keeps storage layout and source color interpretation separate, supports common SDR/HDR RGB buffers, preserves useful superblack/superwhite values where the transfer function permits them, and avoids pretending that PQ defines values outside its standardized input domain.

## Implementation boundary

This is an approved design decision only. The Xserver internal Color Description model does not yet represent component range. Do not implement pixel decoding, freeze a wire ABI, or open the IRIS Surface capability gate until the representation and remaining protocol validation rules are designed and reviewed.

## Required tests

- Full Range endpoints across supported component widths.
- Restricted Range nominal endpoints and representable extremes.
- Invalid Restricted Range channel-width combinations.
- Alpha independence from RGB range.
- Linear and extended-sRGB out-of-nominal preservation.
- PQ clamp at the EOTF boundary and exact luminance endpoints.
- Rejection of undefined transfer/range combinations.
