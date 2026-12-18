# Reader Reconstruction Test

Use this test for substantial architecture explanations and other documents
whose success depends on a reader forming a correct model. It checks whether the
document conveys relationships, not just whether it contains the right terms.

## Prepare

Write three to seven questions the document should enable a reader to answer.
Derive expected answers from verified sources, not from the draft. Depending on
the subject, questions might ask:

- Why does a mechanism exist, and which problem does it address?
- Which component owns a piece of state?
- What happens along a representative request or event lifecycle?
- What remains unknown after an operation returns?
- How do two components coordinate?
- Which assumption, if violated, changes the result?

## Reconstruct

Ask a reviewer who has not authored the explanation to read only the finished
document and answer the questions. Do not give them source code, research notes,
expected answers, or other private context. A separate agent or context can
provide useful independence if it receives only the document and questions; a
self-review in the author's existing context is a weaker fallback and must not
be described as independent.

## Compare and revise

Compare the reconstructed model with the verified expectations. Look for
incorrect conclusions encouraged by the prose, omitted conditions, ambiguous
ownership, misunderstood transitions, and connections the reader failed to make.
Revise the passages that caused the misunderstanding; do not merely add a
summary of the correct answers. Re-run the test after substantial revision.

A failed reconstruction is evidence of a documentation defect, not a failure of
the reviewer. For low-stakes or short documents, scale down the number of
questions or omit the formal test when the reader model is already obvious.
