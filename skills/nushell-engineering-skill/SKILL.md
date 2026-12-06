---
name: nushell-engineering-skill
description: Use Nushell as a data-flow language, not shell one-liners. Apply when writing, reviewing, or refactoring .nu scripts and modules, designing pipeline structure, formatting .nu files, or migrating across Nushell 0.100-0.116.
---

# Nushell engineering skill

Use Nushell as a data-flow language, not as a pile of shell one-liners. This
skill applies when you design, implement, review, or refactor `.nu` scripts,
modules, and toolkit-style command trees.

Goals: pipelines that read as data flow; structured data at the boundary;
explicit types and errors; effects isolated at the edge; formatter-stable code;
static verification before runtime; no abstractions without a semantic reason.

## Authority and precedence

1. The repository's `AGENTS.md`, lint config, formatter config, and CI checks.
2. The Nushell book and the formatter's output.
3. This skill's preferences.
4. Personal taste.

Do not impose a convention on a repository that has an explicit, working
alternative. Do not hand-format against Topiary; change the structure when the
formatted result is hard to understand.

## Principles

1. **The pipeline is the program.** Prefer `where`, `each`, `update`, and
   `match` over imperative loops and intermediate variables.
2. **Keep data structured.** Parse text into tables and records at the boundary;
   keep it structured until the final output.
3. **Declare types at boundaries.** Give exported commands input/output
   signatures; parse untrusted input once into a shape the rest can trust.
4. **Effects at the edge.** Keep pure transformations in pipelines; isolate
   filesystem, subprocess, and terminal effects in thin wrappers.
5. **Fail loudly and early.** `error make` with `label`, `help`, and `code`;
   never swallow an exit code.
6. **Readable over clever.** One transformation per line, no redundant `$in`,
   domain-meaningful names. Let the formatter settle layout.
7. **Verify before done.** Run `nu --ide-check` after edits and exercise the
   script, not just its syntax.

## Cheat sheet

### Commands

- Filter with `where`, not `filter` (deprecated) or `each { if } | compact`.
- `where $it =~ ...` for list filtering; `where { $in =~ ... }` is noise.
- Dispatch with `match`, not long `if`/`else if` chains.
- Iterate records with `items {|k v| ...}`.
- Test membership with `in`, not repeated `or`.
- Extract optional fields with `get --optional`; it keeps positions aligned.
- Negate with `!~`, not `not (... =~ ...)`.
- Skip `each` when a command accepts `list<string>`: `$list | str trim`.
- Use `par-each --keep-order` when order matters.

### Pipeline shape

- Start continuation lines with `|`, indented one level from the opening line. A
  top-level pipeline keeps `|` at column 0; a `let` right-hand side indents.
- One transformation per line. Keep several `|` on one line only when the stages
  read as one action (`| lines | str trim`) or inside a short parenthesised
  subexpression.
- Omit `$in |` when the body starts with a pipeline command.
- Use empty `{ }` for the pass-through branch of `if`.
- Use `scan` (`use std/iter scan`) for stateful transforms.

### Signatures and modules

- Always declare `]: input -> output {`. A value-or-null result is
  `oneof<T, nothing>`, not `any`.
- Document flags and parameters with a trailing `# comment`; Nushell turns it
  into the command's `help`.
- Use `@example` for representative usage and `@category` on commands exported
  through `mod.nu`.
- Export every command from implementation files so helpers are testable;
  control the public API with `mod.nu` re-exports.
- Name a command `main` when the file is named after it.
- Use `const` for static data.

### Flags and formatting

- Spell flags out in code: `save --force`, `print --stderr`, `uniq --count`.
- Declare a short alias (`--force (-f)`) only when the user asks for one.
- Empty blocks are `{ }`; single-expression closures are `{ expr }`.
- Records are multi-line without trailing commas.
- `let x =`, never `let $x =`.
- Run `topiary format <file>` when available.

### Errors

- `error make` with `label` (span underlines the caller's argument), `help` (the
  fix), and `code` (machine-readable).
- `error make --unspanned {msg: ...}` when there is no source location; the flag
  and a label are mutually exclusive.
- Full example: `references/patterns.md`.

## Anti-patterns

Flag these unless the repository provides a concrete reason:

- `each { if ... } | compact` where `where` expresses the filter;
- `$in |` at the start of a command body that already takes pipeline input;
- `mut` accumulators where `each`, `reduce`, or `scan` expresses the transform;
- string surgery on structured data instead of `from json`/`from toml`/`parse`;
- `any` type signatures that hide a real contract;
- swallowed exit codes (`| ignore` on a command whose status matters);
- `error make {msg: ...}` without `label`/`help` when the caller can act;
- short flags in checked-in code;
- helper commands that only rename an existing command;
- comments that narrate syntax or invent rationale.

## References

- [references/principles.md](references/principles.md) — expanded rationale for
  each principle.
- [references/patterns.md](references/patterns.md) — pipeline composition,
  command examples, code structure, error construction.
- [references/formatting.md](references/formatting.md) — Topiary conventions,
  spacing, declarations.
- [references/debugging.md](references/debugging.md) — `nu --ide-check` for
  agents, diagnostic parsing.

## Source material

- [Nushell book](https://www.nushell.sh/book/)
- [Nushell cookbook](https://www.nushell.sh/cookbook/)
- Adapted from the
  [`nushell-prophet/nushell-skills`](https://github.com/nushell-prophet/nushell-skills)
  collection (`nushell-style` 1.116.1), MIT-licensed.

## Related skills

- `code-as-literature` — comments, prose, and documentation voice.
- `engineering-principles` — domain modeling, boundaries, and error design.
- `nix-engineering-skill` — when the Nushell script is Nix build glue.
- `lightweight-spec-development` — when the script is part of a larger feature.
