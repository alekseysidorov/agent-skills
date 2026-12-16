# Tests and invariants

## Assertions show values

Assert on the value, not on a predicate. `assert!(x.is_ok())` hides the error
and `assert!(matches!(x, ...))` hides the value. Prefer `x.unwrap()`,
`x.unwrap_err()`, or the `assert_matches` crate, which print the actual value and
the panic site.

When a function returns a value that derives `PartialEq`, compare the whole value
(`assert_eq!(parsed, Parsed { fields, tail })`) rather than selected fields, so a
new field cannot slip past the test.

## MSRV and test macros

When a standard macro is unstable at the project's MSRV, use the stable
equivalent. For example, `std::assert_matches!` is unstable at MSRV 1.88; the
`assert_matches` crate or a plain `matches!` check works instead. Use the crate
when it is available.

## Table-driven tests

Use a table-driven test when one assertion runs over a homogeneous case list
(formats, flags, boundary values). Keep named tests when inputs or failure modes
differ enough that a table would hide the intent.

## Error call sites

Use `#[track_caller]` on constructors and helpers whose call site matters, and
capture `std::panic::Location::caller()` when an error should report where it was
built. Without the capture the attribute alone changes nothing.

## Concrete invariants worth a comment

- counter order;
- negative zero;
- short reads and partial input;
- limit boundaries and off-by-one conditions.
