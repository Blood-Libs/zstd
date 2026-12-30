# Third-Party Notices and Attribution

This package (`zstd`) is an independent, clean-room implementation of the RFC 8878
Zstandard compression format (decoder, encoder, Finite State Entropy, Huff0 canonical
Huffman coding, raw and formatted dictionaries, skippable frames, multi-frame streams,
and XXH64 content checksums) written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`,
zero I/O, zero external dependencies, compatible with native targets, the Blood BIR VM,
and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

- **Project:** `ruzstd` (`KillingSpark/zstd-rs`)
- **Repository:** <https://github.com/KillingSpark/zstd-rs>
- **Commit studied:** `881ce5d` (`881ce5d137ebb8fbded75aea4ff6c23d1e87ff37`)
- **Original License:** MIT License
- **Original Author:** Moritz Borcherding (`KillingSpark`) and contributors

The RFC 8878 decoding and encoding structure, reverse-bitstream reservoir design,
FSE/Huff0 table layout, formatted dictionary header order, window-size guardrails,
`decodecorpus` interoperability vectors, formatted dictionary fixtures, and decoder
fuzzer crash regression artifacts were studied from `KillingSpark/zstd-rs` and
re-implemented idiomatically in pure Blood with full bounds validation and trap-free
decoding on untrusted inputs.

## Specifications Referenced

- Yann Collet and Murray Kucherawy (2021), *Zstandard Compression and the `application/zstd` Media Type*,
  IETF RFC 8878 (<https://datatracker.ietf.org/doc/html/rfc8878>).
- Yann Collet (Cyan4973), *xxHash — Extremely fast non-cryptographic hash algorithm* (XXH64 specification).
