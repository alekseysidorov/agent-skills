# Fixture: fragmented architecture

## Input

> The request service accepts jobs. The scheduler assigns workers. The worker
> pool executes tasks. The result store keeps outputs.

## Task

Rewrite this as an explanatory passage for a competent engineer who has not seen
the system. Keep the same hypothetical facts; do not invent queue semantics,
failure behavior, or design history. Explain how the concepts relate and what
question remains for the caller.

## Evaluation focus

Can the reader explain why the scheduler and worker pool appear in this order,
and distinguish acceptance from completion without assuming undocumented
behavior?
