# `git_mailmap` — Pure Blood Zero-Alloc Git `.mailmap` Parser, Indexed Resolver & Writer

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/git-mailmap/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/git-mailmap/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/git-mailmap@v0.1.0 --name git_mailmap`
> **Docs & Benchmarks:** [blood-libs.github.io/git-mailmap/](https://blood-libs.github.io/git-mailmap/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.430 ms | 0.812 ms | **Blood 1.89× faster** |
| WASM32 `Oz` gz | 8.5 KiB | 46.4 KiB | -82% |
| Native ELF / RSS | 159.6 KiB / 2368 KiB | 409.4 KiB / 2748 KiB | -61% ELF |
| LLVM Tests | 42/42 passed (0.97s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, sans-I/O, zero-allocation **Git `.mailmap` (`gitmailmap(5)`)** streaming parser,
contiguous-arena flat-indexed `Snapshot` resolver, multi-file merger, and canonical round-trip
writer in pure **Blood `v0.0.26`**, with exact semantic parity to
[`gix-mailmap 0.36.2`](https://github.com/GitoxideLabs/gitoxide) (`GitoxideLabs/gitoxide`,
MIT OR Apache-2.0).

## Capabilities & Scope

- **Zero-Allocation Streaming Parser (`parser.blood`, `@derive(Copy)`):**
  - `EntryIter` streams all 5 valid `gitmailmap(5)` / `gix-mailmap` entry forms directly over
    `[u8]` with **0 heap allocations** (proven under `@budget(max_heap_allocs: 0)`), accelerated
    with SIMD `std.bytes.find_byte`.
  - Exact `gix-mailmap 0.36.2` line semantics: LF/CRLF splitting, full-line `#` comments at
    column 0, leading-whitespace `#` kept as name, Unicode `White_Space` trimming (all 25
    code points, lossless on invalid UTF-8), trailing content / inline `#` comments ignored
    after the parsed identity pair, malformed second identities ignored, and empty second email
    (`<>`) supported.
  - Three modes: `EntryIter.next` / `parse_ignore_errors` (Git-compatible silent skip),
    `EntryIter.next_strict` / `parse_strict` (structured `MailmapError` with `ErrorKind`,
    1-based `line`, and offending `Span`), and `EntryIter.next_result` / `parse_all_results`
    (per-line result stream).
- **Contiguous-Arena Flat-Indexed `Snapshot` (`snapshot.blood`):**
  - Single contiguous `std.bytes.Bytes` arena (one `memcpy` per `.mailmap` buffer) plus two
    flat power-of-two open-addressing hash tables (`email_table`, `name_table`) over 40-byte
    `@derive(Copy)` `EmailRecord` and `NameRecord` descriptors — O(N) build with zero sorting
    overhead and O(1) average-case lookup.
  - **`Snapshot.try_resolve_view` and `Snapshot.resolve_view` execute with 0 heap allocations**
    per query (proven under `@budget(max_heap_allocs: 0)` in the Blood BIR VM).
  - Owned helpers: `Snapshot.try_resolve`, `Snapshot.resolve` (`ResolvedIdentity`, raw-byte
    lossless), and `Snapshot.resolve_str` (`ResolvedStr`, validated UTF-8).
  - Full precedence & merge parity: first-seen `old_email` / `old_name` casing preserved,
    partial field updates on email-only collisions, full `(new_name, new_email)` replacement on
    `(old_name, old_email)` collisions, `(old_name, old_email)` precedence over email-only
    fallbacks, email-case normalization on case-mismatched hits, and multi-mailmap merging via
    `Snapshot.merge`, `merge_bytes`, `merge_bytes_strict`, and `merge_entries`.
  - Canonical sorted enumeration (`Snapshot.entries`) ordered by `(old_email, old_name)` via
    `cmp_ignore_ascii_case`, plus order-independent structural `std.Eq`.
- **Canonical Writer & Zero-Alloc Formatter (`writer.blood`):**
  - `MailmapWriter` (`comment`, `blank_line`, `write_entry`, `write_entry_view`, `write_snapshot`)
    and `to_mailmap` / `to_mailmap_str` emit minimal canonical `.mailmap` files that round-trip
    losslessly.
  - `format_entry_into` formats any `EntryView` into a caller-supplied `[u8]` slice with
    **0 heap allocations** (`@budget(max_heap_allocs: 0)` proven).

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only) — compiles identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** `EntryIter`, `Snapshot.try_resolve_view`,
  `Snapshot.resolve_view`, `format_entry_into`, and ASCII case-folding / hashing primitives are
  verified under `@budget(max_heap_allocs: 0)` in the Blood BIR VM.
- **Thoroughly tested:** 42 tests porting all upstream `gix-mailmap 0.36.2` parse, snapshot,
  utility, and `git check-mailmap` baseline vectors, plus `std.Tape` property tests (merge-split
  invariance, canonical round-trips, case-folding invariance) and arbitrary-byte zero-trap fuzzing.

## Installation

Add `git_mailmap` to your `package.blood`:

```blood
Package {
    name: "my_git_tool"
    src: "."
    deps: [
        Dep { name: "git_mailmap", git: "https://github.com/Blood-Libs/git-mailmap", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Building a `Snapshot` and Resolving Identities

```blood
let input: str = """
Joe R. Developer <joe@example.com> <bugs@example.com>
Jane Doe <jane@example.com> Jane <bugs@example.com>
"""

