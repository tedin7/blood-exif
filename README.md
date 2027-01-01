<p align="center">
  <a href="https://tedin7.github.io/pellicola/">
    <img src="site/headline.png" alt="pellicola — Analog Darkroom &amp; EXIF Privacy Stripper" width="838">
  </a>
</p>

<p align="center">
  <a href="https://github.com/tedin7/pellicola/actions/workflows/ci.yml"><img src="https://github.com/tedin7/pellicola/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://bloodpkg.org/pkg/tedin7/pellicola/"><img src="https://bloodpkg.org/badge/tedin7/pellicola.svg" alt="BloodPkg"></a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/pellicola/"><strong>Live Darkroom Stripper</strong></a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="JOIN.md">Join with an agent</a> ·
  <a href="CONTRIBUTING.md">Contributing</a> ·
  <a href="SECURITY.md">Security</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

Pure-Blood EXIF, IPTC, and XMP metadata reader and lossless stripper for **JPEG**, **PNG**, and **WebP**.

<p align="center">
  <a href="https://tedin7.github.io/pellicola/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="pellicola live demo preview">
    </picture>
  </a>
</p>

> **Independent community project.** This library is not part of the Blood standard library or official package set.

## Install

```sh
blood pkg add github:tedin7/pellicola@v0.1.0
```

Agent skill:

```sh
npx skills add tedin7/pellicola
```

## You need | You write

| You need | You write |
| --- | --- |
| Detect JPEG / PNG / WebP format | `exif.detect_format(bytes)` |
| Parse EXIF, GPS decimal, IPTC & XMP | `exif.inspect(bytes)?` |
| RFC 8259 JSON metadata summary | `exif.inspect_json(bytes)` |
| Lossless privacy strip (keep ICC) | `exif.strip(bytes)?` |
| Custom `StripOptions` & `Limits` | `exif.strip_with_options(bytes, opts, limits)?` |

## Features

- **Format auto-detection** (`exif.detect_format`): detects JPEG, PNG, WebP, or unknown from magic bytes.
- **JPEG**
  - Safe marker scanner handling `0xFF` fill bytes, standalone markers (`0x01`, `0xD0..0xD9`), and progressive multi-scan `SOS` entropy streams.
  - Parses `APP1` Exif (`"Exif\0\0"` + TIFF `II`/`MM`, IFD0, ExifIFD `0x8769`, GPSInfo `0x8825` to decimal latitude/longitude with N/S/E/W sign).
  - Parses `APP1` XMP (`"http://ns.adobe.com/xap/1.0/\0"`).
  - Parses `APP13` Photoshop `8BIM` resource `0x0404` IPTC IIM records (ObjectName, Keywords, Byline, BylineTitle, Headline, Credit, Source, CopyrightNotice, Caption).
  - Parses `COM` (`0xFFFE`) comment segments and detects `APP2` ICC profiles (`"ICC_PROFILE\0"`).
  - Extracts dimensions from `SOF*` markers.
  - **Lossless strip:** removes `APP1`, `APP12`, `APP13`, `COM` (configurable), and non-ICC `APP2` (keeps `ICC_PROFILE` by default via `keep_icc: true`). Preserves `SOI`, `APP0`/JFIF, `APP14` Adobe color transform (configurable via `keep_adobe_app14: true`), `DQT`, `DHT`, `DRI`, `SOF*`, `SOS` entropy streams, and `EOI` byte-for-byte.
- **PNG**
  - Validates the 8-byte PNG signature and every chunk's **CRC-32** (IEEE 802.3 polynomial `0xEDB88320`), reporting mismatches in `bad_crc_count` and `warnings`.
  - Parses `IHDR` dimensions, `tEXt`, `zTXt` (keyword, compression method, compressed byte length), `iTXt` (keyword, flags, language, translated keyword, uncompressed text), `eXIf` (via the shared TIFF/EXIF parser), `tIME`, `pHYs`, and detects `iCCP`.
  - **Lossless strip:** removes `tEXt`, `zTXt`, `iTXt`, `eXIf`, and `tIME` while preserving original bytes (and CRCs) of `IHDR`, `PLTE`, `IDAT`, `IEND`, `sRGB`, `gAMA`, `cHRM`, `iCCP` (when `keep_icc: true`), `tRNS`, `pHYs` (when `keep_phys: true`), and rendering/APNG chunks.
- **WebP (RIFF)**
  - Validates `"RIFF"` + size + `"WEBP"` and iterates chunks respecting even-byte RIFF padding.
  - Extracts dimensions from `VP8X`, `VP8 `, or `VP8L`.
  - Parses `EXIF` (both raw TIFF and `"Exif\0\0"`-prefixed) and `XMP `, and detects `ICCP`.
  - **Lossless strip:** removes `EXIF` and `XMP ` chunks (and `ICCP` if `keep_icc: false`), clears the `EXIF` (`0x08`) and `XMP` (`0x04`) flag bits (and `ICCP` `0x20` when stripped) in `VP8X`, preserves `VP8 `, `VP8L`, `VP8X`, `ICCP`, `ANIM`, `ANMF`, `ALPH` byte-for-byte, and updates the RIFF container size header.
