---
name: ancient-shell-style
description: >-
  Lint, format, test, document, and harden maintained Bash, sh, and shell
  scripts and libraries — including one-liner conversions — with ShellCheck,
  shfmt, shdoc, and test-runner.bash.
---

# Shell Style

## Workflow

1. Fix structural and documentation issues before
   behavior.
2. Before hard-coding an external command, API,
   redirect, or sourced local shell file, probe the
   dependency once with `command -v`, `curl -I -L`,
   or a small sample call, and decide how failure
   should surface: fallback, redirect handling, or
   a clearer error.
3. For behavior changes, read
   [references/tests.md](references/tests.md) for
   harness policy, suite bootstrap, and assertion
   vocabulary.
4. In final notes, state whether `shdoc` passed.
   If the repo has no destination for generated
   docs, suggest an output command instead of
   inventing a path silently. Call out risky areas
   such as `eval`, background jobs, or unusual
   shell behavior explicitly.

## Style rules

### 1. Declare the shell honestly

If a file needs Bash features, make it Bash.

Bad:

```sh
#!/bin/sh
files=(a b)
[[ -n "$x" ]]
```

Good:

```bash
#!/usr/bin/env bash
files=(a b)
[[ -n "$x" ]]
```

### 2. Distinguish scripts, libraries, and data fragments

A standalone script can set shell options, parse
arguments, and `exit`; the entrypoint exits, while
helpers `return`. A sourced library must not exit
the caller's shell. A sourced data or config
fragment stays declarative; do not force script
conventions onto it.

### 3. Keep top-level code declarative

Put real flow inside functions. At the top level,
keep only declarations — shell options, constants,
env defaults, function definitions — plus
dependency-loading `source` or `import:use` calls
and, for a standalone script, the entrypoint call
at the bottom.

```bash
#!/usr/bin/env bash
set -euo pipefail

:main() {
    :
}

:main "$@"
```

### 4. Make true constants readonly

```bash
readonly CACHE_DIR=${CACHE_DIR:-$HOME/.cache/mytool}
```

### 5. Do not keep mutable runtime state in globals

Bad:

```bash
profile_name=''
result=''

:load-profile() {
    profile_name="$1"
    result=ok
}
```

Good:

```bash
:load-profile() {
    local profile_name="$1"
    local result=ok
    :
}
```

If state must travel across helpers, pass it as
arguments, print it, or use one explicit data
source.

### 6. Order functions for the reader

Group functions by role or subsystem so the file
reads top to bottom; do not sort them
alphabetically. A common layout: constants and
config, CLI helpers, then subsystem groups. In
libraries, keep the public API and the internal
helpers grouped instead of interleaved.

### 7. Use shell naming deliberately

- `:main()` for the entrypoint, when the script
  has one
- leading `:` for internal helpers
- an explicit namespace such as `tool:sync()` for
  exposed reusable functions
- extra `:` to group related helpers, such as
  `:history:add()` or `:cache:store()`
- hyphens over underscores in function names; keep
  `_` only to mirror an external name or preserve
  an established API
- no new bare function names, except command
  stubs that must match the external command

### 8. Give non-trivial CLIs a help and parsing layer

- `:usage()` or `:help()` for help text, rendered
  with a heredoc instead of a sequence of `echo`
- `:parse-opts()` for option parsing

```bash
:usage() {
    cat <<EOF
Usage:
    mytool [options] <arg>
EOF
}
```

### 9. Use strict mode deliberately

`set -euo pipefail` is a good baseline for
standalone scripts; in sourced files, changing
options globally can be hostile to the caller.
Handle important control points explicitly:

```bash
cd "$workdir" || return 1
```

Probe commands such as `systemctl is-active`,
`grep -q`, or `pgrep` use non-zero status to mean
"not found" or "inactive", not "fatal error". Give
an expected non-zero status an explicit context:
`|| true`, or an `if`/`case` branch when the
status itself is the data.

```bash
status=$(systemctl is-active a.service 2>/dev/null || true)
```

### 10. Declare locals early

