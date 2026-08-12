# Testing reference

Use this reference when adding or changing tests in
maintained Bash repositories.

## Policy

`test-runner.bash` with `tests.sh` is the default
harness for Bash behavior tests of any scope, from
unit to integration. If the repository has no Bash
harness, bootstrap it; never add Bats, shunit2, ad
hoc loops, or one-off assertion scripts. Keep a working Bash
harness unless migration is requested; never add a
second framework. Lint, formatting, parser
checks, and generated docs are not behavior tests.

## Library map

Package roles, APIs, and vendored documentation are
cataloged in [imports.md](imports.md).

## Bootstrapping a missing harness

Use `tests/` for the main shell suite. Use a focused directory such as
`int/` only when the repository already separates
integration tests from other suites.

Recommended first files:

```text
<suite>/run_tests
<suite>/setup.sh
<suite>/teardown.sh
<suite>/testcases/can-run-harness.test.sh
```

Vendor the core loader and harness packages from
[imports.md](imports.md) with its dependency rule.
Do not copy files from unrelated local checkouts or
rely on a developer's global packages.

A new suite wrapper must work from any current
directory:

```bash
#!/bin/bash

set -euo pipefail

_base_dir="$(dirname "$(readlink -f "${BASH_SOURCE[0]}")")"
_repo_dir="$(dirname "$_base_dir")"
source "$_repo_dir/vendor.bash/github.com/reconquest/import.bash/import.bash"

import:use github.com/reconquest/test-runner.bash

:main() {
    test-runner:set-local-setup "$_base_dir/setup.sh"
    test-runner:set-local-teardown "$_base_dir/teardown.sh"
    test-runner:set-testcases-dir "$_base_dir/testcases"

    test-runner:run "${@}"
}

:main "${@}"
```

## Runner wrappers

For an existing direct `tests.sh` wrapper:

```bash
tests:main -d tests/testcases -s tests/local-setup.sh "${@:--A}"
```

Custom options (`test-runner:set-custom-opts`,
`test-runner:handle-custom-opt`), argument handling
(`test-runner:handle-args`), and progress
(`test-runner:progress`) also belong in wrapper
hooks, not duplicated in testcase files.

## Setup files

Setup owns shared dependencies, PATH changes,
temp directories, and suite-wide fixtures; each
testcase owns behavior-specific fixtures and
assertions. Testcase files are
Bash fragments executed by the runner: no shebang,
strict mode, or import boilerplate. A setup file looks
like:

```bash
tests:clone -r vendor.bash vendor.bash
tests:involve opts.bash
```

Use these `tests.sh` helpers instead of open-coded setup
plumbing:

- `tests:involve file` copies and sources a library
- `tests:require file` sources a file with debug output
- `tests:clone source dest` copies fixture files
- `tests:clone -r source dest` copies fixture trees
- `tests:make-tmp-dir path` creates temp directories
- `tests:cd path` and `tests:cd-tmp-dir path` set cwd

Use `tests/setup.sh` or `tests/local-setup.sh` according to
local convention. Keep teardown empty when the runner or
library cleanup already owns the state.

## Testcase names

Name testcase files as lowercase behavior sentences ending
in `.test.sh`:

```text
can-parse-long-opt-with-value.test.sh
```

Use one behavior per file. Combine variants only when they
are the same behavior with two spellings, such as short and
long option forms.

## Testcase shape

```bash
typeset -A opts
typeset -a args

opts:parse opts args --delta: -- 1 --delta=2 3

tests:assert-equals "2" "${opts[--delta]}"
tests:assert-equals "3" "${#args[@]}"
```

Use the namespace style of the library under test:
`opts:parse`, `import:use`, `tmux:send`,
`vim-tests:start`, and so on.

## Assertion vocabulary

Use `tests.sh` helpers:

Command execution:

- `tests:ensure command ...` for expected success
- `tests:not tests:ensure command ...` for expected failure
- `tests:eval command ...` to capture stdout, stderr, and
  exit code without failing immediately
- `tests:runtime command ...` when the tested command may
  run long enough to need live output handling
