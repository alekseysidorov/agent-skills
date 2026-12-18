# Technical fidelity

Narrative smoothness is never a reason to overstate what the evidence shows.
Before writing about existing software, identify the facts and where they come
from. Use source code, tests, public contracts, design records, and observed
behavior as evidence, while recognizing that each may be incomplete or
conflicting.

## Keep kinds of claims distinct

- **Observed behavior:** what a test, trace, or execution demonstrated.
- **Documented contract:** behavior promised by a public interface or
  specification.
- **Implementation fact:** what the inspected code currently does.
- **Design intention:** a rationale supported by a decision record or other
  direct evidence.
- **Interpretation:** an explanation inferred from evidence; state it as such
  when it is consequential or uncertain.
- **Hypothesis:** a possibility that has not been established.
- **Simplification:** a deliberate omission used to explain a model; say what it
  leaves out when that omission might mislead.
- **Historical claim:** a statement about why or when a decision was made;
  require historical evidence, not merely a plausible explanation.

Do not silently turn one kind of claim into another. If a reason remains
unknown, explain the mechanism and identify the uncertainty instead of inventing
its origin story.

## Trace the important behavior

For each central explanation, verify the relevant ownership boundaries, inputs,
state transitions, ordering, failure cases, and conditions. Follow the behavior
across consumers when a component's local implementation does not establish the
whole contract. Check the claims in examples against tests or other evidence.

When sources disagree, investigate the difference and describe the scope of what
is known. Do not automatically treat code, tests, or prose as authoritative
without understanding what each represents. Do not change implementation to
match a more satisfying story during a documentation task.

## Leave uncertainty visible

If essential facts cannot be established, narrow the claim, name the unknown, or
defer the explanation. A gap is better than a fabricated causal link. Keep an
internal evidence map for substantial work so important claims can be checked
again during review; it need not become part of the published document.