In non-trivial functions, declare `local` variables
near the top, before the main logic, so function
inputs and mutable state stay obvious:

```bash
:main() {
    local mode="${1:-}"
    local config_file="${CONFIG_FILE:-$HOME/.config/x}"

    :
}
```

### 11. Quote expansions and use arrays for argv

Quote expansions by default; leave an expansion
unquoted only when splitting or globbing is
intentional. Build commands in arrays, not
strings, and forward arguments with `"$@"`.

Bad:

```bash
cp $src $dst
cmd="tar -czf $archive $dir"
$cmd
```

Good:

```bash
cp -- "$src" "$dst"
cmd=(tar -czf "$archive" "$dir")
"${cmd[@]}"
```

### 12. Keep stdout for data and stderr for diagnostics

Stdout is the script's public data channel; logs,
warnings, and errors go to stderr.

```bash
printf '%s\n' "$result"
printf 'warning: %s\n' "$message" >&2
```

### 13. Handle cleanup with named helpers and traps

Own the cleanup of temporary state with `mktemp`,
a named cleanup helper, and a trap. For capturing
local state in the trap, see Trap capture and
SC2064.

### 14. Avoid stringly execution

If `eval` is unavoidable,
isolate it in one place, document what input is
allowed, and test the quoting around it.

Bad:

```bash
eval "$user_supplied"
```

### 15. Manage background jobs deliberately

Record each background PID, include it in rule
13's cleanup, and `wait` for it; do not let
success paths leak processes or hide async
failures.

## Tool reference

The imported shell package catalog — vendoring
rules, vendored docs, and the bootstrap command —
is in [references/imports.md](references/imports.md);
read it before changing `import:use` calls or
`vendor.bash/` dependencies.

### Required pass

Run this pass on every touched maintained script
or shell library, with the shell from rule 1:

```bash
shfmt -ln bash -w script.sh
shellcheck --shell=bash script.sh
bash -n script.sh
shdoc script.sh >/tmp/script.md
```

For a non-trivial standalone CLI, also smoke-test
the help layer:

```bash
./script.sh --help >/dev/null
```

Follow contracted local source files:

```bash
shellcheck -x --shell=bash script.sh
```

Preview formatter changes without writing:

```bash
shfmt -ln bash -d script.sh
```

### shellcheck

```bash
shellcheck script.sh
shellcheck --shell=sh script.sh
shellcheck --severity=warning script.sh
```

Generate auto-fix suggestions as a diff:

```bash
shellcheck -f diff script.sh | git apply
```

Inline directives:

```bash
# shellcheck disable=SC2086
printf '%s\n' $var

# shellcheck source=./lib/helpers.sh
source "$DIR/helpers.sh"
```

Common warnings:

| Code   | Meaning |
|--------|---------|
| SC2086 | See rule 11 |
| SC2046 | See rule 11 |
| SC2006 | Use `$(...)` instead of backticks |
| SC2034 | Variable appears unused |
| SC2155 | Declare and assign separately when needed |
| SC2164 | See rule 9 |

#### Trap capture and SC2064

Under `set -u`, changing an intentionally
early-expanded trap into late expansion can break
cleanup once a local variable is gone.

Mechanical but risky rewrite:

```bash
tmpdir=$(mktemp -d)
trap ':cleanup "$tmpdir"' EXIT
```

Safer options:

- keep cleanup state in a variable whose lifetime
  survives until the trap runs, then use
  `trap :cleanup EXIT`
- when early capture is deliberate, keep it and
  suppress:

```bash
tmpdir=$(mktemp -d)
# shellcheck disable=SC2064
trap ":cleanup $(printf '%q' "$tmpdir")" EXIT
```

#### Namerefs and SC2034

SC2034 can fire on `local -n` namerefs or other
write-only output references even when the API is
correct; keep the clearer API and suppress instead
of contorting the code into globals.

```bash
:update-out() {
    local -n out_ref=$1
    # shellcheck disable=SC2034
    out_ref=$2
}
```

Full wiki: https://www.shellcheck.net/wiki/

