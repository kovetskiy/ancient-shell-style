# Ancient Shell Style

Ancient Shell Style is an Agent Skill for maintained Bash and shell scripts.
It gives an agent a review workflow for ShellCheck, shfmt, shell dialects,
script structure, quoting, traps, cleanup, logging, and public shell APIs.

## Install

```bash
npx skills add kovetskiy/ancient-shell-style
```

To install globally or target a specific agent, use the flags supported by the
`skills` CLI.

## Use

After installation, ask your agent to use Ancient Shell Style when working on a
maintained Bash or shell script. It is meant for scripts, shell libraries, and
shell fragments that are becoming maintained files.

It is not meant for ad hoc terminal one-liners.

## Tools

Ancient Shell Style expects the agent to use the real tools:

- `shellcheck` for static analysis
- `shfmt` for formatting
- `shdoc` for generated documentation checks
- the target shell parser, such as `bash -n` or `dash -n`

## License

MIT. See [LICENSE](LICENSE).
