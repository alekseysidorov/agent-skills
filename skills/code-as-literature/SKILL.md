---
name: code-as-literature
description: Shape code, comments, and documentation for human reading pleasure without sacrificing correctness. Use when writing, editing, reviewing, or refactoring source code and technical documentation, especially when an AI-generated result feels mechanical, noisy, or hard to follow.
---

# Code as literature

> Code is executed by machines, but read, understood, and changed by people.

Write software as carefully as good technical prose: precise, composed,
economical, and pleasant to read. The goal is not merely _decodability_. A
reader should be able to follow the author's thought with little friction and,
ideally, enjoy the experience.

This is an editorial discipline, not a license to privilege aesthetics over
behavior. **Correctness, explicit contracts, and maintainability are
non-negotiable.** Never introduce cleverness, indirection, or abstraction solely
to make code look elegant.

## When to apply

Use this skill for production code, tests, examples, configuration, inline
comments, API docs, READMEs, guides, and design documents, especially when an
agent-generated result is technically correct but sounds mechanical. Adapt to
the project's language, formatter, conventions, and audience; do not impose one
aesthetic across every codebase.

## The reader's experience

Optimize three qualities:

1. **Visual rhythm.** Line breaks, indentation, and grouping reveal structure.
2. **Cognitive continuity.** Concepts arrive in an order that builds a model;
   reasons stay close to the code.
3. **Natural technical prose.** Concrete, accurate, calm, free of rhetorical
   filler.

Prefer a simple expression of a complex idea over a complex expression of a
simple idea.

## Before you finish: the self-review gate

Run this pass on your own diff before you call the work done. It is part of the
task, not an optional review the user has to request.

1. **Read the diff as a reader.** Start at the first changed line and read to
   the end without filling in context from memory. Mark every place where you
   stop, reread, or guess.
2. **Check each comment.** Does it add knowledge the code does not? Is it one
   idea per paragraph? Do the preposition and collocation sound like an engineer
   wrote them?
3. **Check each blank line.** Does it mark a real transition (prepare → execute,
   validate → apply, happy path → recovery)? Remove decorative blank lines and
   add missing ones at phase boundaries.
4. **Check each boundary.** Does every new function, module, or file have one
   reason to exist and one vocabulary? Would a reader know where to look for a
   change?
5. **Check the opening and the path.** Does the first sentence state the point?
   Does every term appear before it is used? Does each heading cover only its
   subject?
6. **Check for AI tells.** Remove ceremonial openings, inflated claims, "Ensure
   proper", "seamlessly", "robust", "comprehensive", and repeated sentence
   shapes.
7. **Check behavior and examples.** Tests, public contracts, and formatter
   output are unchanged, or the change is intentional and explained. Code
   examples are formatted as the formatter would produce them, and any stated
   output matches what the code does.

The work is done when the diff reads top to bottom without an unexplained stop,
every comment adds knowledge and uses natural English, every blank line marks a
phase, every module boundary is semantic, and the first sentence of each
document states the point. If any answer is no, fix it before you report. Do not
wait for the user to ask for a review.

## 1. Compose code into readable units

### Let visual boundaries follow semantic boundaries

- Keep closely related operations together.
- Separate distinct phases with a blank line when the transition is meaningful.
- Avoid both uninterrupted walls of code and artificial blank lines between
  every statement.
- Reveal nested structure when that helps the eye parse it; leave short,
  cohesive expressions compact.
- Preserve visual symmetry for genuinely symmetric operations, but do not force
  symmetry onto different behaviors.

A blank line should usually mean something changed: preparation becomes
execution, execution becomes interpretation, or the happy path gives way to
recovery.

### Keep the reader's working set small

- Prefer local names that carry useful meaning and remove the need to mentally
  evaluate nested expressions.
- Keep relevant state, invariants, and transformations near their use.
- Avoid making the reader jump between unrelated helpers to understand one
  operation.
- Extract functions when they form a meaningful concept or establish a useful
  boundary, not merely to reduce line count.
- Repeat a small amount of obvious structure when the alternative introduces an
  abstraction that is harder to follow.
- Prefer a clear, visible data flow to clever chaining when intermediate steps
  matter.
- When two lists must stay in sync (headers and rows, fields and parsers),
  derive one from the other or share a count; parallel lists drift.

