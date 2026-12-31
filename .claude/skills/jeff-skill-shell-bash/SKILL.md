---
name: jeff-skill-shell-bash
description: Defensive Bash scripting conventions — mandatory strict-mode header, trap cleanup, long-option argument parsing, logging helpers and main guard. Use when writing, editing, or reviewing any shell script, or when a Makefile, CI step, or automation task needs non-trivial shell.
---

# Shell & Bash Scripting

## Mandatory Script Header

Every script starts with this header:

```bash
#!/usr/bin/env bash

set -euo pipefail
IFS=$'\n\t'

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
SCRIPT_NAME="$(basename "${BASH_SOURCE[0]}")"
readonly SCRIPT_DIR SCRIPT_NAME
```

- Assign, then mark `readonly` — `readonly VAR="$(cmd)"` hides a failing `cmd` from `set -e` (ShellCheck SC2155)

## Trap Cleanup

Temp files come from `mktemp` and are removed on exit:

```bash
TEMP_FILE=""

cleanup() {
  local exit_code=$?
  [[ -n "$TEMP_FILE" ]] && rm -f "$TEMP_FILE"
  exit "$exit_code"
}
trap cleanup EXIT
```

## Argument Parsing

Use manual parsing — `getopts` doesn't support long options:

```bash
VERBOSE=false
DRY_RUN=false

parse_args() {
  while [[ $# -gt 0 ]]; do
    case "$1" in
      -v|--verbose) VERBOSE=true; shift ;;
      -n|--dry-run) DRY_RUN=true; shift ;;
      -h|--help)    usage; exit 0 ;;
      --)           shift; break ;;
      -*)           die "Unknown option: $1" ;;
      *)            break ;;
    esac
  done
  SOURCE="${1:-}"
  DEST="${2:-}"
}
```

## Conventions

- Use `[[ ]]`, never `[ ]`; use `(( ))` for arithmetic.
- Quote every expansion. No `eval`, and no command strings built from input.
- Function variables are `local`, constants `readonly`.
- Check that a path is set and expected before `rm -rf` or anything else destructive.
- Loop over command output with `while IFS= read -r x; do ...; done < <(cmd)`, so variables survive the loop.
- `mapfile` needs bash 4+, and macOS `/bin/bash` is 3.2: use a `while read` loop there.
- Track the PIDs of background jobs and wait for them.
- Log outcomes, not mechanics.
- Send errors to stderr and exit non-zero:

```bash
die() {
  echo "ERROR: $*" >&2
  exit 1
}
```

## Logging Pattern

```bash
log()   { echo "[$(date '+%Y-%m-%d %H:%M:%S')] [$1] ${*:2}"; }
info()  { log INFO "$@"; }
warn()  { log WARN "$@" >&2; }
error() { log ERROR "$@" >&2; }
debug() { [[ "${VERBOSE:-false}" == true ]] && log DEBUG "$@" || true; }
```

## Main Guard

Always guard execution so the script can be sourced for testing:

```bash
main() {
  parse_args "$@"
  # ...
}

if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
  main "$@"
fi
```

## Verify Before Calling It Done

Every script must pass both, with no output:

```bash
shellcheck -x script.sh       # -x follows `source`d files
shfmt -d -i 2 -ci script.sh   # -d shows the diff; rewrite with -w
```

Install with `brew install shellcheck shfmt` (macOS) or `sudo apt-get install shellcheck shfmt` (Debian/Ubuntu).
Fix ShellCheck findings rather than silencing them. A `# shellcheck disable=SCxxxx` directive is allowed only on the
single line that needs it, with a comment saying why the warning is wrong there.

`scripts/common-utils.sh` in this skill is the starting point for reusable helpers.
