---
name: local-tools
description: "Use when a task needs a CLI tool or script whose availability is uncertain: verify first, fetch on demand with nix, and prefer nushell for scripts. Covers NixOS, macOS with nix, and Windows with WSL."
---

# Local tools

Assume nothing about what is installed. The working environments are NixOS,
nix-darwin/macOS with nix, or Windows where the work happens inside WSL; nix is
the reliable fallback on all of them.

## Check before use

1. `command -v <tool>` — does it exist at all?
2. Note where it comes from: `/nix/store/…`, a home-manager or nix-darwin
   profile, or a system package manager. On macOS a tool may resolve to Homebrew
   instead of nix; when versions matter, prefer the nix build.
3. Do not assume `apt`, `brew`, `sudo`, or bare `python` exist.

## Fetch tools on demand

Prefer ephemeral over persistent:

- One-shot command: `nix run nixpkgs#<pkg> -- <args>`.
- Several commands in one session: `nix shell nixpkgs#<pkg> -c <cmd>`.
- A project that already has a flake: use its devShell (`nix develop`); do not
  invent a flake unless asked.
- Persistent install: ask first. Never install into a profile managed by
  home-manager or nix-darwin — the next switch reverts it. Keep agent-installed
  tools in a separate profile directory.

The first run of a package may download from a binary cache; that is normal
latency, not a hang.

## Python

`python3` may be missing or non-hermetic; bare `python` is usually missing.

- Standard library only: `nix run nixpkgs#python3 -- script.py`.
- Third-party dependencies:
  `nix run nixpkgs#uv -- run --with <pkg> python
  script.py`.
- Trap: `nix shell nixpkgs#python3 nixpkgs#python3Packages.<pkg>` does not make
  the package importable. Do not use it.

## Scripting

- One-liners: run them in the shell the harness provides.
- Multi-step or reusable logic: prefer nushell. It is usually installed, and
  structured data beats text parsing. Invoke the interpreter explicitly
  (`nu -c '...'` or a `.nu` file) so behavior does not depend on which shell is
  active.
- Fall back to `bash -c` or `sh -c` only when nushell is missing.

## Red flags

- A command fails with "not found" and you reach for `apt install` or `brew`.
- You assume a tool exists because it existed in another environment.
- You build a multi-step pipeline as nested quoting in the ambient shell.
- You install into a managed profile without asking.

## References

- [references/recipes.md](references/recipes.md) — verified commands for tool
  fetching, Python, nushell, platform detection, and persistent profiles.
