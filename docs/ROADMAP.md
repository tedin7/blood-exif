# Roadmap — `blood-exif`

> Pure-Blood EXIF, IPTC, and XMP metadata reader and lossless stripper for JPEG, PNG, and WebP (plus WebAssembly cdylib).

## What It Does Today

- Reads & losslessly strips metadata across JPEG, PNG, and WebP with `caps: []` and zero `unsafe`.
- Validates PNG CRCs, guards against cyclic TIFF IFD chains with `std.SecureMap`, and enforces strict default bounds (128 MiB file, 64 IFDs, 65,536 chunks/markers).
- Optional standalone `wasm_exif` `cdylib`.

**Capabilities & safety:** caps: [] (zero unsafe, zero FFI, zero external deps; optional wasm_exif cdylib)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `src/jpeg.blood` | JPEG marker scanner, `APP1` Exif/XMP, `APP13` IPTC IIM, `COM`, `APP2` ICC detection, and lossless strip. |
| `src/png.blood` | PNG signature + IEEE 802.3 CRC-32 validator, `tEXt`/`zTXt`/`iTXt`/`eXIf`/`tIME`/`pHYs`/`iCCP` reader, and lossless strip. |
| `src/webp.blood` | RIFF WebP reader (`VP8X`/`VP8 `/`VP8L`/`EXIF`/`XMP `/`ICCP`) and lossless strip updating `VP8X` flags and RIFF size. |
| `src/tiff.blood` | Shared TIFF `II`/`MM` IFD0, `ExifIFD`, and `GPSInfo` parser with cyclic-IFD protection (`std.SecureMap` + `max_ifds`). |
| `src/json.blood / src/lib.blood / src/types.blood` | RFC 8259 JSON summary (`inspect_json`), format detection, bounds, and public entry points. |
| `wasm/src/abi.blood` | Standalone `wasm32-unknown-unknown` exports (`exif_inspect_json`, `exif_strip`). |

## How We're Expanding It

### Expanded Metadata Formats

- Reassemble multi-segment JPEG `ExtendedXMP` payloads.
- Support optional Orientation tag preservation on strip so mobile photos stay rotated correctly when stripped.

### Compressed PNG Text & ICC Summaries

- Optional zlib decompression note/hook for `zTXt` / compressed `iTXt` entries while keeping default `caps: []`.
- Parse minimal ICC profile description/color-space header without full CMM parsing.

### Fuzzing & Real-Camera Corpus

- Add compact synthetic/real edge-case fixtures (big-endian TIFF `MM`, negative rational GPS refs, malformed progressive `SOS`, bad PNG CRCs).

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/blood-exif/issues) or start a thread in [Discussions](https://github.com/tedin7/blood-exif/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.
