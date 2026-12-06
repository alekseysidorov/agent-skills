# Verified recipes

Commands verified with nix 2.35.6 (flakes and `nix-command` enabled) on
nix-darwin. Substitute the local registry alias if `nixpkgs` is not the default.

## One-shot tools

```sh
nix run nixpkgs#jq -- --version
```

Prints the tool version. Pass tool arguments after `--`; without it, nix
interprets them as its own flags.

## Python

Standard library script:

```sh
nix run nixpkgs#python3 -- script.py
```

Script with third-party dependencies (verified with `requests`):

```sh
nix run nixpkgs#uv -- run --with requests python -c \
  "import requests; print(requests.__version__)"
```

Do not use this; the module is not importable this way:

```sh
# Broken: site-packages are not wired together.
nix shell nixpkgs#python3 nixpkgs#python3Packages.requests -c \
  python3 -c "import requests"
```

For a repeated project environment, write a small `flake.nix` or `shell.nix`
using `python3.withPackages` and enter it with `nix develop`.

## Nushell

```sh
nu --version
nu -c 'ls | where size > 1mb | sort-by size | reverse | first 5'
```

Run a script file with `nu script.nu`. Prefer nushell for pipelines that would
otherwise need text parsing: records and lists survive every stage.

## Platform detection

```sh
uname -s                            # Linux or Darwin
test -f /etc/NIXOS && echo nixos
grep -qi microsoft /proc/version 2>/dev/null && echo wsl
```

`/run/current-system` exists on both NixOS and nix-darwin, so it does not
distinguish them; use `/etc/NIXOS`. Inside WSL, `uname -s` reports Linux and
`/proc/version` contains the Microsoft marker.

## Persistent agent profile

When a tool must survive across sessions and the user profile is managed by
home-manager or nix-darwin, keep agent-installed tools in a separate profile:

```sh
nix search nixpkgs <partial-name>   # confirm the exact package name first
nix profile add --profile ~/.agent-space/profile nixpkgs#<pkg>
nix profile list --profile ~/.agent-space/profile
```

Search before installing, and verify the exact package name rather than
guessing. The profile's `bin` directory must be on `PATH`. Profile-management
workflow adapted from the `nix-profile-manager` skill in `ypares/agent-skills`.
