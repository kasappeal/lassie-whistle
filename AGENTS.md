# Agent instructions

- Follow the architecture, TypeScript conventions, and verification requirements in [CONTRIBUTING.md](CONTRIBUTING.md).
- Treat the committed docs as the behavior contract and keep them truthful:
  - [docs/architecture.md](docs/architecture.md) — boundaries, stack, layers, ports, the testing discipline.
  - [docs/glossary.md](docs/glossary.md) — the vocabulary; new user-facing concepts must be defined there before they appear in the config, reports, or code.
  - [docs/flow.md](docs/flow.md) — what the core does, for every platform.
  - [docs/connector-api.md](docs/connector-api.md) — the public connector API; changing it is a breaking change for outside connectors.
  - [docs/configuration.md](docs/configuration.md) and [docs/connectors/](docs/connectors/) — every config field and each built-in connector's behavior.
- whistle uses only Lassie's public HTTP API. Anything Lassie does not offer is a separate, agreed Lassie change.
- Work on one agreed task at a time. Implement, test, explain, and stop for review before starting the next task.
- Keep each change limited to the current task. Do not add speculative features or unrelated refactors.
- Doc changes accompany the code they describe: a behavior change without its doc update is an incomplete change.
