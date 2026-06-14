# Shell Style

Conventions for maintained shell scripts.

## Quick start

```bash
npx skills add kovetskiy/ancient-shell-style
```

Then ask your agent to use the skill when reviewing or changing a maintained
shell file:

```text
Review this Bash script using the shell style conventions.
```

For install or target-agent options, run:

```bash
npx skills --help
```

## Scope

Use this skill for:

- standalone Bash or POSIX sh scripts
- sourced shell libraries
- shell fragments that are becoming maintained files
- public shell APIs that need generated `shdoc` documentation
- Bash tests using `test-runner.bash` with `tests.sh`

Do not use it for disposable terminal one-liners unless the task is to turn
the one-liner into a maintained script.

## Agent workflow

The skill tells an agent to:

- identify the shell dialect before editing
- distinguish executable scripts from sourced libraries and data fragments
- keep top-level script shape readable
- prefer `:main`, `:usage`, `:cleanup`, and colon namespaces when they fit
- quote expansions unless splitting or globbing is intentional
- keep stdout for data and stderr for diagnostics
- verify external commands, endpoints, and sourced files before hard-coding
  assumptions
- run `shfmt`, ShellCheck, parser checks, and `shdoc` when relevant
- inspect generated shdoc Markdown before finishing documentation work
- test behavior through `test-runner.bash` with `tests.sh`, or through the
  repository's existing shell harness when migration is not in scope

Testing policy is in [`references/tests.md`](references/tests.md).
Imported shell package roles and the `vendor.bash/` documentation convention
are in [`references/imports.md`](references/imports.md).

## Requirements

Install the tools and vendored libraries that apply to the target repository:

- `shellcheck` for static analysis
- `shfmt` for formatting
- `shdoc` for generated shell API documentation
- the target shell parser, such as `bash -n` or `dash -n`
- vendored `test-runner.bash`, `tests.sh`, and `import.bash` when adding
  Bash behavior tests

## License

MIT. See [LICENSE](LICENSE).
