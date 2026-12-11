# Flow

What the core does, the same for every platform. Terms are defined in the [glossary](glossary.md). Platform details live in each connector's doc (for example [GitHub](connectors/github.md)); how to write a connector is in the [connector API](connector-api.md).

No webhooks: connectors poll or hold a streaming connection, and the core listens to Lassie's [event stream](https://github.com/kasappeal/lassie/blob/main/docs/http-api.md#get-v1eventsstream).

## 1. Trigger: start a run

A connector calls `core.trigger(...)` with a thread ID, the Lassie project, an optional workflow, a title, and the task input. The core looks up the thread's link:

| Link | What happens | Result |
|---|---|---|
| linked to a run that still exists (`GET /v1/runs/{id}` is `200`) | nothing | `linked` |
| none, or the linked run is gone (`404`) | `POST /v1/runs`; on `201` the link is stored and a `started` report is posted | `started` |
| — | `POST /v1/runs` returned `409` (the project already has an active run) | `busy` |

On `busy`, nothing is stored; the connector decides when to try again (normally on its next poll).

## 2. Reports: tell the thread what happened

The core reads the Lassie event stream from the event cursor. For events of linked runs it builds a report and calls the connector's `post(thread, report)`. Events of runs that are not linked are ignored.

| Lassie event | Report |
|---|---|
| run created (step 1) | `started` |
| `run_needs_user` | `needs_user`, with the question (`reason` from the event payload) |
| `run_recovered` | `recovered`: the run was interrupted and waits for the user |
| `run_succeeded` | `succeeded`, with each step's `result_summary` from `GET /v1/runs/{id}` |
| `run_failed` | `failed`, with the `error` from the event payload |
| `run_cancelled` | `cancelled` |
| `run_deleted` | no report; the link is removed |

The connector decides how a report looks on its platform.

The core stores the event cursor after each handled event and reconnects with `Last-Event-ID: <cursor>`, so events from while whistle was down are reported late, not lost. On the very first start there is no cursor and only new events are received.

A failed `post` is logged and skipped; the cursor moves on, so one broken platform does not block the others.

## 3. Reply: talk to the run

A connector calls `core.reply(...)` with a thread ID and text, only for messages the connector has decided are meant for Lassie (from an allowed user, with the platform's command form). The core sends the text to the linked run:

| Run state | What happens | Result |
|---|---|---|
| no link | nothing | `not_linked` |
| `waiting_for_user` | `POST /v1/runs/{id}/answer` | `delivered` |
| `running`, `succeeded`, `failed`, `cancelled` | `POST /v1/runs/{id}/message` | `delivered` |
| `queued` | kept, sent when the run's `run_started` event arrives | `held` |

## Known gaps

- **Replies to messages are not reported.** A message reaches the coordinator, but its text reply lives in the coordinator session, not in the Lassie event ledger. The core only reports events, so a question sent to a finished run gets no answer in the thread. Fixing this needs Lassie to record the coordinator's replies as events.
- **Crash between run creation and link.** If whistle stops after Lassie created the run but before the link is stored, the next trigger for that thread starts a second run.
