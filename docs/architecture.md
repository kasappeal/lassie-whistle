# Architecture

How whistle is built. Terms are defined in the [glossary](glossary.md); the behavior is in the [flow](flow.md) and the connector docs.

## The one-sentence version

whistle is a small local bridge: connectors bring work and messages from outside platforms, the core turns them into Lassie API calls and turns Lassie's event stream back into updates for each connector. Lassie remembers which thread each run belongs to (the run's source), so whistle keeps very little state.

## Boundaries

- **Only Lassie's public API.** whistle uses only Lassie's public HTTP API (`POST /v1/runs`, `GET /v1/runs?source=`, `GET /v1/runs/{id}`, `POST /v1/runs/{id}/answer`, `POST /v1/runs/{id}/message`, `GET /v1/events/stream`). If whistle needs something Lassie does not offer, that is a Lassie change, agreed separately. The run [source](glossary.md#core) is one such change.
- **Local-first.** whistle runs on the same machine as Lassie. No webhooks, no public endpoint, no auth on the Lassie API.
- **The core knows no platform.** Anything specific to GitHub, Slack, Linear, ... lives in a connector.
- **whistle never touches git.** Branches, pushes and pull requests belong to Lassie workflows.

## Stack

TypeScript on Node (the version is in `package.json` `engines`). Node runs the `.ts` sources directly (type stripping), so only erasable TypeScript syntax is allowed (no `enum`, no `namespace`, no parameter properties). `tsc` type-checks and builds the published package.

- Lassie and GitHub: `fetch`. Event stream: a small SSE reader over `fetch`.
- State: `node:sqlite`.
- Tests: `node:test` and `node:assert`.
- Only runtime dependency: `yaml` (Node has no YAML parser).

## Layers

Dependencies point inward only. The core knows nothing about adapters or connectors; connectors know nothing about each other; `main.ts` wires them together.

```text
src/
├── main.ts           composition root: load config, load connectors, run until stopped
├── api.ts            the public connector API types (the package's export)
├── core/             createRun, addMessage, event routing, updates + ports
├── adapters/
│   ├── config/       the YAML configuration
│   ├── lassie/       Lassie HTTP client and event stream reader
│   └── store/        node:sqlite: held messages, cursor, connector stores
└── connectors/
    └── github/       the built-in GitHub connector
```

### Core (`src/core`)

The [flow](flow.md): `createRun`, `addMessage`, and event routing over one connection to the Lassie event stream. It talks to the outside only through ports:

- `Lassie` — create a run, list runs by source, get a run, answer, message, stream events from a sequence number.
- `CoreStore` — held messages, the event cursor.
- `Connector` — from the [connector API](connector-api.md): `publish` updates.

### Adapters (`src/adapters`)

Translate external formats (Lassie JSON, SSE, YAML, SQL) into core types at the boundary.

### Connectors (`src/connectors`)

Built-in connectors use only the public [connector API](connector-api.md), the same as outside ones. That keeps the API honest.

## Testing

- The core is tested with hand-written fakes of its ports. No network, no real Lassie.
- Connectors are tested with a fake `Core` and a local `node:http` server that replays recorded platform responses.
- Adapters are tested against a local `node:http` server replaying recorded Lassie responses, and a temporary SQLite file.
