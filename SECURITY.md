# Security Policy

`pellicola` (`exif`) is a pure-Blood, zero-capability (`caps: []`), zero-`unsafe` EXIF, IPTC, and XMP metadata reader and lossless stripper for JPEG, PNG, and WebP.

## Scope & Guarantees

- **Zero capabilities:** No filesystem, network, clock, random, or FFI access in `src/`.
- **Cyclic IFD & HashDoS protection:** Visited TIFF IFD offsets are tracked with `std.SecureMap<u64, bool>` keyed with `std.crypto.SipKey` and capped at `max_ifds` (default `64`).
- **Explicit parser bounds:** `max_file_bytes` (128 MiB), `max_markers` (65,536), `max_chunks` (65,536), `max_ifds` (64), `max_tags_per_ifd` (4,096), `max_text_bytes` (64 KiB), `max_xmp_bytes` (1 MiB), `max_iptc_entries` (1,024).
- **CRC-32 validation:** PNG chunks are verified against IEEE 802.3 CRC-32 (`0xEDB88320`).
- **Lossless stripping:** Compressed pixel streams (`SOS`, `IDAT`, `VP8 `, `VP8L`) are copied byte-for-byte without decoding or re-encoding.

## Reporting a Vulnerability

Please report security issues privately via GitHub Security Advisories at:
https://github.com/tedin7/pellicola/security/advisories/new
