# Changelog

All notable changes to `capnp` are documented in this file.

## [0.2.0] - 2026-12-31

### Performance
Major wire-codec, packed-stream, arena-builder, and reader optimization pass preserving 100% public API compatibility, bit-for-bit Cap'n Proto wire parity, `caps: []`, and `0 unsafe`:

- **SIMD `u8x16.swizzle` packed stream encoder & decoder (`packed.blood`):**
  - Replaced byte-by-byte bit-masking and `Vec.push` loops in packing with 16-byte `u8x16` loads, `(v != 0).bitmask()`, and 1-instruction `u8x16.swizzle` (`vpshufb` / WASM `i8x16.swizzle`) via 4 KiB `PACK_LUT` + 256 B `POPCNT8` tables, pairing consecutive sparse words with `u8x16.alignr` and scanning literal/zero runs with borrow-free SWAR zero-byte masks and 16-byte SIMD copies.
  - Eliminated the intermediate `write_message_to_bytes` heap allocation and full-message copy in `write_packed_message` for single-segment builders by packing the framing header word and segment 0 directly into one output buffer.
  - Rewrote `unpack_words_into_cursor_ex` and `unpack_into` with 1-instruction `u8x16.swizzle` (`UNPACK_LUT`) for sparse words, 2-way ILP branchless scalar tail decoding (`decode_tagged_word_u64`), 16-byte SIMD literal-run copies, and O(1) zero-run skips on zeroed buffers.
  - Added single-segment fast path in `take_packed_message` that decodes header word 0 in registers (zero `hdr_buf` allocation) and constructs `OwnedMessage` directly without re-parsing the segment table.
- **Inline segment 0 & bulk `memcpy` deep-copy in `MessageBuilder` (`builder.blood`):**
  - Stored segment 0 inline inside `MessageBuilder` (`seg0_data`, `seg0_cap_words`, `seg0_used_words`) with lazy `extra_segs`, eliminating the segment-table heap allocation and extra indirection for single-segment messages.
  - Replaced byte-by-byte copy loops across `builder_set_struct_from_reader`, `builder_set_list_from_reader`, `builder_deep_copy_pointer`, `PointerBuilder.set_text`, `PointerBuilder.set_data`, and `builder_copy_bytes_internal` with bulk `copy_from_slice` / `copy_from_str` / `copy_within`.
  - Added direct struct and primitive-list fast paths in `builder_deep_copy_pointer` with single-load `resolve_slot` and `dst_known_null` propagation to skip redundant null checks on freshly allocated children.
- **Single-load pointer decoding, canonical check & reader fast paths (`pointer.blood`, `framing.blood`, `reader.blood`, `canonical.blood`):**
  - Replaced paired `load_u32_le` / `put_u32_le` pointer loads/stores with single 64-bit `load_u64_le` / `put_u64_le`.
  - Unified `PointerReader` slot resolution (`resolve_slot` + `@cold follow_fars_slow`) to eliminate triple `segref_span` and double `WirePointer.load` calls in `get_struct`, `get_list`, `get_text`, `get_data`, and `total_size`.
  - Added single-segment fast paths in `take_message_from_flat_slice`, `segref_span`, and `is_canonical_message`, plus direct shift indexing in `ListReader.get_{u8,u16,u32,u64}` and `@overflow(wrap)` on verified hot loops.

## [0.1.0] - 2026-12-30

### Added
- Pure Blood `v0.0.26` implementation (`caps: []`, zero `unsafe`, zero external dependencies,
  freestanding `wasm32-unknown-unknown` compatible) of the Cap'n Proto binary wire format and
  ecosystem.
- **Wire pointers & primitives (`pointer.blood`, `error.blood`):** exact 64-bit little-endian
  `WirePointer` codec covering all 4 pointer kinds (`Struct`, `List`, `Far` single/double-hop,
  `Capability`), all 8 list `ElementSize`s (`Empty`..`InlineComposite`), `StructSize`,
  `MessageSize`, and zero-allocation `@derive(Copy, Eq, Show)` `CapnpError`.
- **Standard stream framing (`framing.blood`):** zero-copy, zero-allocation multi-segment
  `MessageView` (40 bytes), `OwnedMessage`, `ReaderOptions` (`traversal_limit_in_words`,
  `nesting_limit`), stack-allocated `ReadLimiter`, `read_message_from_flat_slice`,
  `take_message_from_flat_slice`, `write_message_to_bytes`, `write_message_to_words`,
  `write_message_into`, and `write_segments_to_bytes`.
- **Official packed stream codec (`packed.blood`):** byte-for-byte compatible `pack`, `pack_into`,
  `pack_append`, `unpack`, `unpack_into`, `unpack_exact_into`, `unpack_message_into`,
  `read_packed_message`, `take_packed_message`, and `write_packed_message` with `0x00` zero-word
  runs (up to 256 words), `0xFF` literal runs with single-zero continuation heuristic, SWAR
  popcount bitmask decoding, and anti-zip-bomb word caps.
- **Zero-copy readers (`reader.blood`):** cache-line compact `@derive(Copy)` `PointerReader`
  (40 B), `StructReader` (56 B), and `ListReader` (64 B) with XOR-default typed field getters,
  schema-evolution bounds fallback, NUL-terminator + UTF-8 validated zero-copy `get_text`,
  zero-copy `get_data`, `InlineComposite` and upgraded list access, single/double-far resolution,
  and cumulative traversal/nesting enforcement.
- **Multi-segment arena builder (`builder.blood`):** `MessageBuilder` (`GrowHeuristically` &
  `FixedSize`), `@derive(Copy)` handle-based `StructBuilder`/`ListBuilder`/`PointerBuilder`,
  automatic cross-segment `Far` and `Double-Far` pointer generation, struct upgrading, recursive
  object zeroing, and `copy_pointer` deep subtree copy.
- **Canonicalization (`canonical.blood`):** zero-allocation `is_canonical` / `is_canonical_message`
  / `is_canonical_segment` preorder verifier and deterministic single-segment `canonicalize` /
  `canonicalize_segment` / `canonicalize_struct` with zero-word/null-pointer truncation and list
  padding bit zeroing.
- **Lightweight `.capnp` schema parser (`schema.blood`):** lexer, recursive-descent parser
  (`@0x...;`, `struct`, `enum`, `union`, `group`, `const`, `using`, annotations, defaults, nested
  declarations), and official Cap'n Proto data/pointer hole-packing layout calculator.
- **Verification suite:** 26 tests porting upstream binary vectors from `capnproto-rust`
  (`serialize.rs`, `serialize_packed.rs`, `layout_test.rs`, `canonicalize.rs`, and OOB/security
  regressions), `@budget(max_heap_allocs: 0)` zero-allocation proofs, amplification/cycle defenses,
  and `std.Tape` property/fuzz tests.
