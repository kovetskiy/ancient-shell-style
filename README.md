# Ancient Shell Style

Ancient Shell Style is an Agent Skill for maintained Bash and shell scripts. It
teaches an agent the local taste: small files, honest shell dialects,
colon-namespaced helpers, and modern tools handled with inherited suspicion.
`shfmt`, ShellCheck, and shdoc are welcome here. They are not in charge.

## Quick start

```bash
npx skills add kovetskiy/ancient-shell-style
```

Then ask your agent to use the skill when reviewing or changing a maintained
shell file:

```text
Use Ancient Shell Style to review this Bash script.
```

For global install flags, target-agent flags, or whatever fresh ritual the CLI
requires today, run:

```bash
npx skills --help
```

## Hello world, regrettably

Create a tiny maintained script:

```bash
cat > hello <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

:main() {
    local name

    name=${1:-world}
    printf 'hello, %s\n' "$name"
}

:main "$@"
EOF

chmod +x hello
./hello ancient-shell-style
```

Expected output:

```text
hello, ancient-shell-style
```

Now give it to an agent with Ancient Shell Style enabled. A useful first review
should check the script role, entrypoint, quoting, stdout/stderr split, parser
validity, formatting, and ShellCheck output. Yes, even for hello world. The
shell punishes confidence at every scale.

## When to use it

Use this skill for:

- standalone Bash or POSIX sh scripts
- sourced shell libraries
- shell fragments that are becoming maintained files
- public shell APIs that need generated `shdoc` documentation

Do not use it for disposable terminal one-liners unless the job is to turn the
one-liner into a script. A one-liner is allowed to die young.

## What the skill asks the agent to do

Ancient Shell Style pushes an agent to:

- identify the shell dialect before editing
- distinguish executable scripts from sourced libraries
- keep top-level script shape readable
- prefer `:main`, `:usage`, `:cleanup`, and colon namespaces when they fit
- quote expansions unless splitting or globbing is intentional
- keep stdout for data and stderr for diagnostics
- run `shfmt`, `shellcheck`, parser checks, and `shdoc` when relevant
- preserve deliberate dynamic Bash instead of replacing it with generic-looking
  safety theater

## Requirements

The skill expects the real tools to be available when they apply:

- `shellcheck` for static analysis
- `shfmt` for formatting
- `shdoc` for generated shell API documentation
- the target shell parser, such as `bash -n` or `dash -n`

## Status

Experimental but usable. It is mostly a taste-preserving review workflow, not a
magic wand. The wand was tried; it was just another shell script.

## License

MIT. See [LICENSE](LICENSE).