let snap: git_mailmap.Snapshot = git_mailmap.Snapshot.from_bytes(input)
let r: git_mailmap.ResolvedStr = snap.resolve_str("Jane", "BUGS@example.com")?
assert r.name == "Jane Doe"
assert r.email == "jane@example.com"
assert r.changed
```

### Zero-Allocation Streaming & Lookup (`@budget(max_heap_allocs: 0)`)

```blood
let it: git_mailmap.EntryIter = git_mailmap.EntryIter.new()
loop {
    let .Some(ev) = it.next(raw_bytes) else { break }
    let old_email: [u8] = ev.old_email_bytes(raw_bytes)
    let _ = old_email
}

if snap.try_resolve_view("Jane", "bugs@example.com") is .Some(rv) {
    let mapped_name: [u8] = if rv.has_name() { snap.span_bytes(rv.name) } else { "Jane" }
    let mapped_email: [u8] = if rv.has_email() { snap.span_bytes(rv.email) } else { "bugs@example.com" }
    let _ = (mapped_name, mapped_email)
}
```

### Merging Multiple `.mailmap` Files & Writing Canonically

```blood
let snap: git_mailmap.Snapshot = git_mailmap.Snapshot.parse_strict(repo_mailmap)?
snap.merge_bytes(override_mailmap)
let canonical: str = git_mailmap.to_mailmap_str(snap)?
```

## Parity & Coverage vs `gix-mailmap 0.36.2`

| Feature | `gix-mailmap 0.36.2` (Rust) | Blood `git_mailmap` `0.1.0` | Notes |
|---|---|---|---|
| All 5 `gitmailmap(5)` entry forms | Yes | Yes | Identical parsing & error diagnostics |
| `#` comments, blank lines, LF/CRLF, Unicode `trim` | Yes (`bstr`) | Yes (SIMD + Unicode `White_Space`) | Exact leading-space `#` & empty `<>` parity |
| Strict & ignore-errors modes | `parse` / `parse_ignore_errors` | `parse_strict`, `parse_ignore_errors`, `parse_all_results` | Structured `@derive(Copy)` `MailmapError` |
| Zero-alloc streaming entry iterator | `parse::Lines` | `EntryIter` (`@derive(Copy)`) | `@budget(max_heap_allocs: 0)` proven |
| Contiguous-arena O(1) `Snapshot` | Sorted `Vec<EmailEntry>` (O(log N), many heap allocs) | Contiguous arena + flat open-addressing hash tables (O(1)) | Same semantics, fewer allocs |
| Zero-alloc lookup | `try_resolve_ref` | `try_resolve_view` / `resolve_view` | `@budget(max_heap_allocs: 0)` proven |
| Partial email-only vs full name+email overwrites | Yes | Yes | Exact `git check-mailmap` baseline parity |
| Non-UTF-8 raw byte keys & ASCII case folding | Yes (`BStr`) | Yes (`[u8]` / `Vec<u8>`) | Non-ASCII bytes never folded |
| Canonical sorted `entries()` & `Eq` | Yes | Yes | Exact `(old_email, old_name)` sort order |
| Canonical writer & zero-alloc formatter | Not included | `MailmapWriter`, `to_mailmap`, `format_entry_into` | Lossless round-trip |
| External dependencies / WASM32 freestanding | 4 crates (`bstr`, `gix-actor`, `gix-date`, `gix-error`) | **0 deps**, `caps: []`, `0 unsafe` | 0 host imports on `wasm32-unknown-unknown` |

## Limitations

- **Sans-I/O by design (`caps: []`):** This package performs zero filesystem or Git object-store
  I/O; callers read `.mailmap` or `mailmap.blob` bytes from disk/repository and pass `[u8]` slices.
- **Maximum arena size:** `Span` uses `u32` byte offsets and lengths for 8-byte compact cache
  layout, supporting combined `.mailmap` arenas up to 4 GiB.
- **No timestamp parsing (`gix-date`):** `git_mailmap` focuses purely on actor `(name, email)`
  remapping rather than Git commit timestamps; callers retain their original timestamps untouched.

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `gix-mailmap` 0.36.2 + `gix-actor` 0.45.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`2094211452278712838`), ABBA interleaving, and `5×` liveness gates. Full harness and all 250 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 249-git-mailmap Benchmark Workload (Git `.mailmap` Parsing, Snapshot Indexing & Batch Signature Resolution)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.430 ms/call | 0.812 ms/call | **Blood 1.89× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2368 KiB | 2748 KiB | -14% |
| **Native ELF binary** (stripped release) | 159.6 KiB | 409.4 KiB | -61% |
| **Release build time** (cold) | 2.5s | 10.2s | 4.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.480 ms/call | 1.034 ms/call | **Blood 2.15× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 23.4 KiB / **9.3 KiB** | 139.8 KiB / 48.6 KiB | -81% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 17.5 KiB / **8.5 KiB** | 107.3 KiB / 46.4 KiB | -82% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=42 executed=42 passed=42 failed=0 skipped=0 refused=0` (0.97s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.89× faster natively** (`0.430 ms` vs `0.812 ms`) and **Blood is 2.15× faster in WASM32** (-82% `Oz` gz), with `0 unsafe`, `caps: []`, -61% native ELF, and -14% Peak RSS.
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

## License

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE) and
[`NOTICE.md`](NOTICE.md)).
