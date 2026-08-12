# Imported shell package reference

Use this reference when a Bash repository imports shell
packages with `import.bash` or vendors them under
`vendor.bash/github.com/reconquest/...`.

## Policy

- Preserve the repository's existing dependency mechanism and
  exact `import:use` strings, including suffixless package
  names, unless deliberately migrating the vendor layout.
- Put shell packages under `vendor.bash/`, not Go's `vendor/`
  directory.
- For missing shell packages in a repository that uses
  submodules or has no documented alternative, bootstrap
  them from the public upstream URL into the matching
  `vendor.bash/github.com/reconquest/` path:

  ```bash
  git submodule add https://github.com/reconquest/<package> \
      vendor.bash/github.com/reconquest/<package>
  ```
- Source `import.bash` once in the suite wrapper or shared
  setup, then load direct dependencies from there.

## Local vendored documentation

The vendored checkout documents the exact version in
use:

```text
vendor.bash/github.com/reconquest/<package>/README.md
vendor.bash/github.com/reconquest/<package>/docs/
vendor.bash/github.com/reconquest/<package>/REFERENCE.md
```

## Core loader and harness packages

### `import.bash`

- Role: the shell package loader.
- Main API: `import:use`.
- Notes: source the loader directly from
  `vendor.bash/github.com/reconquest/import.bash/import.bash`.

### `tests.sh`

- Role: testcase runtime and assertion library for Bash
  functional and integration tests.
- Notes: API vocabulary is in [tests.md](tests.md).

### `test-runner.bash`

- Role: suite wrapper layer around `tests.sh`.
- Notes: runner APIs and wrapper wiring are in
  [tests.md](tests.md).

## General shell support packages

### `opts.bash`

- Role: simple Bash option parser.
- Main API: `opts:parse`.
- Notes: parser tests should assert both the resulting options
  map and preserved positional arguments.

### `types.bash`

- Role: variable-shape predicates for Bash.
- Main API: helpers such as `types:is-array` and
  `types:is-assoc-array`.

### `coproc.bash`

- Role: low-level coprocess control.
- Main API: `coproc:*` helpers for starting a coprocess,
  getting file descriptors, sending input, and reading output.
- Use when: the public contract is direct coprocess behavior.

### `progress.bash`

- Role: spinner and progress display helpers.
- Main API: `progress:*` helpers.
- Use when: command-line code has a stable progress or spinner
  contract.
- Notes: assert stable stdout, stderr, process state, and final
  messages. Do not assert terminal animation frames unless the
  exact frames are the contract.

### `go-test.bash`

- Role: build and run Go-backed command fixtures while
  collecting coverage.
- Main API: `go-test:set-output-dir`, `go-test:build`,
  `go-test:run`, and `go-test:merge-coverage`.
- Use when: a shell suite already tests a Go binary or Go-backed
  shell integration this way.

## Integration helper packages

### `tmux.bash`

- Role: tmux session driver for interactive terminal tests.
- Main API: helpers such as `tmux:new-session`, `tmux:send`,
  `tmux:cat-screen`, `tmux:wait-sync`, and
  `tmux:kill-session`.

### `vim-test.bash`

- Role: Vim plugin test driver.
- Main API: `vim-tests:start`, `vim-tests:type`,
  `vim-tests:write-file`, `vim-tests:get-messages`,
  `vim-tests:end`, and `vim-tests:end-silent`.

### `ssh-test.bash`

- Role: SSH fixture and connection helper.
- Main API: `ssh-test:set-username`, `ssh-test:set-key-path`,
  `ssh-test:set-remote-runner`, key generation, sshd startup,
  and `ssh-test:connect:by-key`.

### `containers.bash`

- Role: container lifecycle helpers for integration suites.
- Main API: spawn, run, list, inspect IP/rootfs, destroy, wipe,
  and provider registration helpers.
- Notes: prefer this as the public test API for
  container-backed suites.

### `containers-bootstrap.bash`

- Role: bootstrap script builder for container fixtures.
- Main API: helpers that generate container bootstrap scripts
  for PATH setup, users, sudoers, and home directories.
- Notes: pair it with the repository's existing container
  provider instead of inventing ad hoc bootstrap heredocs.

### `hastur.bash`

- Role: historical Hastur container provider.
- Main API: `hastur:*` provider helpers.
- Use when: the repository already calls `hastur:*` directly or
  its existing container suite depends on Hastur.

### `blank.bash`

- Role: `blankd` server and request fixture helper.
- Main API: `blank:*` helpers in repositories that test the
  blank protocol or fixture server.

### `usage.bash`

- Role: historical usage/help support package.
- Main API: no stable public testing API in the usual upstream
  repository.
- Use when: the current repository already vendors and calls it.
- Notes: do not add it as a new dependency unless the task is to
  preserve or extend existing `usage.bash` behavior.

## Related shell documentation tool

### `shdoc`

- Role: shell documentation generator, run as a CLI rather than
  loaded with `import.bash`.
- Notes: verification and fix-at-source policy are in
  [SKILL.md](../SKILL.md#shdoc).