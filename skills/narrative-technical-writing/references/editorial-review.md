# Editorial review

Review the document as an argument, not only as a collection of sentences. First
read it from beginning to end without editing. Then inspect the flow,
composition, technical claims, and reader model.

Use the full sequence and rubric for substantive reviews. A small copyedit can
stay focused on the passage being changed; it does not need a scorecard.

## Review sequence

1. Identify the document's purpose and local contract. Check repository
   templates, style guidance, and relevant specialized skills. Decide which
   parts are explanatory and which are intentionally reference-oriented or
   procedural.
2. State the understanding or task the document should support. For an
   explanation, this is the mental model; for a reference or procedure, it may
   be accurate retrieval or successful completion of a task.
3. Trace the progression of ideas where narrative explanation is part of the
   document. Mark places where a concept appears before its context, an answer
   precedes its question, or a heading conceals a jump.
4. Check each adjacent pair of explanatory paragraphs: what real relation
   connects them? Rearrange or develop the reasoning rather than inserting a
   generic transition.
5. Read several paragraphs aloud or silently for natural syntax and rhythm. Look
   for noun chains, repeated constructions, fragments, unexplained pronouns, and
   artificial one-sentence paragraphs.
6. Check examples: do they develop the explanation, and are observed facts,
   simplifications, and hypotheticals distinguished?
7. Verify material claims against the evidence using `technical-fidelity.md`.
8. For substantial explanations, perform the Reader Reconstruction Test.
9. Revise the few passages responsible for the largest comprehension costs, then
   recheck factual fidelity.

Do not score a reference page for lacking a narrative arc. Assess whether its
organization serves lookup and whether its explanations make the relationships
that matter clear. A mixed document may need both kinds of review.

Normally one focused pass after drafting is enough; a second pass is reasonable
after substantial restructuring. Do not keep rewriting just to improve a score
or satisfy a checklist.

## Diagnostic rubric

Use this rubric to locate weaknesses, not as an optimization target. Rate each
dimension from 0 to 4: 0 means absent or fundamentally defective, 1 means major
weaknesses, 2 means partly effective with noticeable problems, 3 means effective
with minor weaknesses, and 4 means strong and consistent.

| Dimension                              |  Weight |
| -------------------------------------- | ------: |
| Causal and narrative continuity        |      30 |
| Accuracy of the reader's mental model  |      25 |
| Explanatory examples                   |      20 |
| Natural language and stylistic quality |      15 |
| Composition and rhythm                 |      10 |
| **Total**                              | **100** |

Apply the rubric to the document's explanatory purpose. If a dimension does not
fit (for example, explanatory examples in a terse reference table), mark it not
applicable and redistribute its weight across the applicable dimensions; record
that adjustment. Do not interpret intentional reference structure as poor
narrative continuity.

For each dimension, calculate `weight × (rating / 4)` and add the results. The
total is a diagnostic indicator, not a probability of correctness or a target
threshold. Do not infer that a high score makes a document acceptable.

## Non-negotiable gates

- **Technical fidelity:** no material architectural claim contradicts the
  verified evidence.
- **Semantic fidelity:** critical conditions, ordering, ownership, and state
  transitions retain their actual meaning.
- **Epistemic honesty:** hypotheses, simplifications, intentions, and observed
  behavior are not silently conflated.
- **Reader comprehension:** the intended reader can reconstruct the important
  model without being led to a substantial misunderstanding.

Any failed gate requires revision regardless of the numeric rubric. When asked
to review a document, report the overall assessment, gate results, concise
rubric reasoning, the most consequential comprehension problems, proposed
revisions, and remaining uncertainties. When asked to write, perform this review
internally; do not append a scorecard unless requested or needed to explain an
unresolved issue.
