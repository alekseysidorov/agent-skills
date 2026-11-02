# Formatting conventions

These follow Topiary formatter conventions.

## Empty blocks with space

```nushell
# Preferred
} else { }
| if $in == null { } else { str join (char nl) }

# Avoid
} else {}
```

## Closure spacing

Single-expression closures have spaces inside braces:

```nushell
# Preferred
| update line { str join (char nl) }
| each { $in.items.row_type.0 }

# Avoid
| update line {str join (char nl)}
```

## Flag spacing

Declare a short alias only when the user explicitly asks for one. When present,
separate it from the long name with a space:

```nushell
# Preferred
--keep-order (-k)
--restore (-r)

# Avoid
--keep-order(-k)
```

## Document flags and parameters

A `#` comment right after a flag or parameter becomes its description in
`help <command>`, `<command> --help`, and tab-completion — Nushell reads it
straight out of the signature.

```nushell
# Preferred
export def 'main test-unit' [
    --json   # force machine-readable JSON even on a terminal
    --pretty # force the human view even when piped
    --all    # human view: also list passing tests (default: failures only)
] { ... }
```

Skip the comment when the name is already the whole explanation (`--force`,
`--verbose`).

## Multi-line records

```nushell
# Preferred
return {
    filename: $file
    comment: "the script didn't produce any output"
}

# Avoid
return { filename: $file,
    comment: "the script didn't produce any output"
}
```

## External command parentheses

Avoid unnecessary parentheses around external commands:

```nushell
# Preferred
^$nu.current-exe ...$args $script
| complete

# For multi-line, use parentheses with proper formatting
(
    ^$nu.current-exe --env-config $nu.env-path --config $nu.config-path
    --plugin-config $nu.plugin-path $script_path
)
```

## Variable declarations

No `$` prefix on left-hand side:

```nushell
# Preferred
let original_md = open --raw $file

# Avoid (older style)
let $original_md = open --raw $file
```
