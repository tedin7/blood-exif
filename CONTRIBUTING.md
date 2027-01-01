# Contributing to `blood-exif`

Thanks for contributing to `blood-exif`! Contributions from both humans and coding agents are welcome. For a fast agent-ready prompt, see [`JOIN.md`](JOIN.md).

## Requirements

- [Blood](https://github.com/anomalyco/blood) toolchain `0.0.28` (verified in CI)

## Project Layout

| Path | What Lives Here |
| :--- | :--- |
| `src/jpeg.blood` | JPEG marker scanner, `APP1` Exif/XMP, `APP13` IPTC IIM, `COM`, `APP2` ICC detection, and lossless strip. |
| `src/png.blood` | PNG signature + IEEE 802.3 CRC-32 validator, `tEXt`/`zTXt`/`iTXt`/`eXIf`/`tIME`/`pHYs`/`iCCP` reader, and lossless strip. |
| `src/webp.blood` | RIFF WebP reader (`VP8X`/`VP8 `/`VP8L`/`EXIF`/`XMP `/`ICCP`) and lossless strip updating `VP8X` flags and RIFF size. |
| `src/tiff.blood` | Shared TIFF `II`/`MM` IFD0, `ExifIFD`, and `GPSInfo` parser with cyclic-IFD protection (`std.SecureMap` + `max_ifds`). |
| `src/json.blood / src/lib.blood / src/types.blood` | RFC 8259 JSON summary (`inspect_json`), format detection, bounds, and public entry points. |
| `wasm/src/abi.blood` | Standalone `wasm32-unknown-unknown` exports (`exif_inspect_json`, `exif_strip`). |

## Local Checks

Use the fast dev loop while iterating, then run the full CI gate before opening a PR:

```sh
# Fast inner loop
blood check --all-errors
blood test --dev

# Full verification gate (matches CI)
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

If modifying `wasm/`, also rebuild the WebAssembly `cdylib` target documented in `README.md`.

## Guidelines

1. **Preserve capability boundaries:** caps: [] (zero unsafe, zero FFI, zero external deps; optional wasm_exif cdylib). Do not add unnecessary capabilities, `unsafe`, or third-party dependencies.
2. **One focused change per PR:** Keep diffs minimal and add deterministic unit tests for behavior changes.
3. **Public hygiene:** Use a noreply Git commit email; never commit secrets, tokens, private paths, or personal data.
4. **Honest verification:** List the exact commands you ran in your PR description. If you did not run optional checks (root-only kernel tests, Android device builds, or WASM smoke tests), say so clearly.

## PR Checklist

- [ ] Focused diff addressing a single issue or feature
- [ ] `blood check --all-errors` passes
- [ ] `blood lint` reports 0 findings
- [ ] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes
- [ ] Tests added/updated for new behavior or bug fixes
- [ ] Documentation (`README.md`, `docs/ROADMAP.md`, `llms.txt`) updated if public API or limits changed
- [ ] Contributions are licensed under MIT (see [`LICENSE`](LICENSE))
