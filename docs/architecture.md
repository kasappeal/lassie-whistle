# Architecture

How whistle is built. Terms are defined in the [glossary](glossary.md); the behavior is in the [GitHub flow](github-flow.md).

## The one-sentence version

whistle is a small local bridge: it polls GitHub for matching issues and command comments, calls Lassie's public HTTP API, and turns Lassie's event stream into issue comments — keeping just enough state to never act twice on the same thing.

## Boundaries

- **Lassie stays untouched.** whistle uses only Lassie's public HTTP API (`POST /v1/runs`, `GET /v1/runs/{id}`, `POST /v1/runs/{id}/answer`, `POST /v1/runs/{id}/message`, `GET /v1/projects`, `GET /v1/events/stream`). If whistle needs something Lassie does not offer, that is a Lassie change, agreed separately.
- **Local-first.** whistle runs on the same machine as Lassie. No webhooks, no public endpoint, no auth on the Lassie API.
- **whistle never touches git.** Branches, pushes and pull requests belong to Lassie workflows.

## Layers

Dependencies point inward only. The domain knows nothing about adapters; adapters know nothing about each other; `cmd` wires them together.

```text
cmd/lassie-whistle/          the binary: load config, wire adapters, run until stopped
internal/
├── domain/                  issues, filters, links, command parsing, report text
├── app/                     use cases + ports
└── adapters/
    ├── config/              the YAML configuration
    ├── github/              GitHub REST client (net/http)
    ├── lassie/              Lassie HTTP client and event stream (SSE) reader
    └── persistence/sqlite/  links, baseline, handled comments, cursors
```

### Domain (`internal/domain`)

Plain Go, no external libraries. Whether an issue matches a repo's filter, the `/lassie` command parsing, the marker, and the text of every report. Pure functions, easy to test with tables.

### Application (`internal/app`)

Three use cases, each a loop the binary runs:

- **Issue poller** — polls watched repos, applies the baseline and link rules, starts runs, posts the start report.
- **Comment relay** — polls comments, finds command comments, delivers them as answer or message, reacts with 👀.
- **Event relay** — reads the Lassie event stream from the event cursor, posts reports for linked runs, removes links on `run_deleted`, stores the cursor.

Ports (interfaces the adapters fulfill):

- `GitHub` — list matching issues (with ETag), list comments since a time, post a comment, add a reaction, get the token owner.
- `Lassie` — create a run, get a run, answer, message, list projects, stream events from a sequence number.
- `Store` — links, baseline marks, handled comment IDs, pending commands, ETags, comment cursors, the event cursor.

### Adapters (`internal/adapters`)

Translate external formats (GitHub JSON, Lassie JSON, SSE, YAML, SQL) into domain types at the boundary. Dependencies: `gopkg.in/yaml.v3` and `modernc.org/sqlite` (the same as Lassie); everything else is the standard library.

## Testing

- Domain and app are tested with table-driven unit tests and hand-written fakes of the ports. No network, no real Lassie, no real GitHub.
- Adapters are tested against `net/http/httptest` servers that replay recorded GitHub and Lassie responses.
- `go test ./...` and `go vet ./...` must pass.
