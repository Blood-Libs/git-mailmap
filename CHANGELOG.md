# Changelog

All notable changes to `git_mailmap` (`Blood-Libs/git-mailmap`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Spans, Errors & Zero-Alloc Primitives (`error.blood`):**
  - Compact 8-byte `@derive(Copy, Eq, Show)` `Span` (`NO_SPAN` sentinel cleanly distinguishes
    absent fields from valid empty `<>` emails).
  - Structured `ErrorKind` (`MissingEmail`, `MissingClosingBracket`, `EmptyEmail`,
    `MissingMappingTarget`, `InvalidUtf8`, `BufferTooSmall`) and `MailmapError` with 1-based line
    number and offending span.
  - Exact Unicode `White_Space` trim (`skip_ws`, `trim_end_ws`), ASCII case folding
    (`ascii_to_lower`, `eq_ignore_ascii_case`, `cmp_ignore_ascii_case`), and SplitMix64-avalanched
    case-insensitive hashes (`hash_ci_bytes`, `hash_ci_pair`).
- **Entry & Resolution Models (`types.blood`):**
  - `EntryKind` covering all 5 `gitmailmap(5)` / `gix-mailmap 0.36.2` forms, `@derive(Copy)`
    `EntryView` and `ResolvedView`, plus owned byte-lossless `Entry`, `ResolvedIdentity`, and
    UTF-8 `ResolvedStr`.
- **Zero-Allocation Streaming & Owned Parsers (`parser.blood`):**
  - `@derive(Copy)` `EntryIter` (`next`, `next_strict`, `next_result`) accelerated with SIMD
    `std.bytes.find_byte`, plus `parse_line_view`, `parse_strict`, `parse_ignore_errors`, and
    `parse_all_results`.
- **Contiguous-Arena Flat-Indexed `Snapshot` (`snapshot.blood`):**
  - Single-arena `std.bytes.Bytes` storage with flat open-addressing `email_table` and
    `name_table` over 40-byte `EmailRecord` / `NameRecord` descriptors.
  - O(1) zero-allocation `try_resolve_view` / `resolve_view` (`@budget(max_heap_allocs: 0)`
    proven), owned `try_resolve` / `resolve` / `resolve_str`, multi-mailmap merging (`merge`,
    `merge_bytes`, `merge_bytes_strict`, `merge_entries`), canonical sorted `entries()`, and
    order-independent `std.Eq`.
- **Canonical Writer & Formatter (`writer.blood`):**
  - `MailmapWriter`, `to_mailmap`, `to_mailmap_str`, and zero-allocation `format_entry_into`.
- **Verification Suite (`parser_tests.blood`, `snapshot_tests.blood`, `property_tests.blood`):**
  - 42 BIR VM tests covering all upstream `gix-mailmap 0.36.2` and `git check-mailmap` baseline
    vectors, 4 `@budget(max_heap_allocs: 0)` proofs, `std.Tape` differential/round-trip properties,
    and arbitrary-byte zero-trap fuzzing.
