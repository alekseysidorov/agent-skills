# Debugging with `--ide-check`

Use `nu --ide-check` for static analysis. It emits structured JSON diagnostics
with precise spans.

## What it catches

Caught statically:

- Undefined variable — `Variable not found.`
- Type mismatch — `Type mismatch.`
- Missing argument — `Missing required positional argument.`
- Wrong flag — `Command doesn't have flag X`
- Pipeline type error — `Command does not support string input.`
- Unclosed delimiters — `Unclosed delimiter.`

Not caught:

- Unknown command — runtime only (could be external)

## Parsing diagnostics

Don't run `--ide-check` raw: it floods stdout with type hints, and its spans are
byte offsets. Filter for real diagnostics (not type hints):

```bash
nu --ide-check 100 file.nu | nu --stdin --commands 'lines | each { from json } | where type == "diagnostic"'
```

An empty result means "no errors" only if the file was read. `--ide-check` exits
0 even when it reports diagnostics, so check its output, not its exit code.

## Agent workflow

1. When you finish writing or editing a `.nu` file, run `nu --ide-check` on it
   before considering it done.
2. An empty result after filtering for `type == "diagnostic"` means no static
   errors; then run the file to catch runtime errors.
