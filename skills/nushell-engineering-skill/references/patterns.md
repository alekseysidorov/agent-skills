# Pipeline patterns

Detailed examples for Nushell pipeline composition.

## Leading pipe operator

Place `|` at the start of continuation lines, indented one level in from the
line that opens the pipeline:

````nushell
# Preferred
let row_type = $file_lines
    | each {
        str trim --right
        | if $in =~ '^```' { } else { 'text' }
    }
    | scan --fold 'text' {|curr prev| ... }

# Avoid
let row_type = $file_lines | each {
    str trim --right | if $in =~ '^```' { } else { 'text' }
} | scan --fold 'text' {|curr prev| ... }
````

A pipeline on the right of `let x = …` is a nested expression, so its `|` sits
one level in from the `let`. A top-level pipeline is not nested, so its `|`
stays at column 0.

## One step per line

A new line per `|` is the default. Two cases earn an exception.

**1. The stages read as one action.** `| lines | str trim` is "get clean lines";
`| uniq --count | sort-by count --reverse` is "rank by frequency".

```nushell
# Preferred — one transformation per line, groups left intact
history --long
| where start_timestamp > ((date now) - 1wk)
| get command
| parse --regex '^(?<head>[\w-]+)' | get head
| uniq --count | sort-by count --reverse

# Avoid — five distinct steps hidden in one line
history --long | where start_timestamp > ((date now) - 1wk) | get command | uniq --count | sort-by count --reverse
```

**2. A short parenthesised subexpression.** These are arguments to a command,
not the shape of the pipeline, so they stay inline:

```nushell
| merge ($row_type | wrap row_type)
| where {|i| ($i.path | path expand | path exists) }
let cfg = (open $file | from json)
```

## Other operators need parentheses

`|` is the only operator that continues a line on its own. A multi-line
expression built with `++`, `+`, `and`, `or`, … does not parse.

```nushell
# Fails to parse
let parts = [--config $config_path]
    ++ (if $verbose { [--verbose] } else { [] })

# Preferred: a pipeline, leading `|`
let parts = [--config $config_path]
    | append (if $verbose { [--verbose] } else { [] })
```

## Omit the redundant `$in |` prefix

When a command body starts with a pipeline command (`each`, `where`, `select`),
omit the `$in |` prefix — the input flows automatically:

```nushell
# Preferred: pipeline command receives input directly
export def extract-agents []: table -> table {
    where name? == "Task"
    | each { ... }
}

# Avoid: redundant $in
export def extract-agents []: table -> table {
    $in
    | where name? == "Task"
    | each { ... }
}
```

`$in` is still needed when you must capture the value in a variable for multiple
uses.

## Conditional pass-through with empty `{ }`

Use empty `{ }` for the branch that passes through unchanged:

```nushell
# Pass through on false condition
| if $nu.os-info.family == windows {
    str replace --all (char crlf) "\n"
} else { }
```

## `scan` for stateful transformations

Use `scan` from the standard library (`std/iter`) for sequences with state:

````nushell
use std/iter scan

| scan --fold 'text' {|curr_fence prev_fence|
    match $curr_fence {
        'text' => { if $prev_fence == 'closing-fence' { 'text' } else { $prev_fence } }
        '```' => { if $prev_fence == 'text' { '```' } else { 'closing-fence' } }
        _ => { $curr_fence }
    }
}
````

## Combine consecutive `each` closures

When consecutive `each` calls perform operations that can be piped, combine
them:

```nushell
# Preferred: single each with piped operations
| each { extract-text-content | str length }

# Avoid: separate each calls
| each { extract-text-content }
| each { str length }
```

## `each --keep-empty` preserves position

`each` drops the elements whose closure returned nothing, so the output is
shorter than the input. `--keep-empty` keeps a `null` in place instead:

```nushell
[1 2 3] | each {|x| if $x mod 2 == 0 { $x } }                # => [2]
[1 2 3] | each --keep-empty {|x| if $x mod 2 == 0 { $x } }   # => [null, 2, null]
```

## Data-first filtering

Define all data upfront, then filter. Prefer `where` over `each {if} | compact`:

```nushell
# Preferred: data-first, filter with where
[
    [--env-config $nu.env-path]
    [--config $nu.config-path]
]
| where {|i| $i.1 | path exists }
| flatten
```

