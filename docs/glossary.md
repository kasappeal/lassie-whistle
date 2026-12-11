# Glossary

The vocabulary of lassie-whistle. New user-facing concepts are defined here before they appear in the config, the updates, or the code. Lassie terms (run, project, workflow, coordinator, answer, message, event stream) keep the meaning they have in [Lassie's glossary](https://github.com/kasappeal/lassie/blob/main/docs/glossary.md).

## Core

**whistle** — this service. It starts Lassie runs from outside platforms and reports back there. It only talks to Lassie through Lassie's public HTTP API; Lassie knows nothing about whistle.

**Core** — the platform-independent part of whistle: the Lassie API, the event stream, routing updates to connectors, and choosing between answer and message. See the [flow](flow.md).

**Connector** — the code that connects one platform to the core: it detects work and messages there, calls the core, and publishes updates there. Built in (`github`) or an outside npm package. Several connectors of the same type can run side by side under different names. See the [connector API](connector-api.md).

**Thread** — the place on a platform where one piece of work is discussed: a GitHub issue, a Slack thread, a Linear issue. A connector identifies it with a stable thread ID.

**Source** — the optional field on a Lassie run that names where it came from. whistle sets it to `<connector name>:<thread>`, for example `github-personal:kasappeal/lassie#12`. Lassie filters runs by it, puts it on every event-stream message, and gives it to runs the coordinator starts from the run. The core uses it to find a thread's run (the newest one with that source) and to route events to the right connector. A thread has at most one run started by whistle.

**Update** — what the core tells a connector about one of its runs, built from one Lassie event: created, started, triaged, step started, needs the user, succeeded, failed, ... The connector decides which updates to show and how they look. The full list is in the [flow](flow.md#3-updates-tell-the-thread-what-happened).

**Event cursor** — the sequence number of the last Lassie event the core has handled. The core resumes the Lassie event stream from it (`Last-Event-ID`), so events that happened while whistle was down are not lost.

## GitHub connector

**Watched repo** — a repository listed in the GitHub connector's `repos`, mapped to one Lassie project. Every other repository is ignored.

**Filter** — the per-repo conditions an issue must meet to start a run: `assignee` (one GitHub login) and `labels` (all of them). Either, both, or none. With no filter, an issue matches only when an allowed user opened it.

**Allowed user** — a GitHub login in the connector's `allowed_users` (default: the token owner). Only allowed users can start runs through an unfiltered repo or send command comments.

**Baseline** — on the connector's first start, the issues that already match are recorded and do not start runs (unless `ignore_existing` is `false`). A baselined issue starts a run only after it stops matching and matches again.

**Command comment** — an issue comment from an allowed user whose body starts with `/lassie`. The text after it is sent to the issue's run. Every other comment is ignored.

**Marker** — the hidden HTML comment `<!-- lassie-whistle -->` at the end of every comment the connector posts. It posts with the user's own token, so the marker is how it recognizes and skips its own comments.
