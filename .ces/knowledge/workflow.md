# Workflow

## Checkout review (2026-12-18)

Use Node 22.12 or newer, npm ci, npm run check and npm run build. Start the companion local backend on its documented port, then validate sign-in, question flow, citations and sign-out in the rendered page.

Declared validation entry points are listed below. Run the subset required by the change and its dependencies.

- `package.json` provides `build` via `vite build`.
- `package.json` provides `check` via `tsc --noEmit`.

For CES maintenance, inspect `ces activation . --json`, read the relevant domain, update verified durable facts, run `git diff --check` and confirm scoped Git publication. Machine activation is registered independently for each checkout.

## Source evidence

- [README.md](../../README.md)
- [AGENTS.md](../../AGENTS.md)
- [package.json](../../package.json)
