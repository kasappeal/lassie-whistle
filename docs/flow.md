# Flow

What the core does, the same for every platform. Terms are defined in the [glossary](glossary.md). Platform details live in each connector's doc (for example [GitHub](connectors/github.md)); how to write a connector is in the [connector API](connector-api.md).

No webhooks: connectors poll or hold a streaming connection, and the core listens to Lassie's [event stream](https://github.com/kasappeal/lassie/blob/main/docs/http-api.md#get-v1eventsstream).

## Source: which thread a run belongs to

Every run the core creates gets a source: `<connector name>:<thread>`, for example `github-personal:kasappeal/lassie#12`. Lassie stores it with the run and:

- filters runs by it: `GET /v1/runs?source=<source>` (newest first),
- puts it on every event-stream message of the run,
- gives it to runs the coordinator starts inside the run's session (`lassie run`), so follow-up runs report to the same thread.

So the link between a thread and its run lives in Lassie. The thread's run is the newest run with its source. whistle's own state is only held messages, the event cursor, and the connector stores.

## 1. `createRun`: start a run

A connector calls `core.createRun(...)` with a thread ID, the Lassie project, an optional workflow, a title, and the task input. The core looks up `GET /v1/runs?source=<source>`:

| Runs with this source | What happens | Result |
|---|---|---|
| at least one | nothing | `exists` |
| none | `POST /v1/runs` with the source returns `201` | `started` |
| none | `POST /v1/runs` returns `409` (the project already has an active run) | `busy` |

One run per thread: while a run with the thread's source exists in Lassie, in any state, no new run starts. A deleted run no longer counts. There is no way to start a second run for a thread yet.

On `busy`, nothing is stored and nothing is queued; the connector tries again on its next poll.

## 2. `addMessage`: talk to the run

A connector calls `core.addMessage(...)` with a thread ID and text, only for messages the connector has decided are meant for Lassie (from an allowed user, with the platform's command form). The text is sent as is; if the connector wants the author known, it puts it in the text (for example `@kasappeal: ...`). The core sends it to the thread's newest run:

| Run state | What happens | Result |
|---|---|---|
| no run with this source | nothing | `no_run` |
| `waiting_for_user` | `POST /v1/runs/{id}/answer` | `delivered` |
| `running`, `succeeded`, `failed`, `cancelled` | `POST /v1/runs/{id}/message` | `delivered` |
| `queued` | held, sent when the run's `run_started` event arrives | `held` |

## 3. Updates: tell the thread what happened

whistle keeps one connection to the Lassie event stream. For each event, the core takes the connector name from the event's source (the part before the first `:`) and the thread (the rest). Events with no source, or with an unknown connector name, are dropped. That is how each connector gets only its own runs.

The core turns each event into an update and calls the connector's `publish(thread, update)` for every one. Each update carries `run: { id, shortId, title, slug }`, plus:

| Lassie event | Update | Extra fields |
|---|---|---|
| `run_created` | `created` | — |
| `run_started` | `started` | — |
| `workflow_selected` | `triaged` | `workflow`, `title`, `slug` |
| `workflow_replaced` | `workflow_replaced` | `workflow` |
| `step_started` | `step_started` | `step` |
| `step_reported` | `step_reported` | `step`, `status`, `summary` |
| `step_rewound` | `step_rewound` | `from` (`from_step`), `to` (`to_step`), `attempt` |
| `run_needs_user` | `needs_user` | `question` (`reason`) |
| `user_answered` | `answered` | `text` (`answer`) |
| `user_messaged` | `messaged` | `text` (`message`) |
| `run_recovered` | `recovered` | — |
| `run_succeeded` | `succeeded` | `steps`: each step's `id` and `summary` (`result_summary` from `GET /v1/runs/{id}`) |
| `run_failed` | `failed` | `error` |
| `run_cancelled` | `cancelled` | — |
| `run_deleted` | `deleted` | — (the run is gone, so `title` and `slug` are empty) |

Names in parentheses are the Lassie payload fields when they differ. Lassie's internal events (agent spawns, execution details) are not published. Lassie does not emit `workflow_replaced` yet.

The connector decides which updates to show and how they look, and ignores the rest.

The core stores the event cursor after each handled event and reconnects with `Last-Event-ID: <cursor>`, so events from while whistle was down are published late, not lost. On the very first start there is no cursor and only new events are received.

A failed `publish` is logged and skipped, not retried; the cursor moves on, so one broken platform does not block the others.

## Known gaps

- **Replies to messages are not reported.** A message reaches the coordinator, but its text reply lives in the coordinator session, not in the Lassie event ledger. The core only publishes events, so a question sent to a finished run gets no answer in the thread. Fixing this needs Lassie to record the coordinator's replies as events.
