# Narrative design

Narrative structure is a way to order technical understanding, not a demand to
make documentation theatrical. Begin from the reader's current model, introduce
the reason it is insufficient, and reveal mechanisms when their purpose becomes
clear. The sequence should be supported by the system's facts; do not turn a
teaching order into a claim about the system's development history.

## Choose a useful movement

### Problem-driven explanation

Start with a real need, show the constraint that makes the obvious approach
insufficient, then explain the mechanism and its consequences. This works well
for architecture and design rationale. Do not manufacture a problem to justify
an abstraction.

### Lifecycle narrative

Follow one request, event, resource, or transaction through its lifecycle. Track
who owns it, what changes, what the system knows at each point, and what remains
uncertain. This is useful for asynchronous workflows and stateful protocols.

### Comparative explanation

Establish a shared problem and compare plausible alternatives against the same
constraints. Describe each alternative fairly, including its costs. Explain the
trade-off without presenting a straw man or implying that the selected option
has no drawbacks.

### Investigative explanation

Begin with an observation that does not fit the expected model. Follow the
evidence, distinguish hypotheses from findings, and show how the conclusion
follows. This is useful for explaining bugs or surprising behavior. Do not
pretend a pedagogical investigation is the actual history of a discovery.

These movements can be combined. They are planning aids, not section headings or
mandatory outlines. A short explanation may need only a few connected
paragraphs; a reference page may not need a narrative at all.

## Compose the journey

Before drafting a substantial explanation, write a private sentence or paragraph
answering: **What should the reader come to understand, and through which
reasoning?** Then identify the starting model, central question, important
constraints, order of concepts, and one example that can carry the explanation.

Reveal only as much structure as helps the reader move forward. A component name
is useful after its role matters; a state diagram is useful when the transitions
have been introduced; a caveat belongs where it changes the reader's conclusion.
Resolve the central question at the end rather than merely reciting the
headings.

## Use tension honestly

Technical tension comes from real constraints: an asynchronous response leaves
an outcome uncertain, two requirements compete, or an edge case breaks a simple
model. Explain the constraint and its consequence without sensational language.
Do not invent incidents, stakes, or design history.

## Draw on composition references carefully

When studying examples of technical talks or essays, extract the progression of
ideas—familiar task, hidden constraint, insufficient model, then a more useful
model. Do not copy slide-like fragments, abrupt headings, or speaker-oriented
repetition into long-form prose. Rebuild the reasoning for the reader and medium
at hand.
