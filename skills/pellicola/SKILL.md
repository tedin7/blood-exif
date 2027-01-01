---
name: pellicola
description: Pure-Blood EXIF, IPTC, and XMP metadata reader and lossless privacy stripper (exif) for JPEG, PNG, and WebP. Preserves compressed image pixel streams byte-for-byte while stripping GPS, camera tags, XMP, IPTC, and comments, with optional ICC/pHYs preservation and wasm_exif cdylib. Use when inspecting or scrubbing image metadata in Blood with caps: [].
---

# pellicola (`exif`)

Zero-capability (`caps: []`), zero-`unsafe` image metadata reader and lossless stripper for Blood.

## Install

```sh
blood pkg add github:tedin7/pellicola@v0.1.0
```

Inspect live signatures with:

```sh
blood map --sig
```

## Core API (`namespace exif`)

| Task | Call |
| --- | --- |
| Detect container format | `exif.detect_format(bytes)` -> `.Jpeg` / `.Png` / `.Webp` / `.Unknown` |
| Parse metadata struct | `exif.inspect(bytes)?` or `exif.inspect_with_limits(bytes, limits)?` |
| Inspect as RFC 8259 JSON | `exif.inspect_json(bytes)` |
| Lossless privacy strip | `exif.strip(bytes)?` or `exif.strip_with_options(bytes, opts, limits)?` |

### Strip Behavior

- **JPEG:** Drops `APP1` (EXIF/XMP), `APP12`, `APP13` (IPTC), `COM` (configurable), non-ICC `APP2`. Preserves `SOI`, `APP0`, `APP14` (configurable), `DQT`, `DHT`, `DRI`, `SOF*`, `SOS`, `EOI`, and `ICC_PROFILE` (`keep_icc: true`).
- **PNG:** Validates CRC-32; drops `tEXt`, `zTXt`, `iTXt`, `eXIf`, `tIME`. Preserves `IHDR`, `PLTE`, `IDAT`, `IEND`, `sRGB`, `gAMA`, `cHRM`, `iCCP` (`keep_icc`), `pHYs` (`keep_phys`), `tRNS`.
- **WebP (RIFF):** Drops `EXIF`, `XMP ` (and `ICCP` if `keep_icc: false`), clears `VP8X` flag bits, updates RIFF length header, keeps `VP8 `/`VP8L`/`ANIM`/`ANMF`/`ALPH` byte-for-byte.

## Verify Changes

```sh
blood check --all-errors
blood test --dev
blood test --release
blood lint
```
