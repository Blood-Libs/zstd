# zstd

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/zstd/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/zstd/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/zstd@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/zstd/](https://blood-libs.github.io/zstd/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.318 ms | 0.813 ms | **Blood 2.56× faster** |
| WASM32 `Oz` gz | 24.7 KiB | 46.3 KiB | -47% |
| Native ELF / RSS | 241.7 KiB / 2128 KiB | 409.2 KiB / 3208 KiB | -41% ELF |
| LLVM Tests | 27/27 passed (1.00s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

A complete, high-performance, 100% pure-Blood (`v0.0.26`) **RFC 8878 Zstandard (Zstd) decoder and encoder** with zero external dependencies, inspired by [`KillingSpark/zstd-rs`](https://github.com/KillingSpark/zstd-rs) (`ruzstd`).

- **Pure & portable (`caps: []`, `0 unsafe`, 0 external dependencies):** runs identically on native targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Full RFC 8878 decoder:** standard frames (`0xFD2FB528`), skippable frames (`0x184D2A50..=0x184D2A5F`), multi-frame concatenation, Raw/RLE/Compressed blocks, 1-stream and 4-stream Huff0 literals (direct 4-bit weights, FSE-compressed interleaved weights, and Treeless reuse), Predefined/RLE/FSE/Repeat sequence tables, repeat-offset history (including the `LL == 0` special case), overlapping match copy, XXH64 content checksum verification, and both raw and formatted (`0xEC30A437`) Zstd dictionaries.
- **Full RFC 8878 encoder:** emits 100% standard `.zst` frames with configurable levels (`0` uncompressed, `1..=2` fast hash table, `3..=9` hash-chain with lazy matching), automatic Raw/RLE/Compressed block selection with transactional state rollback on Raw fallback, length-limited (11-bit) canonical Huffman literals (1-stream, 4-stream, Treeless, RLE, Raw), adaptive RLE/Predefined/Repeat/Custom FSE sequences, repeat-offset encoding, dictionary compression, skippable frame emission, and XXH64 checksums.
- **Performance-first layout:** `@inline` 64-bit reservoir reverse bit reader, compact 4-byte `Copy` FSE entries and 2-byte `Copy` Huff0 entries, fused zero-allocation sequence decode+execution loop, exponential-doubling overlapping match copies, and conservative output pre-allocation.
- **Anti-zip-bomb & trap-free decoding:** enforces `DecodeLimits` (`max_output_size`, `max_window_size`, `max_frames`) before and during block expansion; verified trap-free against all 40 upstream `ruzstd` fuzzer crash artifacts and randomized fuzz campaigns.

## Installation

Add `zstd` to your Blood package:

```sh
blood pkg add github:Blood-Libs/zstd@v0.2.0
```

Or declare it in `package.blood`:

```blood
Package {
    name: "my_app"
    caps: []
    deps: [
        Dep {
            name: "zstd"
            source: .Git { url: "https://github.com/Blood-Libs/zstd.git", tag: "v0.2.0" }
        }
    ]
}
```

## Quick Start

### Compress and Decompress

```blood
let input: Vec<u8> = std.bytes.of_str("hello zstd! hello zstd! hello zstd!")
let compressed: Vec<u8> = zstd.compress(input.view_of())
let decoded: Vec<u8> = zstd.decompress(compressed.view_of())?
assert decoded == input
```

### Custom Compression Options & Frame Inspection

```blood
let opts: zstd.CompressOptions = zstd.CompressOptions {
    level: 5u8,
    checksum: true,
    dict_id: .None,
    single_segment: false,
    window_log: 17u8,
}
let compressed: Vec<u8> = zstd.compress_with_options(input.view_of(), opts)?

let info: zstd.FrameInfo = zstd.inspect_frame(compressed.view_of())?
if info is .Zstd(hdr) {
    assert hdr.has_checksum
    assert hdr.content_size == .Some(input.len())
}
```

### Bounded Decoding (`DecodeLimits`)

```blood
let limits: zstd.DecodeLimits = zstd.DecodeLimits {
    max_output_size: 1048576u64,   // 1 MiB output cap
    max_window_size: 8388608u64,   // 8 MiB window cap
    max_frames: 64u64,
}
let decoded: Vec<u8> = zstd.decompress_with_limits(untrusted_bytes, limits)?
```

### Raw & Formatted Dictionaries

```blood
// Auto-detects formatted (0xEC30A437) or raw content dictionaries:
let dict: zstd.Dictionary = zstd.Dictionary.parse(dict_bytes)?
let z: Vec<u8> = zstd.compress_with_dict(payload, dict, zstd.CompressOptions.default())?
let out: Vec<u8> = zstd.decompress_with_dict(z.view_of(), dict)?
```

### Multi-Frame Streams & Skippable Frames

```blood
let meta: Vec<u8> = zstd.write_skippable_frame(std.bytes.of_str("v1").view_of(), 0u8)?
let frame: Vec<u8> = zstd.compress(std.bytes.of_str("payload").view_of())
let combined: std.bytes.Bytes = std.bytes.Bytes.new()
combined.push_bytes(meta.view_of())
combined.push_bytes(frame.view_of())
let decoded: Vec<u8> = zstd.decompress(combined.view_of())?
```

## RFC 8878 & Upstream Parity Matrix

| Feature | Status | Notes |
|---|---|---|
| Zstd Frame Header (`0xFD2FB528`, FCS 1/2/4/8B, Window, Dict ID, Reserved bit) | Complete | Verified against official `decodecorpus` fixtures |
| Skippable Frames (`0x184D2A50..=0x184D2A5F`) & Multi-frame streams | Complete | Read, inspect, skip, and emit (`write_skippable_frame`) |
| Block Types: Raw (`0`), RLE (`1`), Compressed (`2`), Reserved (`3` rejected) | Complete | Full `Block_Maximum_Size = min(window, 128 KiB)` enforcement |
| Literals: Raw, RLE, Compressed (1-stream & 4-stream), Treeless | Complete | Direct 4-bit and FSE-interleaved Huff0 weights |
| Sequences: Predefined, RLE, Custom FSE, Repeat | Complete | Exact reverse bitstream & trailing-bit validation |
| Repeat-Offset History (`[1, 4, 8]` + `LL == 0` special case) | Complete | Both decoder and encoder emit/consume repeat offsets |
| Overlapping Match Copy (`offset < match_len`) | Complete | Exponential-doubling bulk copy + 1-byte RLE fast path |
| Content Checksum (pure-Blood XXH64, seed 0, low 32 bits) | Complete | One-shot `xxh64` + streaming `Xxh64Hasher` |
| Raw & Formatted Dictionaries (`0xEC30A437` + entropy tables + repeat offsets) | Complete | Verified against real official `zstd --train` dictionary + Treeless fixtures |
| Anti-Zip-Bomb Limits (`max_output_size`, `max_window_size`, `max_frames`) | Complete | Verified against 8/128/256 MiB window fixtures & RLE bombs |
| Encoder (levels `0..=9`, Huffman + FSE + LZ77 hash-chain + repeat offsets) | Complete | Multi-block, dictionary, and checksum framing |
| Streaming `io::Read` / `io::Write` incremental chunked codec | Not yet | Current API is slice/buffer-based (`decompress*`, `decompress_into`, `compress*`) |
| Dictionary training (COVER algorithm) | Not yet | Load pre-trained dictionaries via `Dictionary.parse` / `from_formatted` / `from_raw` |

## Limitations

- **Buffer-oriented API:** Decoding and encoding operate on in-memory `[u8]` slices and `std.bytes.Bytes` / `Vec<u8>` buffers (`decompress_into` allows buffer reuse). Incremental chunk-by-chunk streaming decoders/encoders are planned for a future release.
- **Dictionary training:** Creating new formatted dictionaries via COVER training is out of scope for `v0.1.0`; pre-trained formatted dictionaries produced by `zstd --train` and raw content dictionaries are fully supported.
- **Encoder dictionary tables:** `compress_with_dict` uses the dictionary's content history, repeat offsets, and dictionary ID, and writes explicit block entropy tables rather than inheriting formatted dictionary Huffman/FSE tables on block 0 (the decoder supports full Treeless/Repeat inheritance from formatted dictionaries).

## Verification

- `blood check` — clean (`ok: check`)
- `blood lint` — clean (`ok: 0 lint findings`)
- `blood test --engine vm` — 100% pass across XXH64 official vectors, FSE & 11-bit Huff0 unit tests, 17 official RFC 8878 `decodecorpus` `.zst` fixtures, 3 official window-limit fixtures (`8/128/256 MiB`), real official formatted dictionary + 4 Treeless/Repeat dictionary fixtures, all 40 upstream `ruzstd` fuzzer crash artifacts, multi-block (>300 KiB) & multi-level encoder→decoder roundtrips, and randomized `std.Tape` fuzzing.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `KillingSpark/zstd-rs` (`ruzstd` 0.9.2) using identical fixtures, identical FNV-1a 64-bit output checksums (`7611538416918244098`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Compress (fast level 1 + XXH64 checksum) and decompress 4 realistic payloads (133 KiB total: JSON API, HTTP logs, HTML5 table, and mixed RLE + periodic overlapping matches + high-entropy tail), verifying byte-for-byte roundtrip equality.

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.318 ms/call | 0.813 ms/call | **Blood 2.56× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2128 KiB | 3208 KiB | -34% |
| **Native ELF binary** (stripped release) | 241.7 KiB | 409.2 KiB | -41% |
| **Release build time** (cold) | 2.2s | 11.2s | 5.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.419 ms/call | 1.021 ms/call | **Blood 2.44× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 93.8 KiB / **35.3 KiB** | 136.8 KiB / 53.1 KiB | -34% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 52.4 KiB / **24.7 KiB** | 105.4 KiB / 46.3 KiB | -47% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=27 executed=27 passed=27 failed=0 skipped=0 refused=0` (1.00s) | — | 0 failed, 0 refused |

> **Honest note:** Pure-Blood RFC 8878 Zstandard encoder+decoder (with repeat-offset encoding, Huff0 4-stream, FSE, formatted dictionaries, and anti-zip-bomb limits) reaches **Blood 2.56× faster natively** with **-47% smaller `Oz` gzipped WASM** (`24.7 KiB` vs `46.3 KiB`), **-41% smaller ELF**, and **-34% lower RSS**.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
Inspired by [`KillingSpark/zstd-rs`](https://github.com/KillingSpark/zstd-rs) (`ruzstd`, MIT License, Moritz Borcherding).