- **JSON serializer** (`exif.inspect_json`): RFC 8259 escaped JSON summary with format, byte length, dimensions, ICC presence, bad CRC count, EXIF fields, decimal GPS coordinates, XMP, IPTC, comments, PNG text/time/phys entries, chunk count, and warnings.

## Parsed EXIF Fields

- IFD0: `Make`, `Model`, `Orientation`, `Software`, `DateTime`, `Artist`, `Copyright`
- ExifIFD (`0x8769`): `ExposureTime` (rational), `FNumber` (rational), `ISOSpeedRatings` / `PhotographicSensitivity`, `DateTimeOriginal`, `DateTimeDigitized`, `FocalLength` (rational), `UserComment`
- GPSInfo (`0x8825`): `GPSLatitude`, `GPSLatitudeRef`, `GPSLongitude`, `GPSLongitudeRef` (converted to signed decimal degrees, range-checked)

## Safety & Limits

- Pure library (`package.blood`): **`caps: []`**, zero `unsafe`, zero FFI, zero external dependencies.
- Visited TIFF IFD offsets are tracked with `std.SecureMap<u64, bool>` keyed with `std.crypto.SipKey` to guard against cyclic IFD chains and sub-IFD loops.
- Overflow-checked offset/size arithmetic and explicit default bounds:
  - `max_file_bytes`: 128 MiB
  - `max_markers`: 65,536
  - `max_chunks`: 65,536
  - `max_ifds`: 64
  - `max_tags_per_ifd`: 4,096
  - `max_text_bytes`: 64 KiB
  - `max_xmp_bytes`: 1 MiB
  - `max_iptc_entries`: 1,024

## Known Limits

- `zTXt` and compressed `iTXt` entries report compression method and compressed payload byte length without inflating zlib data.
- IPTC extended dataset lengths (high bit `0x8000`) are rejected with a warning.
- JPEG `APP2` ICC profiles are detected and counted; profile internals are not parsed.
- Multi-segment XMP (`ExtendedXMP`) is not reassembled.
- TIFF IFD1+ thumbnail data is not decoded; IFD0, ExifIFD, and GPSInfo are extracted.
- `std.SecureMap` in the pure library uses a deterministic `SipKey` mixed with input bytes because `caps: []` prohibits `std.sys.Random`; the `max_ifds` bound (default 64) strictly prevents HashDoS.

## Usage

```blood
import exif

fn main(bytes: [u8]) -> str {
    let fmt = exif.detect_format(bytes)
    let json = exif.inspect_json(bytes)
    let stripped = exif.strip(bytes) catch {
        _ => return json
    }
    json
}
```

## WebAssembly (`wasm_exif`)

The workspace member `wasm/` builds a standalone `wasm32-unknown-unknown` `cdylib` (`dist/blood_exif.wasm`):

```sh
blood build wasm_exif --target wasm32-unknown-unknown --emit cdylib -o dist/blood_exif.wasm
```

Exports:
- `alloc(size: usize) -> *mut u8`
- `dealloc(ptr: *mut u8, size: usize)`
- `exif_inspect_json(in_ptr, in_len, out_ptr, out_len) -> i32` (`>= 0` bytes written, `-2` output buffer too small, `-3` exceeds `i32::MAX`)
- `exif_strip(in_ptr, in_len, out_ptr, out_len, keep_icc, keep_phys, strip_comments) -> i32` (`>= 0` bytes written, `-1` invalid/empty/unknown/oversized input, `-2` output buffer too small, `-3` exceeds `i32::MAX`)

Also exports standard Blood WASM memory and runtime helpers (`memory`, `__wasm_call_ctors`, `blood_alloc`, `blood_free`, `__blood_last_trap_ptr`) with zero required imports.

## Help build it

```text
Clone https://github.com/tedin7/pellicola and read JOIN.md, AGENTS.md, and docs/ROADMAP.md.
Pick an open issue on GitHub, keep src/ caps: [] and zero unsafe,
verify with blood check && blood test --release && blood lint, and open a PR.
```

## Building & Testing

```sh
blood check --all-errors
blood test --dev
blood test --release
blood lint
blood build wasm_exif --target wasm32-unknown-unknown --emit cdylib -o dist/blood_exif.wasm
```

## License

MIT — see [LICENSE](LICENSE).

## AI Assistance

Parts of this library, its test suite, and documentation were authored with AI assistance and reviewed against Blood `0.0.19` checks, tests, and WebAssembly build verification.
