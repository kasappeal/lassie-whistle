# Glossary

The vocabulary of lassie-whistle. New user-facing concepts are defined here before they appear in the config, the reports, or the code. Lassie terms (run, project, workflow, coordinator, answer, message, event stream) keep the meaning they have in [Lassie's glossary](https://github.com/kasappeal/lassie/blob/main/docs/glossary.md).

## Core

**whistle** — this service. It starts Lassie runs from outside platforms and reports back there. It only talks to Lassie through Lassie's public HTTP API; Lassie knows nothing about whistle.

**Core** — the platform-independent part of whistle: links, the Lassie API, the event stream, reports, and choosing between answer and message. See the [flow](flow.md).

**Connector** — the code that connects one platform to the core: it detects work and replies there, calls the core, and posts reports there. Built in (`github`) or an outside npm package. Several connectors of the same type can run side by side under different names. See the [connector API](connector-api.md).

**Thread** — the place on a platform where one piece of work is discussed: a GitHub issue, a Slack thread, a Linear issue. A connector identifies it with a stable thread ID.

**Trigger** — a connector's request to start a run for a thread.

**Reply** — text from a thread that a connector has decided is meant for the thread's run. The core sends it as an answer when the run is `waiting_for_user`, as a message otherwise.

**Link** — the core's record that a thread belongs to a Lassie run. A thread has at most one link. While the linked run exists in Lassie, a trigger for the thread does nothing; when there is no link, or the linked run was deleted, a trigger starts a new run.

**Report** — what the core tells a thread about its run: started, needs the user, recovered, succeeded, failed, cancelled. The connector decides how it looks.

**Event cursor** — the sequence number of the last Lassie event the core has handled. The core resumes the Lassie event stream from it (`Last-Event-ID`), so events that happened while whistle was down are not lost.

## GitHub connector

**Watched repo** — a repository listed in the GitHub connector's `repos`, mapped to one Lassie project. Every other repository is ignored.

**Filter** — the per-repo conditions an issue must meet to trigger: `assignee` (one GitHub login) and `labels` (all of them). Either, both, or none. With no filter, an issue matches only when an allowed user opened it.

**Allowed user** — a GitHub login in the connector's `allowed_users` (default: the token owner). Only allowed users can trigger through an unfiltered repo or send command comments.

**Baseline** — on the connector's first start, the issues that already match are recorded and do not trigger (unless `ignore_existing` is `false`). A baselined issue triggers only after it stops matching and matches again.

**Command comment** — an issue comment from an allowed user whose body starts with `/lassie`. The text after it becomes a reply. Every other comment is ignored.

**Marker** — the hidden HTML comment `<!-- lassie-whistle -->` at the end of every comment the connector posts. It posts with the user's own token, so the marker is how it recognizes and skips its own comments.
