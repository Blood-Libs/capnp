# Third-Party Notices and Attribution

This package (`capnp`) is an independent, clean-room implementation of the **Cap'n Proto Binary
Wire Format**, **Standard Multi-Segment Stream Framing**, **Official Packed Stream Compression**,
**Zero-Copy Multi-Segment Arena Reader & Builder**, **Canonicalization & Canonical Verification**,
and a **Lightweight `.capnp` Schema Parser & Layout Calculator**, written in pure Blood `v0.0.26`
(`caps: []`, zero `unsafe`, zero FFI, zero external dependencies, compatible with native LLVM
targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `capnproto/capnproto-rust`
- **Repository:** <https://github.com/capnproto/capnproto-rust>
- **Commit studied:** `8b9c77758ad6e59d7b8f1aa62cb3a3431811da25`
- **Original License:** MIT License
- **Original Copyright:**
  - Copyright (c) 2013-2018 Sandstorm Development Group, Inc. and contributors
  - `capnproto/capnproto-rust` contributors

Wire-format semantics, multi-segment framing table layout, packed stream compression heuristics
(`0x00` zero-word runs, `0xFF` literal runs with single-zero continuation, and nibble bitmask
unpacking), pointer dereferencing and single/double-far landing pads, traversal/nesting limit
amplification defenses, canonical preorder checking and truncation rules, and official regression
test vectors (`capnp/tests/*`, `serialize.rs`, `serialize_packed.rs`, `layout_test.rs`) were
studied from `capnproto/capnproto-rust` and re-implemented idiomatically in pure Blood.

## Specifications Implemented Clean-Room

- **Cap'n Proto Encoding Specification** (<https://capnproto.org/encoding.html>) — 64-bit
  little-endian word layout, Struct / List (`Empty`, `Bit`, `Byte`, `TwoBytes`, `FourBytes`,
  `EightBytesNonPointer`, `EightBytesPointer`, `InlineComposite`) / Far (single-hop and double-far)
  / Capability pointers, XOR-encoded default values, forward/backward schema evolution, standard
  multi-segment stream framing, packed stream compression, and canonical single-segment encoding.
- **Cap'n Proto Schema Language** (<https://capnproto.org/language.html>) — file IDs (`@0x...;`),
  `struct`, `enum`, `union`, `group`, `const`, `using`, annotations, default values, and official
  word/slot packing layout computation.
