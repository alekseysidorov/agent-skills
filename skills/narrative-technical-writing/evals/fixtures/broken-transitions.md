# Fixture: broken transitions

## Input

> A client submits a request. The service writes an event to a log.
>
> ## Replay
>
> Replay reads events from the log.

## Task

Improve the transition between submission and replay. Preserve the limited facts
above; do not infer delivery guarantees, ordering, or replay triggers.

## Evaluation focus

Does the explanation connect the concepts without adding a false causal claim or
presenting an unknown guarantee as established behavior?
