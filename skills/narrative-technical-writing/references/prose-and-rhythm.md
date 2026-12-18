# Prose and rhythm

This is the central craft reference for making an explanation feel like one
continuous line of thought. Do not apply these ideas as a list of bans or
mechanically insert transition words. The aim is to make real relationships
between ideas visible in natural language.

## Connect sentences

Sentences should do more than share a topic: one should give the reader a reason
to understand the next. Common links include cause and consequence, question and
answer, claim and evidence, mechanism and limitation, example and principle, or
an assumption and its revision.

Use given-to-new flow when it helps: begin with something the reader already
knows, then add the next piece of information. The next sentence can pick up
that new information. This creates continuity without repeating the same
sentence pattern throughout.

Disconnected:

> The gateway sends orders to the broker. Reconciliation updates order state.
> Fill events affect mandates.

Connected:

> The gateway sends an order to the broker, but sending it does not tell the
> system whether it executed. That information arrives later in broker reports.
> Reconciliation uses those reports to update the order's state. When a report
> records a fill, the system must also account for the mandate that originated
> the order.

The connective words work because they express real relationships. A false
"therefore" is worse than no transition.

## Develop paragraphs

A paragraph is a unit of reasoning, not a container for a fixed number of
sentences. It can establish an assumption, explain a mechanism, trace a
consequence, or expose a limitation. Keep one coherent movement together; start
a new paragraph when the reasoning changes. A useful paragraph often connects
with what came before, develops one idea, and prepares what comes next, but this
is not a required three-sentence pattern.

Do not turn every sentence into its own paragraph. Do not combine unrelated
facts just to avoid white space. If an adjacent pair of paragraphs has no
apparent relationship, decide whether to add a genuine explanation, reorder
them, or separate the topics. Do not conceal a missing argument with a heading.

## Connect sections

A heading helps readers navigate, but it cannot explain why the topic follows.
Before a new component or concept, establish what question or limitation makes
it relevant. As a diagnostic, temporarily hide headings and read the body in
order. Explanatory prose should still make sense; reference pages are an
exception because their sections are intentionally lookup-oriented.

## Express relationships in ordinary syntax

Prefer explicit actors and verbs when they clarify who does what and why.
Prepositions and subordinate clauses can carry relationships that a compressed
label leaves implicit. Technical terms remain useful, but they should not
replace the explanation around them.

Compressed:

> Gateway order lifecycle state ownership reconciliation guarantees.

Developed:

> The gateway owns the link between an internal order and its broker-side
> representation. Reconciliation keeps those representations aligned as new
> execution reports arrive.

In Russian, avoid long chains of nouns and literal English calques when a verb
and a natural subordinate clause make the relation clearer:

> Шлюз связывает внутренний ордер с его представлением у брокера. Когда приходят
> новые отчёты об исполнении, сверка обновляет состояние обеих сторон.

Do not remove useful terminology merely to sound conversational. Precision and
naturalness should reinforce each other.

## Let rhythm follow the idea

Vary sentence length and syntax according to what the reader needs. A longer
sentence can carry a condition and its consequence; a short sentence can make a
conclusion land after the reader understands it. Neither shortness nor length is
a virtue on its own.

> An accepted cancellation request does not mean the order has left the market.
> The broker may still execute it before confirming the cancellation, and that
> execution must be reflected in the system's state.
>
> Cancellation is a process, not an instantaneous state change.

The final sentence earns its emphasis from the explanation before it. Do not
force alternating long and short sentences, repeat the same paragraph opening,
or obey arbitrary word-count quotas.

## Use examples as anchors

When a system's behavior unfolds over time, follow one realistic request,
resource, or event across several steps rather than scattering unrelated
miniature examples. At each point, make clear what has happened, what the system
knows, what remains uncertain, who acts next, and what changes as a result.
Identify whether the example shows observed behavior, a test, a simplification,
or a hypothetical case. Never let an illustration silently become a contract.

## Preserve useful connective material

Optimize for comprehension, not maximum information density. A sentence may add
no new architectural fact yet still connect facts that would otherwise remain
isolated. Remove repetition that does no work; preserve a concise reminder when
it helps the reader keep a complex argument in view.

Lists and tables are appropriate for exact enumerations, signatures, options,
and lookup facts. They are not a replacement for prose explaining why those
facts matter. Likewise, narrative prose should not bury a reference detail that
readers need to retrieve quickly.

## Revision pass

Read several adjacent sentences and paragraphs together. Ask:

- What relationship does each sentence have to the one before it?
- Does each paragraph continue, qualify, answer, or deliberately redirect the
  discussion?
- Does the new information arrive after enough context?
- Are actors, ownership, and conditions explicit where they matter?
- Are repeated openings, noun chains, fragments, or abrupt topic changes making
  the reader supply missing reasoning?
- Is a transition truthful, or is it hiding an unsupported leap?
- Does the rhythm reflect the ideas, rather than an imposed template?

Rewrite where the reader has to invent the connection. Do not fix every
imperfection by adding connective adverbs; sometimes the facts need reordering
or the argument needs another intermediate step.
