# Workspace and lint baseline

A common Rust workspace and formatter profile. Treat it as an example, not a
default to impose on a repository with its own working convention.

## Formatter

```toml
edition = "2024"
unstable_features = true
group_imports = "StdExternalCrate"
imports_granularity = "Crate"
comment_width = 100
wrap_comments = true
```

Do not change a project's edition or add nightly-only formatter options just to
match this block. Imports are grouped as standard library, external/workspace
crates, then `crate`/`self`/`super`; keep public re-exports with the external
group when that is the repository convention.

## Workspace

Prefer a workspace with `resolver = "3"`, shared `workspace.package` fields
(version, edition, rust-version, repository, license), central
`workspace.dependencies`, and member crates inheriting fields plus
`[lints] workspace = true`.

## Lint baseline

Keep the lint baseline explicit unless the repository chooses otherwise:
`unsafe_code = "forbid"`, `missing_debug_implementations = "warn"`, rustdoc
`broken_intra_doc_links = "deny"`, and `clippy::pedantic = "warn"`.
