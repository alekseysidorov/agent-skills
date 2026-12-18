# Evaluation scenarios

Use these scenarios to test whether the skill improves explanations of real
software without changing their factual basis. Choose a public software project
with accessible source code, tests, and existing documentation. Record the
project and exact revision in the evaluation report, not in this portable skill.

The scenarios below define a comparative evaluation protocol; they do not claim
that such a comparison has already been run or that the skill's effectiveness is
established. The short files in `fixtures/` are practice checks for common
writing failures. They are not substitutes for the real-project comparison and
must not be reported as evidence of skill efficacy.

## Controlled comparison

For every scenario:

1. Choose a documentation task from the scenarios below and define its audience
   and learning goal.
2. Give both writing conditions the same source revision, evidence, audience,
   length expectations, and output request.
3. Produce one draft with the skill loaded and one without it. Keep the
   authoring model, tools, and available context as similar as practical.
4. Remove labels identifying the condition. Have readers assess the drafts
   without knowing which used the skill.
5. Ask readers to perform the same reconstruction questions for both drafts.
6. Compare factual fidelity, reader understanding, continuity, example value,
   naturalness, and unnecessary length. Preserve both drafts and reader answers
   with the evaluation record; do not tune the rubric after seeing which draft
   wins.

Do not claim a general skill improvement from one example. Repeat with different
projects or narrative modes where practical. A fluent but inaccurate draft is a
failure, regardless of preference ratings.

## Scenarios

### 1. Architecture with interacting components

Choose an existing subsystem with multiple cooperating components. Ask for an
explanation of why those components exist and how a representative operation
moves between them. Check that the draft establishes a problem before listing
names and explains ownership and causality.

### 2. Asynchronous lifecycle

Choose an operation whose request and completion are separated in time. Ask for
the lifecycle from initiation through success, failure, cancellation, or
reconciliation as supported by the evidence. Check that the explanation
distinguishes requested, accepted, pending, and completed states where those
differences exist.

### 3. Design trade-off

Choose a documented or observable design with plausible alternatives. Ask why a
reader might choose among them under the project's actual constraints. Check
that alternatives are represented fairly and that intention is not inferred from
implementation alone.

### 4. Surprising behavior

Choose a reproducible bug report, test case, or documented edge case. Ask for an
investigative explanation that distinguishes observation, hypothesis, and
verified cause. Check that the narrative does not invent a discovery history or
overstate what the evidence proves.

## Minimal task record

Record the project revision, task, intended audience, source files and tests
consulted, both drafts, reconstruction questions and expected answers, blind
reader responses, rubric assessments, and unresolved uncertainties. Keep
project-specific evaluation artifacts with that project or evaluation run, not
in the reusable skill.
