---
name: narrative-technical-writing
description: >
  Write and review narrative technical documentation that builds an accurate
  mental model through coherent prose, causal reasoning, natural language,
  deliberate pacing, and meaningful transitions. Use for architecture
  explanations, design documents, engineering essays, technical articles,
  conceptual documentation, and explanations of complex systems. Especially
  useful when documentation reads like an inventory of components, disconnected
  facts, or an AI-generated outline instead of a continuous explanation.
---

# Narrative Technical Writing

Write technical explanations as connected reasoning, not as inventories of
correct facts. Help the reader understand what problem a system addresses, why
its mechanisms matter, how its parts interact, and what follows from that
interaction.

This skill governs explanatory prose. It does not replace API-reference,
procedural, or requirements documentation, and it never takes precedence over
technical fidelity.

## Workflow

1. **Identify the document's job.** Is it an explanation, decision record,
   reference, procedure, or a combination? Check repository-specific templates,
   style rules, and specialized skills first. Apply narrative guidance to the
   explanatory parts; do not treat concise or lookup-oriented structure as a
   defect merely because it is not a continuous story.
2. **Establish the facts.** Identify the audience, intended understanding, and
   relevant reader prerequisites; calibrate terminology, context, and examples
   accordingly. For existing software, inspect the sources relevant to the
   claims being reviewed: these may be code, tests, contracts, design records,
   or current documentation. Separate confirmed behavior from interpretation and
   uncertainty. Read `references/technical-fidelity.md` when describing an
   existing system.
3. **Choose the line of reasoning.** Decide what the reader starts believing,
   what question or constraint challenges that model, and how the explanation
   will answer it. Use a narrative mode from `references/narrative-design.md` if
   it helps; these modes are options, not templates.
4. **Draft connected prose.** Introduce concepts when they become necessary.
   Make important causal and contrasting relationships explicit. Develop a
   concrete example when it clarifies how the system behaves.
5. **Edit for continuity and voice.** Read the explanation as a continuous
   argument. Improve sentence, paragraph, and section transitions; natural
   syntax; pacing; and rhythm. Load `references/prose-and-rhythm.md` for
   substantive writing or editing, not for every small copyedit.
6. **Verify the explanation.** Compare material claims against the evidence.
   Check that examples, simplifications, conditions, and unknowns are labeled
   accurately. For a substantial review, use `references/editorial-review.md` as
   a deeper pass over the editing and verification steps above, not as a second
   full workflow.
7. **Check reader understanding.** For significant architecture explanations,
   run the Reader Reconstruction Test in `references/reader-reconstruction.md`.
   Treat material misunderstanding as a defect to fix, not as a low score to
   explain away.

## Working principles

- Establish a real problem, question, or constraint before cataloging
  components.
- Let each idea prepare the next. Headings aid navigation; they do not supply
  missing reasoning or transitions.
- Prefer explicit verbs and relationships over compressed labels and noun
  chains. Do not confuse brevity with clarity.
- Vary sentence and paragraph shape to serve the thought. Do not enforce quotas,
  fixed templates, or a universal narrative arc.
- Use lists, tables, and reference sections when readers need lookup or exact
  enumeration. Use prose to explain why facts matter and how they connect.
- Judge a document against its purpose and local contract. An ADR can state a
  decision compactly; review its context and rationale where the ADR format
  requires them, but do not demand essay-like transitions between every rule.
- Never invent a design motive, history, contract, or dramatic complication to
  make the account read smoothly.
- Preserve the author's voice and the repository's conventions. Write in the
  requested language; for Russian, prefer natural Russian syntax over literal
  translations of English writing advice.

## References

- [Narrative design](references/narrative-design.md) — ways to shape the
  reader's intellectual journey.
- [Prose and rhythm](references/prose-and-rhythm.md) — sentence, paragraph, and
  section continuity; natural language and pacing.
- [Technical fidelity](references/technical-fidelity.md) — evidence, claims, and
  uncertainty when explaining software.
- [Editorial review](references/editorial-review.md) — a substantive revision
  and diagnostic rubric.
- [Reader reconstruction](references/reader-reconstruction.md) — an
  understanding check for substantial explanations.
- [Style examples](references/style-examples.md) — connected and disconnected
  explanations in English and Russian.
- [Bibliography](references/bibliography.md) — verified starting points for
  further reading.

For skill development and comparative testing, see `evals/`.
