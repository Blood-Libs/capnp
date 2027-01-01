# `capnp` — Pure Blood Cap'n Proto Binary Wire Format

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/capnp/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/capnp/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/capnp@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/capnp/](https://blood-libs.github.io/capnp/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.113 ms | 0.147 ms | **Blood 1.29× faster** |
| WASM32 `Oz` gz | 17.9 KiB | 28.3 KiB | -37% |
| Native ELF / RSS | 188.0 KiB / 1596 KiB | 350.9 KiB / 2156 KiB | -46% ELF |
| LLVM Tests | 26/26 passed (0.94s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Independent, clean-room implementation of the **Cap'n Proto zero-copy binary wire format**,
**standard multi-segment stream framing**, **official packed stream compression**,
**multi-segment arena builder & zero-copy reader**, **deterministic canonicalization**, and a
**lightweight `.capnp` schema parser & layout calculator** in pure Blood `v0.0.26`.

- **Zero capabilities (`caps: []`)** — 100% pure computation, no host I/O or syscalls.
- **Zero `unsafe`**, **zero FFI**, **zero external dependencies** (only `std`).
- **Freestanding `wasm32-unknown-unknown` compatible**, plus native LLVM and the Blood BIR VM.
- **Cache-line compact `@derive(Copy)` readers (`<= 64` bytes)** — `MessageView` (40 B),
  `PointerReader` (40 B), `StructReader` (56 B), and `ListReader` (64 B).
- **Verified zero-allocation hot paths** (`@budget(max_heap_allocs: 0)` proofs covering
  multi-segment framing, single-hop & double-far traversal, structs, `InlineComposite` lists,
  `Text`/`Data`, `is_canonical`, `pack_into`, `unpack_into`, `unpack_exact_into`, and
  `unpack_message_into`).

## Installation

```sh
blood pkg add github:Blood-Libs/capnp@v0.2.0
```

## Quick Start

### 1. Build a Multi-Segment Message & Serialize (`builder.blood`, `framing.blood`)

```blood
// Fixed 4-word segments automatically allocate new segments and emit Far pointers
let msg: capnp.MessageBuilder = capnp.MessageBuilder.new_fixed(4u32)
let root: capnp.StructBuilder = msg.init_root_struct(capnp.StructSize.new(2u16, 3u16))?

// Primitive fields with Cap'n Proto XOR default encoding
root.set_u32(mut msg, 0u64, 1337u32, 42u32)?
root.set_f64(mut msg, 1u64, 3.141592653589793, 0.0)?
root.set_text(mut msg, 0u64, "Cap'n Proto Zero-Copy")?
root.set_data(mut msg, 1u64, b"\x00\xff\xfe\x80")?

// InlineComposite struct list
let items: capnp.ListBuilder = root.init_struct_list(mut msg, 2u64, 2u32, capnp.StructSize.new(1u16, 1u16))?
items.get_struct(0u32)?.set_u64(mut msg, 0u64, 100u64, 0u64)?
items.get_struct(0u32)?.set_text(mut msg, 0u64, "first")?

// Standard framed stream bytes (segment table + aligned segment bodies)
let framed: Vec<u8> = capnp.write_message_to_bytes(msg)
```

### 2. Zero-Copy, Zero-Allocation Reading (`reader.blood`)

```blood
let opts: capnp.ReaderOptions = capnp.ReaderOptions.default()
let view: capnp.MessageView = capnp.read_message_from_flat_slice(framed.view_of(), opts)?
let lim: capnp.ReadLimiter = view.new_limiter()

let sr: capnp.StructReader = view.root_struct(mut lim)?
let id: u32 = sr.get_u32(0u64, 42u32)                // 1337
let future_field: u64 = sr.get_u64(99u64, 777u64)    // 777 (schema evolution default)
let title: [u8] = sr.get_text(0u64, mut lim)?        // zero-copy validated UTF-8 bytes
let raw: [u8] = sr.get_data(1u64, mut lim)?          // zero-copy Data slice
let list: capnp.ListReader = sr.get_struct_list(2u64, mut lim)?
let first_id: u64 = list.get_struct(0u32)?.get_u64(0u64, 0u64)
```

### 3. Official Packed Stream Compression (`packed.blood`)

```blood
let packed: Vec<u8> = capnp.write_packed_message(msg)?
let owned: capnp.OwnedMessage = capnp.read_packed_message(packed.view_of(), capnp.ReaderOptions.default())?
let pview: capnp.MessageView = owned.view()

// Raw 8-byte word slice packing / unpacking (plus zero-alloc `pack_into` & `unpack_into`)
let compressed: Vec<u8> = capnp.pack(framed.view_of())?
let decompressed: Vec<u8> = capnp.unpack(compressed.view_of(), 65536u64)?
```

### 4. Canonicalization & Deterministic Verification (`canonical.blood`)

```blood
// Re-packs multi-segment / far-pointer / untrimmed messages into single-segment canonical form
let canon: Vec<u8> = capnp.canonicalize(view)?
assert capnp.is_canonical(canon.view_of(), capnp.ReaderOptions.default())?
```

### 5. Lightweight `.capnp` Schema Parser & Layout Calculator (`schema.blood`)

```blood
let schema: capnp.SchemaFile = capnp.parse_schema("""
@0xdbb9ad1f14bf0b36;
struct Point {
    x @0 :Float64 = 0.0;
    y @1 :Float64 = 0.0;
    label @2 :Text;
}
""")?
let .Some(pt) = schema.find_struct("Point") else { return }
// `pt.size` == StructSize { data_words: 2, pointer_count: 1 }
// `pt.find_field("label")` -> Pointer slot 0
```

## Architecture & Module Map

| File | Responsibility |
|---|---|
| `error.blood` | `@derive(Copy, Eq, Show)` `CapnpError` & `SchemaErrorCode` (zero-alloc error paths) |
| `pointer.blood` | All 4 `PointerKind`s, 8 `ElementSize`s, `StructSize`, `MessageSize`, `WirePointer` codec |
| `framing.blood` | Standard stream framing, `ReaderOptions`, `ReadLimiter`, 40-byte `MessageView`, `OwnedMessage` |
| `packed.blood` | Official packed compression (`0x00` zero runs, `0xFF` literal runs, bitmask tags, streaming cursor) |
| `reader.blood` | Cache-line `@derive(Copy)` `PointerReader`, `StructReader`, `ListReader`, `follow_fars`, `total_size` |
| `builder.blood` | Multi-segment arena `MessageBuilder`, `StructBuilder`, `ListBuilder`, `PointerBuilder`, far/double-far & deep copy |
| `canonical.blood` | Zero-alloc `is_canonical*` preorder verifier and deterministic single-segment `canonicalize*` |
| `schema.blood` | `.capnp` schema lexer/parser (`@0x...`, `struct`, `enum`, `union`, `group`, `const`, `using`) & hole-packing layout calculator |

## Parity & Coverage vs `capnproto/capnproto-rust`

| Feature | `capnproto-rust` | `capnp` (Blood) | Notes |
|---|---|---|---|
| Standard multi-segment stream framing | Yes | Complete | Zero-alloc `MessageView` (`NoAllocBufferSegments` design) |
| Official packed stream codec (`serialize_packed`) | Yes | Complete | Byte-for-byte parity on all upstream `simple_packing` vectors |
| All 4 wire pointer kinds (`Struct`/`List`/`Far`/`Capability`) | Yes | Complete | Includes single-hop far, double-far, and `0xffff_fffc` empty structs |
| All 8 list `ElementSize`s (`0..=7`) & upgrades | Yes | Complete | `Empty`, `Bit`, `Byte`..`EightBytesPointer`, `InlineComposite` |
| XOR defaults & forward/backward schema evolution | Yes | Complete | All integer, bool, `f32`/`f64` types; overflow-safe slot bounds |
| Traversal limit & nesting limit anti-DoS | Yes | Complete | Shared stack `ReadLimiter`, void/empty-struct amplification & cycle checks |
| Multi-segment `MessageBuilder` + automatic Far/Double-Far | Yes | Complete | `GrowHeuristically` & `FixedSize`, struct upgrade, recursive zeroing, `copy_pointer` |
| Canonicalization (`canonicalize` & `is_canonical`) | Yes | Complete | All upstream `canonicalize.rs` vectors passing; `@budget(max_heap_allocs: 0)` `is_canonical` |
| `.capnp` schema parser & struct layout calculator | `capnpc` (external C++ `capnp`) | Built-in | Pure Blood parser + hole-packing layout calculator (no `capnp` binary needed) |
| Generated static Rust codegen / Cap'n Proto RPC protocol | `capnpc` / `capnp-rpc` | Out of scope (Phase 2) | Core wire runtime + schema metadata; RPC transport is separate |

## Known Limitations

- **No Cap'n Proto RPC layer (`capnp-rpc`) or static code generator (`capnpc`)**: this crate
  focuses on the pure wire runtime, framing, packed compression, multi-segment builder/reader,
  canonicalizer, and `.capnp` schema layout inspection.
- **Schema parser**: supports `@0x...;` file IDs, `struct`, `enum`, `union`, `group`, `const`,
  `using`, annotations, and nested declarations, computing exact data/pointer layouts. Complex
  generic instantiations and cross-file `import` resolution are skipped/recorded verbatim rather
  than resolved from disk (consistent with `caps: []`).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`4673572878331874878`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 60-capnp Benchmark Workload (Cap'n Proto Standard Frame Zero-Copy + Canonical Check + Arena Copy + Packed Stream Round-Trip + Struct/List Traversal)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.113 ms/call | 0.147 ms/call | **Blood 1.29× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1596 KiB | 2156 KiB | -26% |
| **Native ELF binary** (stripped release) | 188.0 KiB | 350.9 KiB | -46% |
| **Release build time** (cold) | 2.0s | 3.7s | 1.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.137 ms/call | 0.210 ms/call | **Blood 1.53× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 54.4 KiB / **19.9 KiB** | 76.2 KiB / 29.6 KiB | -33% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 43.9 KiB / **17.9 KiB** | 65.6 KiB / 28.3 KiB | -37% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=26 executed=26 passed=26 failed=0 skipped=0 refused=0` (0.94s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.29× faster natively** (`0.113 ms` vs `0.147 ms`) and **Blood is 1.53× faster in WASM32** (-37% `Oz` gz), with `0 unsafe`, `caps: []`, -46% native ELF, and -26% Peak RSS.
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

## License & Attribution

Licensed under the **MIT License** (see [LICENSE](LICENSE)).
Independent clean-room Blood port informed by `capnproto/capnproto-rust`
(`8b9c77758ad6e59d7b8f1aa62cb3a3431811da25`, MIT). See [NOTICE.md](NOTICE.md) for full third-party
credits and copyright notices.