### Split modules at semantic boundaries

A module boundary is a promise about what changes together. Split when:

- the file has more than one reason to change, or its name needs "and";
- it mixes domain layers (parsing, policy, I/O, presentation);
- tests need unrelated fixtures, or a reader must jump across files to follow
  one operation;
- a concept has its own vocabulary and invariants that the rest of the file does
  not share.

Do not split to hit a line count. A cohesive 600-line module is easier to read
than three 200-line modules that share state and pass it around. Keep the public
surface small, name the module after the concept rather than the layer, and put
its entry point where a reader will look first. In Rust, use `mod.rs` for a
directory and split only when the boundary is semantic. A semantic split usually
lands around 500 lines; keep tiny helpers in the parent module instead of
creating 20–50 line files.

### Give concepts honest names

- Name domain concepts rather than implementation trivia.
- Use consistent terms across code, comments, errors, and documentation.
- Do not invent synonyms for the same technical concept to avoid repetition.
- Avoid vague names (`data`, `manager`, `handler`, `process`) when the domain
  permits greater precision.
- Do not overname a short-lived value whose role is already evident.

### Respect the formatter

Use `rustfmt`, `nixfmt`, and other established formatters. They settle syntactic
layout; they do not decide conceptual structure. Change the structure of the
expression when necessary rather than fighting the formatter. A short alias can
be the right trade-off when a longer name breaks the formatter's line budget;
move the table or expression out before renaming.

## 2. Write comments as preserved engineering knowledge

**A comment should add information the surrounding code does not reliably
convey.** The information might be a reason, invariant, constraint, trade-off,
surprising behavior, or warning against a tempting but invalid change.

Prefer comments that explain:

- Why a choice was made, particularly when a simpler-looking alternative exists.
- What invariant makes a local optimization or shortcut correct.
- Which external constraint, compatibility requirement, or failure mode matters.
- What would break if someone changed the implementation in an apparently
  harmless way.
- Where a non-obvious algorithm comes from and which assumptions it needs.
- A concrete invariant such as counter order, negative zero, short reads, or
  limit semantics.

Avoid comments that:

- Narrate syntax or repeat an identifier: `// Iterate over items` before a loop.
- Announce a section without helping navigation.
- Inflate a simple fact with generic phrasing: `Ensure proper handling of...`.
- Speculate about historical reasons or present a plausible guess as established
  fact.
- Compensate for a confusing design that can reasonably be made clearer in code.

**Important exception:** public API documentation must explain observable
behavior and usage even when the implementation makes those obvious. Its
audience may never read the implementation.

### A useful contrast

Mechanical:

```rust
// Check whether the context is empty.
if context.is_empty() {
    return;
}
```

Knowledge-preserving:

```rust
// The top frame already contains inherited fields: each child
// receives a flattened copy when its scope is entered.
if let Some(top) = stack.top() {
    // ...
}
```

The second comment explains why reading only the top frame is valid. It protects
an invariant rather than describing the `if`.

### Paragraph the comment

A comment block is prose. Give it a lead sentence, then one paragraph per idea.
Use a blank comment line (`//`) between the fact and the reason, or between the
constraint and its consequence. Do not write a ten-line `//` wall with three
unrelated facts; split it or move the detail into the code.

The same rule applies inside a code block: a blank line should mark a phase
change, not a fixed interval. Group declarations, validation, transformation,
side effects, and cleanup.

### Use natural prepositions and collocations

Prepositions are where mechanical prose shows. Write the phrase an engineer
would say, not a literal translation:

- `on the hot path`, `in the loop`, `at the boundary`, `in the file`;
- `depends on`, `consists of`, `responsible for`, `different from`;
- `write to the target`, `read from the source`, `compare with a reference`;
- `by the worker` when the worker acts, `from the worker` when data originates
  there.

If the preposition feels arbitrary, read the sentence aloud and check the verb
or noun it belongs to. Prefer the collocation already used in the repository. Do
not alternate prepositions for variety; keep the same relation stable.

### Never fabricate rationale

If a workaround looks unusual, inspect tests, blame/history, issues, and
external contracts before explaining it. If its reason remains unknown, do not
invent a confident `// Required for compatibility` comment. Prefer
investigating, leaving the code uncommented, or explicitly identifying the
uncertainty in the review discussion.

## 3. Give technical prose a human voice

