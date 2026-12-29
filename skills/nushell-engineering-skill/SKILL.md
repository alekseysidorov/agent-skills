---
name: nushell-engineering-skill
description: Use Nushell as a data-flow language when writing, reviewing, or refactoring .nu scripts, modules, and command trees (Nushell 0.100–0.116).
---

# Nushell engineering

Prefer readable data flow, structured values, explicit contracts, and effects at
system boundaries. Verify statically before runtime; add abstractions only for a
real semantic boundary.

## Authority and style

Follow, in order: target repository instructions/config/CI; the Nushell book and
configured formatter; this skill; personal preference. The book's Best Practices
page is a work in progress, so treat it as a recommendation baseline rather than
a binding spec. Preserve a repository's working conventions. Check whether `.nu`
is covered by its formatter; do not assume Topiary or treefmt support. Never
fight the formatter—reshape code when its output is hard to read.

Without a repository-specific convention, follow the Nushell book: variables and
parameters use `snake_case`, environment variables `SCREAMING_SNAKE_CASE`,
commands and long flags kebab-case (`--user-id` maps to `$user_id`). If no `.nu`
formatter is configured, follow the rules below and run `nu --ide-check` on
standalone files. Avoid broad renames unrelated to the change.

## Design rules

- Keep values structured: parse text/JSON/TOML at boundaries; transform records
  and tables until presentation.
- Prefer pipelines (`where`, `each`, `update`, `match`) to imperative loops,
  accumulators, and long conditional chains. Use `reduce`/`scan` for state.
- Type exported command inputs and outputs; parse untrusted input once. Use
  `oneof<T, nothing>`, not `any`, for optional results.
- Isolate filesystem, subprocess, and terminal effects in thin wrappers. Keep
  pure transformations pure, and never swallow a meaningful exit code. Use
  `try`/`catch` when the failure is expected and the catch recovers or returns
  an explicit failure result; do not turn it into `null`.
- Build external arguments as `list<string>` values and splat them into the
  command (`^cargo build ...$flags`); do not assemble shell command strings.
- Prefer simple readable code: one transformation per line, meaningful names, no
  redundant `$in`, no helper that only renames another command.
- `error make` should include actionable `label`, `help`, and machine-readable
  `code`; use `--unspanned` when there is no source span (`label` is then
  incompatible).

## Syntax and module conventions

- Use `where` for filtering (`where $it =~ ...`; avoid `where { $in =~ ... }`),
  `match` for dispatch, `in` for membership, and `!~` for negative regex.
- Prefer `items {|key value| ...}` for records; use `get --optional` to retain
  positions for missing fields. Skip `each` when a command accepts
  `list<string>`. Use `par-each --keep-order` when output order matters.
- Omit a leading `$in |` when the body already starts with a pipeline command.
  Use `{ }` for a pass-through `if` branch.
- Put continued pipeline bars at the start of lines, indented from the opening
  expression (top-level bars stay at column 0). Keep several stages on one line
  only when they form one short action, such as `| lines | str trim`.
- Keep commands to at most two positional parameters; make further inputs named
  flags.
- Declare signatures as `]: input -> output {`. Document flags/parameters with
  trailing `#` help comments. Add `@example`; use `@category` for commands
  exported through `mod.nu`.
- Export implementation commands for testing; define the public API through
  `mod.nu`. A file-named command is `main`. Use `const` for static data.
- Prefer descriptive long flags. The book recommends offering both long and
  short forms; add a short alias when it is clear, useful, and consistent with
  the repository's CLI conventions. Use `let x =`, never `let $x =`.
- Empty blocks are `{ }`; one-expression closures are `{ expr }`. Format
  multi-line records without trailing commas.

## Before you finish: the self-review gate

1. **Check the data flow.** Does every stage transform a structured value, and
   does the data stay structured until presentation?
2. **Check the boundary.** Are inputs parsed once and typed? Are filesystem,
   subprocess, and terminal effects isolated?
3. **Check errors.** Does every failure either propagate or get an explicit
   recovery/result? Does `error make` include `label`, `help`, and `code` where
   appropriate? Is no meaningful exit code swallowed?
4. **Check the shape.** One transformation per line, bars at line start, no
   redundant `$in`, no helper that only renames another command.
5. **Check signatures and modules.** Exported commands are typed, have help
   comments and `@example`, and the public API lives in `mod.nu`.
6. **Check the formatter.** The file is formatter-stable and `nu --ide-check`
   passes.
7. **Check the run.** Exercise the script, not only its syntax.

## Verification

Run `nu --ide-check` after edits and exercise the script, not only its syntax.
Use `topiary format <file>` only when available/configured for that project. For
diagnostic output, see [debugging.md](references/debugging.md); for examples and
errors, [patterns.md](references/patterns.md). Expanded rationale is in
[principles.md](references/principles.md) and
[formatting.md](references/formatting.md).

## Review anti-patterns

Flag these unless the repository provides a concrete reason:

- imperative loops and accumulators where a pipeline expresses the data flow;
- text kept as text where a table or record would carry the meaning;
- `any` for an optional result instead of `oneof<T, nothing>`;
- swallowed exit codes;
- a helper that only renames another command;
- broad renames unrelated to the change.

## Sources and related skills

[Nushell book](https://www.nushell.sh/book/) ·
[Best Practices](https://www.nushell.sh/book/style_guide.html) ·
[Nushell cookbook](https://www.nushell.sh/cookbook/). Adapted from
[`nushell-prophet/nushell-skills`](https://github.com/nushell-prophet/nushell-skills)
(`nushell-style` 1.116.1), MIT-licensed.

Related: `code-as-literature` for comments/prose; `engineering-principles` for
boundaries/errors; `nix-engineering-skill` for Nix build glue; and
`lightweight-spec-development` for feature work.
