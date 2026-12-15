# Calibration references

Before changing an established codebase, read representative examples from it,
especially files the maintainers consider exemplary. Infer preferences from
actual choices, including exceptions; do not infer a rule from one snippet.

Useful style references for this skill's initial calibration:

- [`context-logger`](https://github.com/alekseysidorov/context-logger): scope
  semantics, comments explaining invariants and recursive-logging hazards,
  public API docs.
- [`tower-http-client`](https://github.com/alekseysidorov/tower-http-client):
  small public surface, modular HTTP client API, examples.
- [`nix-devtools`](https://github.com/alekseysidorov/nix-devtools): explicit Nix
  expression structure, short and expanded forms coexisting.
- [`nixos-common-config`](https://github.com/alekseysidorov/nixos-common-config):
  declarative composition, semantic grouping, explanatory architecture comments.
- [`log`](https://github.com/rust-lang/log): compact conceptual public API with
  extensive contracts and documentation.
- [`hyper`](https://github.com/hyperium/hyper): contrasting example of
  unavoidable protocol/state-machine complexity; useful for studying the limits
  of formatting alone.

These are **calibration examples, not universally validated gold standards**.
Prefer the current repository's conventions to blindly copying another author's
style.
