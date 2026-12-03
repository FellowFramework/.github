# Contributing to Fellow Framework

Thank you for helping. Fellow is agent-first, so contributions from people and from coding agents follow the same
path, and both are reviewed by a person.

## Before you start

- **Bun only.** Use `bun` and `bunx`; Node.js is not supported and not needed.
- Read `AGENTS.md` in the repository: it is the same guide your agent should read.
- For anything larger than a fix, open an issue first and describe the problem, not only the solution.

## The loop

```bash
bun install
bun run typecheck
bun test packages            # database tests need DATABASE_URL (see .env.example)
cd examples/records && bun fellow check --tests
```

- **Docs change with the code.** Behaviour, CLI, diagnostics or API changes update `packages/core/docs/` in the
  same pull request; they are published at https://fellow.run/docs. `bun fellow docs:check --framework` must pass.
- **Commits** follow Conventional Commits, in English (`feat(core): ...`, `fix(cli): ...`).
- **Decisions** that shape the architecture get an ADR in `packages/core/docs/adr/`.
- A pull request says what changed, why, and how it was verified (commands and their results).

## Using an AI agent

Welcome. Say so in the pull request, keep the change small enough to review, and include the evidence: the checks
that ran and their output. The author of the pull request is responsible for every line in it.