### shfmt

Format a whole tree:

```bash
shfmt -w .
```

Useful flags:

- `-ln bash|posix|mksh|bats` to set the parser
- `-i N` to use spaces instead of tabs
- `-ci` to indent `case` bodies
- `-bn` to put binary operators on the next line
- `-sr` to normalize redirect spacing
- `-s` to simplify safe constructs

EditorConfig support:

```ini
[*.sh]
indent_style = space
indent_size = 4
shell_variant = bash
switch_case_indent = true
```

### shdoc

Fix source tags, never generated Markdown. If the
project commits generated reference Markdown,
regenerate it:

```bash
shdoc script.sh > REFERENCE.md
```

## Documentation and logging style

### 1. Document maintained shell files in source

Put a small file-level shdoc block near the top of
every maintained script or stable library:

```bash
# @file mytool
# @brief Synchronize project state across hosts.
# @description
#   Provides sync, status, and cleanup helpers.
```

Document exposed reusable functions immediately
above the function; treat the comment block as part
of the function contract:

```bash
# @description Synchronize project files to the host.
#
# @arg $1 string Hostname.
# @arg $2 string Source directory.
#
# @exitcode 0 If synchronization succeeded.
# @exitcode 1 If rsync failed.
#
# @see :sync:prepare()
tool:sync() {
    :
}
```

Internal helpers usually need no docblock. When
documenting one, pair `@internal` with a
descriptive tag:

```bash
# @internal
# @description Prepare sync state.
# @noargs
:sync:prepare() {
    :
}
```

### 2. Use shdoc tags deliberately

File-level tags:

- `@file` or `@name` for the file title
- `@brief` for a one-line file summary
- `@description` for the file overview

Function-level tags:

- `@description` for the main behavior
- `@example` for a real usage example
- `@option` for accepted flags
- `@arg` for positional arguments
- `@noargs` when no arguments are expected
- `@set` for variables set as part of the API
- `@stdin`, `@stdout`, and `@stderr` for stream
  contracts
- `@exitcode` for meaningful return codes
- `@see` for related functions or references
- `@internal` to keep helper docs out of the public
  reference
- `@deprecated` for deprecated functions
- `@section` to group related functions in the
  generated reference

Do not put function-only tags such as `@example` at
file top, and do not invent tags: shdoc output is
the verification source. Use tags only when they
add contract value.

### 3. Prefer contract details over narration

Describe the observable contract, not how robustly
or cleverly a function handles its task.

Bad:

```bash
# This function is responsible for handling lock file
# waiting in a pretty smart and robust way.
```

### 4. Log actions and state, not decoration

No decorative separator lines or punctuation runs
such as `====`, `----`, or `*****`;
prefer short labels and indentation.

Bad:

```bash
printf '%s\n' '===================='
printf '%s\n' 'Starting deploy'
printf '%s\n' '--------------------'
```

Good:

```bash
printf '%s\n' 'Starting deploy' >&2
printf '  %s\n' 'Building assets' >&2
printf '  %s\n' 'Uploading release' >&2
```

Use action wording for work in progress
(`building go binary`, `waiting for sshd`), state
wording for observations and transitions
(`is offline`, `TESTCASE PASSED`), and failure
wording that names the operation
(`error copying:`). Avoid vague wording.

### 5. Gate debug logs

Route debug output through one helper or one
verbosity gate, cheap to disable and easy to
recognize when enabled:

```bash
:debug() {
    (( VERBOSE > 0 )) || return 0
    printf '[debug] %s\n' "$*" >&2
}
```

### 6. Keep log prefixes simple and useful

Use small prefixes only when they add context:

```bash
printf '[build] building go binary... ' >&2
printf '[%s] starting sshd...\n' "$container" >&2
printf 'TESTCASE %s\n' "$testcase" >&2
printf 'assertion (%s): failed\n' "$name" >&2
```

A good prefix identifies the subsystem (`[build]`),
the instance (`[$container]`), or the operation
kind (`TESTCASE`, `assertion (...)`).
