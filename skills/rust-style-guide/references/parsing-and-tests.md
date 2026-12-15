# Parsing and tests

## Small binary formats

For a small binary format, a private cursor over `&[u8]` with `from_le_bytes` is
often simpler than a parser crate. Reach for a parser crate when the format has
many nested shapes or needs a symmetric writer.

## MSRV and test macros

When a standard macro is unstable at the project's MSRV, use the stable
equivalent or a plain `matches!` check. For example, `std::assert_matches!` is
unstable at MSRV 1.88; the `assert_matches` crate or `assert!(matches!(...))`
works instead.

## Table-driven tests

Use a table-driven test when one assertion runs over a homogeneous case list
(formats, flags, boundary values). Keep named tests when inputs or failure modes
differ enough that a table would hide the intent.

## Concrete invariants worth a comment

- counter order;
- negative zero;
- short reads and partial input;
- limit boundaries and off-by-one conditions.