---

## Command examples

### `match` for type and pattern dispatch

````nushell
export def classify-block-action [
    $row_type: string
]: nothing -> string {
    match $row_type {
        'text' => { 'print-as-it-is' }
        '```output-numd' => { 'delete' }
        $i if ($i =~ '^```nu(shell)?(\s|$)') => {
            if $i =~ 'no-run' { 'print-as-it-is' } else { 'execute' }
        }
        _ => { 'print-as-it-is' }
    }
}
````

### `items` for record iteration

```nushell
$record
| items {|k v|
    $v
    | str replace --regex '^\s*(\S)' '  $1'
    | str join (char nl)
    | $"($k):\n($in)"
}
```

### `in` for membership testing

```nushell
# Preferred
| where name? in ["Edit" "Write"]

# Avoid
| where { ($in.name? == "Edit") or ($in.name? == "Write") }
```

### `get --optional` for field extraction

`get --optional` keeps a `null` for every missing field, so the result lines up
with the input:

```nushell
# Preferred: get treats list-of-records as table
| get content --optional                # → [null, "result", null]

# Avoid: each + compact loses position information
| each { $in.content? }
| compact
```

### `where` row conditions vs closures

For simple conditions on lists, use row condition syntax (`$it`) instead of
closures:

```nushell
# Preferred: row condition with $it
| where $it =~ $UUID_PATTERN
| where $it > 0

# Avoid: closure form for simple conditions
| where { $in =~ $UUID_PATTERN }
```

A closure is needed when piping or combining operations:
`| where {|i| $i.1 | path exists }`.

---

## Error construction

`error make` takes more than `msg`, and the extra fields are what turn a bare
failure into a message the caller can act on.

```nushell
def "assert even" [n: int] {
    if $n mod 2 != 0 {
        error make {
            msg: "not an even number"
            label: {text: $"($n) is odd", span: (metadata $n).span}
            help: "pass a multiple of two"
            code: "demo::assert::not_even"
        }
    }
}
```

- `label` — one `{text, span}` record; `span: (metadata $n).span` underlines the
  caller's argument, not a line inside your command
- `help` — renders as a `help:` line; put the fix here, not in `msg`
- `code` — machine-readable code for matching

For an error with no meaningful source location, `error make --unspanned` skips
the span. **The flag and a label are mutually exclusive, and nothing warns.**

---

## Code structure examples

### Type signatures

Always include input/output type signatures:

```nushell
export def clean-markdown []: string -> string {
    ...
}

# Multiple return types (no commas)
export def run [
    file: path
]: [nothing -> string nothing -> nothing nothing -> record] {
    ...
}
```

A command that returns a value or null declares `oneof<T, nothing>`, not `any`.

### `@example` attributes

```nushell
@example "generate marker for block 3" {
    code-block-marker 3
} --result "#code-block-marker-open-3"
export def code-block-marker [
    index?: int
    --end
]: nothing -> string {
    ...
}
```

### Module exports for testing

Nushell has no private/public distinction within a file. Use a two-file pattern:

1. **commands.nu** — export ALL commands (public + helpers) for testability
2. **mod.nu** — re-export only the public API

```nushell
# commands.nu - export EVERYTHING (enables unit testing of helpers)
export def my-command [] { ... }
export def helper-function [] { ... }

# mod.nu - control public API (what users see)
export use commands.nu [ my-command ]
```

### `const` for static data

```nushell
const fence_options = [
    [short long description];

    [O no-output "execute code without outputting results"]
    [N no-run "do not execute code in block"]
]

export def list-fence-options []: nothing -> table {
    $fence_options | select long short description
}
```

### Variable naming

Use concise names for local variables with small scope; be more descriptive for
parameters and exports:

```nushell
# Concise when scope is small and context is clear
| rename s f
| into int s f
let len = $longest - $last

# More descriptive for exports/parameters
export def process-blocks [block_index: int] { ... }
```

### Helper extraction

Keep logic inline unless it is reused or the command becomes too long:

```nushell
# Inline when used once
| if (check-print-append $in) {
    create-indented-output
    | generate-print-statement
} else { }

# Extract when reused or complex
def apply-output-formatting []: string -> string { ... }
```

### Comments

Prefer comments that explain "why", not "what". **Never remove existing
comments** — they carry context the code alone does not.