- `tests:pipe command ...` when pipe behavior is the
  contract
- `tests:value var command ...` to capture exact stdout into
  a variable

Result assertions:

- `tests:assert-success` and `tests:assert-fail` for the
  last captured command
- `tests:assert-exitcode N` for a specific exit status
- `tests:assert-equals expected actual` for scalars
- `tests:assert-stdout text` and `tests:assert-stderr text`
  for literal output fragments
- `tests:assert-stdout-empty` and
  `tests:assert-stderr-empty` for silence
- `tests:assert-stdout-re re`, `tests:assert-stderr-re re`,
  and `tests:assert-re stdout|stderr|file re` for variable
  text such as PIDs, paths, colors, or timing
- `tests:assert-no-diff expected actual` for exact
  multiline output or files
- `tests:assert-test ...` for shell `test` predicates
- `tests:fail message` for impossible branches inside test
  scaffolding

When existing tests assert `$?` directly after a special
inline `eval`, preserve that pattern for the same API. Do
not expand it into a custom harness.

Do not hide an expected failure behind an `if`;
make it a visible assertion:

```bash
tests:eval opts:parse opts args --data: -- --data
tests:assert-stderr "option '--data' requires an argument"
tests:assert-fail
```

## Fixtures

Create fixtures inline; keep checked-in fixtures only
when many tests share the same executable or data file,
such as a fake request handler under `tests/`.

```bash
tests:put script.bash <<EOF
source import.bash
import:use lib-a
EOF
```

Use nested heredoc delimiters when generating testcases or
scripts inside scripts:

```bash
put testcases/put-contents.test.sh <<OUTER
tests:put multiline-file <<CONTENTS
1
2
3
CONTENTS
OUTER
```

Good delimiter names are short and contextual:
`COMMAND`, `GO`, `VIMRC`, `VIML`, or `PY`.

## Mocking external commands

Stub external commands with shell functions in the testcase.
Delegate to the real command with `command` when the test
still needs it.

```bash
git() {
    tests:eval echo "$*" '>>' "$(tests:get-tmp-dir)/git.log"
    command git "$@"
}
```

For remote runners or daemons, use a fake runner that prints
the command it would run. Use real network, SSH, tmux, Vim,
container, or daemon dependencies only when the repository is
specifically testing that integration.

## Shell-word behavior

When testing `tests:eval`, option parsers, redirects, or
pipes, preserve the exact shell-word semantics under test.
Pass pipe and redirect tokens as separate arguments when
that is the behavior:

```bash
tests:ensure echo 1 '>&2'
tests:assert-stdout ''
tests:assert-stderr '1'
```

## Self-hosted harness tests

When testing `tests.sh` or `test-runner.bash`, the outer
testcase writes inner `.test.sh` files, runs the harness, and
asserts the resulting summary or debug output.

```bash
put testcases/echo-meep-success.test.sh <<EOF
tests:eval echo meep
tests:assert-stdout meep
EOF

ensure tests.sh -d testcases -A
assert-stdout '1 tests (1 assertions) done successfully!'
```

Some self-hosted tests import the `tests.sh` namespace in
setup and call helpers without the `tests:` prefix. Match the
local setup instead of mixing both styles.

## Background and interactive tests

Use harness helpers for long-lived processes:

- `tests:run-background id command ...`
- `tests:get-background-pid id`
- `tests:get-background-stdout id`
- `tests:get-background-stderr id`
- `tests:stop-background id`
- `tests:wait-file-matches file re interval timeout`
- `tests:wait-file-not-matches file re interval timeout`
- `tests:wait-file-changes file interval timeout`

For tmux and Vim helpers, drive behavior through the
public wrappers cataloged in [imports.md](imports.md).
End sessions in the testcase or rely on the runner
cleanup trap already present in that repository.

## Running tests

Run the repository wrapper:

```bash
./run_tests.sh
./run_tests
./tests/run_tests
```

Use the local focused mode while iterating:

```bash
./run_tests.sh -O parse-long
./run_tests.sh -v -O parse-long
```