# Contributing to lassie-whistle

## Development setup

lassie-whistle uses TypeScript on Node; the required Node version is in `package.json` `engines`.

```bash
npm install
npm test
```

Keep changes small and limited to the current task. Run the relevant tests and explain important design decisions as part of the review.

## Architecture

- `src/main.ts` is the composition root.
- `src/core` contains the flow and its ports. It must not import adapters, connectors, or external libraries.
- `src/adapters` contains infrastructure: configuration in `adapters/config`, the Lassie client in `adapters/lassie`, state in `adapters/store`.
- `src/connectors/<name>` contains a built-in connector. It may only import the public types in `src/api.ts`, never the core or adapters, exactly like an outside connector.
- Dependencies point inward: adapters and connectors depend on the core's types, not the reverse.
- Translate external formats into core types at the boundary. YAML, JSON and SQL shapes belong in their adapters.

## TypeScript conventions

- Only erasable syntax (Node runs the sources directly): no `enum`, no `namespace`, no parameter properties. `tsconfig.json` enforces it with `erasableSyntaxOnly`.
- Relative imports use the `.ts` extension.
- Prefer Node's standard library (`fetch`, `node:sqlite`, `node:test`) and keep dependencies minimal and justified.
- Prefer plain functions and object literals over classes; use a class when it clearly reads better.
- Name files after their main concept, in kebab-case: `event-relay.ts`.
- Wrap errors with context: `new Error("create run", { cause: err })`.

## Tests and verification

- Keep tests beside the code in `*.test.ts` files, run with `node --test`.
- Use table-driven tests for multiple cases of the same behavior.
- Use a temporary directory (`fs.mkdtempSync`) for files and `testdata/` for checked-in fixtures when needed.
- Unit tests are the default and must run without external services. Tests that need a running Lassie or the real GitHub API live in `*.integration.test.ts` and run with `npm run test:integration`.
- Fake external services through a small interface owned by the core or the adapter, with hand-written fakes; avoid mocking libraries.
- Run these checks for completed tasks:

```bash
npm test
npm run typecheck
```
