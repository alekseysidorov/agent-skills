# Nushell principles

Expanded rationale for the principles in `SKILL.md`. Read this when a decision
needs justification, not as a checklist.

## The pipeline is the program

Nushell's value is the pipeline: data enters, transformations compose, output
leaves. A pipeline makes the data flow visible; an imperative loop hides it
behind mutable state.

```nushell
# Preferred: the shape of the data is the shape of the code
$records
| where status == "active"
| update name { str trim }
| sort-by name

# Avoid: the reader must track `result` across the loop
mut result = []
for record in $records {
    if $record.status == "active" {
        $result = $result | append ($record | update name { str trim })
    }
}
$result | sort-by name
```

Reach for `mut` only when the algorithm is genuinely stateful and `scan` does
not express it.

## Keep data structured

Parse once at the boundary, then work with tables and records. String surgery
loses structure and breaks on the next input variant.

```nushell
# Preferred
open --raw $file | from json | get items | where enabled

# Avoid
open --raw $file | str replace --all '"' '' | split row ',' | ...
```

`open` already parses known formats; use `--raw` only when you want the bytes.

## Declare types at boundaries

A type signature documents the contract and lets `nu --ide-check` catch mistakes
before runtime. Parse untrusted input into a shape the rest of the script can
trust, then let the core rely on it.

```nushell
export def load-config [path: path]: nothing -> record {
    open $path | from toml
}
```

Use `oneof<T, nothing>` for a value-or-null result; `any` hides the contract.

## Effects at the edge

Keep transformations pure and push filesystem, subprocess, and terminal effects
into thin wrappers. A pure pipeline is easy to test; an effectful one is not.

```nushell
# Pure core
def summarize [rows: table]: nothing -> table {
    $rows | group-by kind --to-table | update items { length }
}

# Imperative shell
def main [path: path] {
    summarize (open $path | from json)
}
```

## Fail loudly and early

A silent failure is worse than a crash. Use `error make` with `label`, `help`,
and `code` so the caller can act. Preserve child exit codes instead of
collapsing them to `1`.

```nushell
let result = (^tool ...$args | complete)
if $result.exit_code != 0 {
    error make {
        msg: $"tool failed with status ($result.exit_code)"
        help: "check the tool's diagnostics"
        code: "app::tool::failed"
    }
}
```

## Readable over clever

One transformation per line, no redundant `$in`, names that carry domain
meaning. Clever one-liners save keystrokes and cost comprehension.

```nushell
# Preferred
$history
| where start_timestamp > ((date now) - 1wk)
| get command
| uniq --count
| sort-by count --reverse

# Avoid
$history | where start_timestamp > ((date now) - 1wk) | get command | uniq --count | sort-by count --reverse
```

## Verify before done

`nu --ide-check` catches undefined variables, type mismatches, and missing
arguments statically. It does not catch runtime errors, so also run the script.

```bash
nu --ide-check 100 file.nu | nu --stdin --commands 'lines | each { from json } | where type == "diagnostic"'
```

An empty result means no static errors only if the file was read; `--ide-check`
exits 0 even when it reports diagnostics.
