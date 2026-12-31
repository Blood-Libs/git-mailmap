# NOTICE

`git_mailmap` (`Blood-Libs/git-mailmap`) is an independent, clean-room pure Blood implementation
of the Git `.mailmap` specification (`gitmailmap(5)`), featuring a zero-allocation streaming
parser (`EntryIter`, `EntryView`, `parse_line_view`), strict and error-ignoring owned parsers
(`parse_strict`, `parse_ignore_errors`, `parse_all_results`), a contiguous-arena flat
open-addressing `Snapshot` index with zero-allocation resolution (`try_resolve_view`,
`resolve_view`), multi-mailmap merging (`Snapshot.merge`, `merge_bytes`, `merge_entries`),
canonical sorted enumeration (`Snapshot.entries`), and a canonical round-trip writer
(`MailmapWriter`, `to_mailmap`, `format_entry_into`).

## Upstream Reference Studied

- **Project:** `GitoxideLabs/gitoxide` — crate `gix-mailmap` `0.36.2`
  - **Repository:** <https://github.com/GitoxideLabs/gitoxide>
  - **Path in repository:** `gix-mailmap/`
  - **Crate Version / Commit SHA studied:** crates.io `gix-mailmap` `0.36.2` (`.cargo_vcs_info.json` SHA-1 `541b4db0a59644b617a8b706b83af23e0b17f7f3`)
  - **Original Author:** Sebastian Thiel and gitoxide contributors
  - **Original License:** Dual-licensed under MIT OR Apache-2.0

## Specifications Implemented

- **Git `gitmailmap(5)` & `gix-mailmap 0.36.2` Semantics:**
  - All 5 valid entry forms:
    1. `Proper Name <commit@email.xx>` (remap name by email)
    2. `<proper@email.xx> <commit@email.xx>` (remap email by email)
    3. `Proper Name <proper@email.xx> <commit@email.xx>` (remap name and email by email)
    4. `Proper Name <proper@email.xx> Commit Name <commit@email.xx>` (remap name and email by name + email)
    5. `<proper@email.xx> Commit Name <commit@email.xx>` (remap email by name + email)
  - Full-line `#` comments (at column 0 before trimming), blank lines, LF and CRLF line endings,
    Unicode `White_Space` trimming (matching `bstr::ByteSlice::trim`), trailing content and
    inline `#` comments after the mapped identity, empty second email (`<>`), raw non-UTF-8
    identity preservation, ASCII case-insensitive lookup (`old_email` and `old_name`) with
    first-seen key casing preservation, partial email-only overrides vs full `(old_name, old_email)`
    overrides, specific `(old_name, old_email)` precedence over email-only fallbacks, and
    email-case normalization on case-mismatched hits.

This repository contains no code copied verbatim from any upstream crate; all Blood source files
are original implementations written in Blood `v0.0.26` and licensed under the Apache License,
Version 2.0 (see `LICENSE`).
