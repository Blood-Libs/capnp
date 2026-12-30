# Changelog

All notable changes to `capnp` are documented in this file.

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
