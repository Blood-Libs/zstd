# zstd

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/zstd@v0.1.0` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

A complete, high-performance, 100% pure-Blood (`v0.0.26`) **RFC 8878 Zstandard (Zstd) decoder and encoder** with zero external dependencies, inspired by [`KillingSpark/zstd-rs`](https://github.com/KillingSpark/zstd-rs) (`ruzstd`).

- **Pure & portable (`caps: []`, `0 unsafe`, 0 external dependencies):** runs identically on native targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Full RFC 8878 decoder:** standard frames (`0xFD2FB528`), skippable frames (`0x184D2A50..=0x184D2A5F`), multi-frame concatenation, Raw/RLE/Compressed blocks, 1-stream and 4-stream Huff0 literals (direct 4-bit weights, FSE-compressed interleaved weights, and Treeless reuse), Predefined/RLE/FSE/Repeat sequence tables, repeat-offset history (including the `LL == 0` special case), overlapping match copy, XXH64 content checksum verification, and both raw and formatted (`0xEC30A437`) Zstd dictionaries.
- **Full RFC 8878 encoder:** emits 100% standard `.zst` frames with configurable levels (`0` uncompressed, `1..=2` fast hash table, `3..=9` hash-chain with lazy matching), automatic Raw/RLE/Compressed block selection with transactional state rollback on Raw fallback, length-limited (11-bit) canonical Huffman literals (1-stream, 4-stream, Treeless, RLE, Raw), adaptive RLE/Predefined/Repeat/Custom FSE sequences, repeat-offset encoding, dictionary compression, skippable frame emission, and XXH64 checksums.
- **Performance-first layout:** `@inline` 64-bit reservoir reverse bit reader, compact 4-byte `Copy` FSE entries and 2-byte `Copy` Huff0 entries, fused zero-allocation sequence decode+execution loop, exponential-doubling overlapping match copies, and conservative output pre-allocation.
- **Anti-zip-bomb & trap-free decoding:** enforces `DecodeLimits` (`max_output_size`, `max_window_size`, `max_frames`) before and during block expansion; verified trap-free against all 40 upstream `ruzstd` fuzzer crash artifacts and randomized fuzz campaigns.

## Installation

Add `zstd` to your Blood package:

```sh
blood pkg add github:Blood-Libs/zstd@v0.1.0
```

Or declare it in `package.blood`:

```blood
Package {
    name: "my_app"
    caps: []
    deps: [
        Dep {
            name: "zstd"
            source: .Git { url: "https://github.com/Blood-Libs/zstd.git", tag: "v0.1.0" }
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

## Credits & License

MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
Inspired by [`KillingSpark/zstd-rs`](https://github.com/KillingSpark/zstd-rs) (`ruzstd`, MIT License, Moritz Borcherding).
