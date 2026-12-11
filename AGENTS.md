# Agent instructions

- Follow the architecture, Go conventions, and verification requirements in [CONTRIBUTING.md](CONTRIBUTING.md).
- Treat the committed docs as the behavior contract and keep them truthful:
  - [docs/architecture.md](docs/architecture.md) — boundaries, layers, ports, the testing discipline.
  - [docs/glossary.md](docs/glossary.md) — the vocabulary; new user-facing concepts must be defined there before they appear in the config, reports, or code.
  - [docs/configuration.md](docs/configuration.md) — every config field; document schema changes here.
  - [docs/github-flow.md](docs/github-flow.md) — what whistle does on GitHub and in Lassie; document behavior changes here.
- whistle uses only Lassie's public HTTP API. Anything Lassie does not offer is a separate, agreed Lassie change.
- Work on one agreed task at a time. Implement, test, explain, and stop for review before starting the next task.
- Keep each change limited to the current task. Do not add speculative features or unrelated refactors.
- Doc changes accompany the code they describe: a behavior change without its doc update is an incomplete change.