- State the concrete point early. Avoid ceremonial openings such as "It is
  important to note that..." or "This section aims to provide...".
- Prefer active verbs and specific nouns over nominalizations: "Reject
  unsupported schemes" rather than "Perform validation of scheme support."
- Vary sentence length according to the idea. Short sentences provide emphasis;
  longer sentences are justified when they carry an actual explanation.
- Use causal language (`because`, `so`, `otherwise`, `unless`) when it reveals a
  real dependency.
- Write in one language. If the repository is English, keep comments and docs
  English; mixed-language prompts can leak artifacts from one language into the
  other.
- Keep technical terminology stable. Repeating `scope` is better than
  alternating `scope`, `context`, and `environment` for stylistic variety.
- Sound natural, not chatty. Avoid forced jokes, artificial warmth, grand
  claims, and marketing language.
- Prefer ordinary English contractions when they fit the existing voice; do not
  enforce them.
- Use examples where they shorten the path to understanding, not merely to fill
  out a template.
- Avoid monotonous paragraph shapes, repetitive headings, and bullet lists that
  add no navigational value.

Do not mechanically shorten everything. An accurate, flowing explanation may be
longer than a terse but cryptic one.

## 4. Make documentation a guided discovery

Documentation should help the reader construct a useful model in a deliberate
order:

1. **Purpose:** What problem does this solve, and what is its boundary?
2. **Concepts:** What are the few entities and relationships needed to
   understand it?
3. **First use:** What is the smallest realistic working example?
4. **Behavior:** What happens, including errors, ownership, ordering, and
   lifecycle?
5. **Constraints:** What assumptions, trade-offs, and edge cases matter?
6. **Depth:** Where should an interested reader go next?

This is a useful default sequence, not a mandatory six-heading template. A tiny
utility may need two sentences; a complex subsystem may need an entire guide.

For Rustdoc, explain public contracts, errors, panics, safety, feature gates,
and representative usage as appropriate. For Nix modules, document the option's
meaning, evaluation assumptions, composition, and user-visible consequences.
Keep examples executable or clearly marked as illustrative.

A README should not read like a feature advertisement. Show the reader how the
system thinks and how to use it correctly.

A document is a path, not a pile of facts. Introduce a term before using it,
keep each heading to its subject, and let each paragraph carry one idea. If a
fact appears twice, keep the place where the reader needs it first and remove
the other. A heading is a promise: caveats that do not belong to it need their
own heading.

## 5. The reader's pass in detail

The gate above is the short version. For a larger change, read the whole file
rather than the diff and ask where the eye stops, whether a concept arrives
before its explanation, and whether every new name and abstraction earns its
cost. The goal is **less friction**, not fewer characters; do not optimize line
counts, comment counts, or readability scores as proxies for enjoyment.

## 6. Review heuristics

When reviewing someone else's code, ask:

- Can the reader see the major phases at a glance?
- Does each paragraph of code express one thought?
- Is any important dependency or invariant hidden far away?
- Is the result simpler _to understand_, not merely shorter?

Distinguish objective defects from stylistic preferences. Explain the reader
cost of a suggestion instead of declaring one layout superior.

## 7. Anti-patterns

- **Comment wallpaper:** every operation gets a comment; the reader reads the
  program twice.
- **Artificial breathing room:** blank lines at fixed intervals instead of
  between ideas.
- **Premature literary abstraction:** extra types or layers to look elegant.
- **Compressed cleverness:** an intricate expression that grows the reader's
  working set.
- **AI ceremonial prose:** "It is worth noting", "This function is responsible
  for", "Ensure proper", "seamlessly".
- **False confidence:** comments that explain motives never verified.
- **Sterile uniformity:** every function and paragraph forced into the same
  cadence.
- **Documentation as duplication:** the same description in README, module docs,
  API docs, and comments.

## 8. Calibrate to the author and repository

Before changing an established codebase, read representative examples from it,
especially files the maintainers consider exemplary. Infer preferences from
actual choices, including exceptions; do not infer a rule from one snippet.
Prefer the current repository's conventions to blindly copying another author's
style.

See [calibration references](references/calibration.md) for public examples.

## 9. Evidence and further reading

The principles combine empirical research, established practice, and editorial
judgment. The studies and public references are in
[evidence and further reading](references/evidence.md).
