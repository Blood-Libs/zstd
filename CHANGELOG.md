# Changelog

All notable changes to `zstd` (Blood) are documented in this file.

## [0.2.0] - 2026-12-30

### Performance

Major pure-Blood speed-flip optimization pass preserving 100% public API compatibility, `caps: []`, `0 unsafe`, and `0` external dependencies across native x86_64, Blood BIR VM, and freestanding `wasm32-unknown-unknown`:

- **Sequence execution & LZ77 match copy (`decoder.blood`):**
  - Switched compressed block decoding to `std.bytes.Bytes.write_spare` + `SpareWriter` (`copy_within` with `std.simd.u8x16` 16/32-byte wild copies, `u64` copies, `offset == 1` RLE fill, and exponential doubling; inline `push_bytes`), eliminating per-match zero-fill and per-byte reallocation checks.
  - Replaced `ReverseBitReader` struct state with a single-register `bit_end` cursor performing a single `std.bytes.load_u64_le` refill and 6 branchless `(w >> 1) >> (63 - n)` bitfield extractions per sequence (OF/ML/LL extra bits + LL/ML/OF FSE transitions).
  - Kept repeat offsets `(rep0, rep1, rep2)` in scalar registers, folded `off_u > 0 && off_u <= fw` into `(off_u - 1) < fw`, unified RLE FSE tables as 1-entry slices (removing RLE branches from the hot loop), and hoisted dictionary-crossing match copies to `@cold copy_match_dict_spare`.
  - Enabled zero-copy Raw literals directly from `block_raw` and reused `FrameState`'s `buf<u8>` literals buffer, 2048-entry Huff0 LUT, and custom FSE `Vec<u64>` capacities across blocks without per-block allocations.
- **Huff0 decoder & encoder (`huffman.blood`):**
  - Packed Huff0 decoding into a single reused 2048-entry flat `[u16]` LUT (`(symbol << 8) | nb_bits`) indexed with `& 2047` (100% bounds-check-free in BIR).
  - Added 4-stream interleaved `decode_huffman_4streams_lut` decoding 16 symbols per refill cycle (4× ILP, 4× `std.bytes.load_u64_le` + 4× `std.bytes.store_u32_le` directly into `buf<u8>`) and unrolled 4-symbol-per-refill `decode_huff_tail_lut`.
  - Replaced `O(k²)` Huffman tree construction with a zero-allocation `O(k)` two-queue Van Leeuwen `build_huff_enc_from_counts`, packed `[u16; 256]` `(code << 4) | nb` encoder table, and 4-byte `load_u32_le` word-at-a-time `huff_enc_stream` (0 checked bounds in BIR).
  - Switched `read_huffman_weights` and `huff_enc_write_header` to stack-only `[FseEntry; 64]` and `[u8; 128]` buffers (zero heap allocations).
- **FSE tables & tANS codec (`fse.blood`):**
  - Pre-baked static `const` 64-bit `SeqFseEntry` decoder tables (`PREDEF_{LL,ML,OF}_SEQ`) and padded 64-entry `O(1)` branchless tANS encoder tables (`PREDEF_{LL,ML,OF}_ENC`, `PREDEF_{LL,ML,OF}_ST`).
  - Replaced `O(N)` `fse_enc_find_state` linear search with `O(1)` branchless `fse_enc_step_raw` and direct symbol-spread `build_fse_enc_from_probs` (eliminating intermediate decoder table build and insertion sort).
  - Added zero-allocation stack `read_fse_probs`, `read_fse_table_small`, `FseHeaderBuf` (`fse_enc_write_header_buf`), `encode_fse_interleaved_small`, and reusable `read_seq_fse_table_into`.
- **LZ77 & block encoder (`encoder.blood`):**
  - Added stack-allocated `[u32; 4096]` hash table for fast levels `1..=2` (`find_block_matches_fast_nodict`, zero heap allocation), 8-byte `load_u64_le` + XOR `trailing_zeros() >> 3` match measurement (`measure_match_nodict`, 0 checked bounds), 8-byte `is_uniform_bytes`, 4× `load_u32_le` literal histogram, and single-pass `LL_CODE_LUT` / `ML_CODE_LUT` pre-encoding into compact 12-byte `EncSeq` entries.
  - Eliminated intermediate `block_buf` allocation and block `memcpy` by encoding directly into `out` after a 3-byte placeholder header patched via `put_u24_le` (with `out.truncate(hdr_pos)` rollback on Raw fallback).
  - Replaced `BitWriter` in `encode_sequences_section` with a register-resident 64-bit accumulator and dedicated non-RLE fast loop (0 loop bounds checks in BIR), plus cached stack `FseHeaderBuf` in `SeqEncChoice.Custom`.
- **Bitstream & XXH64 (`bits.blood`, `xxhash.blood`):**
  - Switched little-endian loads/stores to intrinsic `std.bytes.load_u{16,24,32,64}_le` / `store_u{32,64}_le`, added `@overflow(wrap)` on bit/hash/codec hot paths, and split `@inline(always)` fast paths from `@cold` slow refill paths.
  - Delegated `xxh64`, `zstd_checksum`, and `Xxh64Hasher` to Blood stdlib's intrinsic-load `std.hash.xxh64` / `std.hash.Xxh64`.

### Tests

- Added `v020_fastpath_tests.blood` covering overlap match copy fast-paths (offsets `1, 2, 3, 4, 7, 8, 15, 16, 17, 32, 64, 512, 4096` × short/medium/long lengths), Huff0 1-stream & 4-stream LUT (direct & FSE weights, corrupt stream rejection), static vs dynamic FSE predefined table parity, wide-extra-bit slow sequence refill (`total_bits > 56`), FSE RLE/Predefined/Custom/Repeat modes, XXH64 streaming lane boundaries, and multi-block Raw rollback + `decompress_into` reuse.

## [0.1.0] - 2026-12-20

- Initial pure-Blood RFC 8878 Zstandard decoder and encoder release (`caps: []`, `0 unsafe`, `0` dependencies).
