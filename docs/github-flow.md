# GitHub flow

What whistle does with a GitHub issue, from the moment it matches until the run settles. Terms are defined in the [glossary](glossary.md); fields in [configuration](configuration.md).

No webhooks: whistle polls GitHub and listens to Lassie's [event stream](https://github.com/kasappeal/lassie/blob/main/docs/http-api.md#get-v1eventsstream). It posts with the user's own token.

## 1. Detecting matching issues

Every `poll_interval`, for each watched repo:

```text
GET /repos/{owner}/{repo}/issues?state=open&assignee=<assignee>&labels=<l1,l2>&per_page=100
If-None-Match: <etag from the last poll>
```

- `assignee` and `labels` are sent only when set. GitHub's `labels` parameter already means "all of these".
- A `304 Not Modified` means nothing changed; it does not count against the rate limit.
- Items with a `pull_request` field are pull requests and are skipped.
- With no filter, issues whose author is not an allowed user are skipped.

For each matching issue:

| whistle state for the issue | What happens |
|---|---|
| baselined | nothing |
| linked to a run that still exists | nothing |
| no link, or the linked run was deleted | start a run (step 2) |

An issue that was baselined and no longer appears in the matching list loses its baseline mark, so it starts a run the next time it matches.

On the very first start (no state yet) with `ignore_existing: true`, every matching issue is baselined instead of started.

## 2. Starting the run

```text
POST /v1/runs
{"project": "<repo's project>", "workflow": "<repo's workflow>", "title": "<issue title>", "input": "<see below>"}
```

The input:

```text
<issue title>

<issue body>

GitHub issue: <owner>/<repo>#<number> (<issue URL>)
```

- `201`: whistle stores the link and posts the start report.
- `409` (the project already has an active run): nothing is stored; the issue is tried again on the next poll.
- Any other error is logged; the issue is tried again on the next poll.

Linking the pull request to the issue is the workflow's job: its PR step (a `command` step running `gh pr create`, for example) writes `Closes <owner>/<repo>#<number>` in the PR body. whistle never pushes or opens pull requests.

## 3. Reports

Each report is a new issue comment ending with the marker `<!-- lassie-whistle -->`. They are driven by the Lassie event stream; events of runs that are not linked are ignored.

| Lassie event | Report |
|---|---|
| run created (step 2) | Run `<short id>` started (`<slug>`). How to talk to it: `/lassie <text>`. |
| `run_needs_user` | The question (`reason` from the event payload), and how to answer: `/lassie <answer>`. |
| `run_recovered` | The run was interrupted and waits for the user; `/lassie <text>` resumes it. |
| `run_succeeded` | The `result_summary` of each step, from `GET /v1/runs/{id}`. |
| `run_failed` | The `error` from the event payload. |
| `run_cancelled` | The run was cancelled. |
| `run_deleted` | No report. The link is removed, so the issue can start a new run. |

whistle stores the event cursor after handling each event and reconnects with `Last-Event-ID: <cursor>`, so events from while it was down are reported late, not lost. On the very first start there is no cursor and only new events are received.

## 4. Command comments

Every `poll_interval`, for each watched repo:

```text
GET /repos/{owner}/{repo}/issues/comments?since=<last poll time>&sort=updated&direction=asc
```

A comment is a command comment when all of these are true:

- it is on a linked issue,
- its author is an allowed user,
- its body starts with `/lassie`,
- it has no marker,
- whistle has not handled it before (edits of an already handled comment are ignored).

The text after `/lassie` goes to the linked run:

| Run state | Call |
|---|---|
| `waiting_for_user` | `POST /v1/runs/{id}/answer` |
| `running`, `succeeded`, `failed`, `cancelled` | `POST /v1/runs/{id}/message` |
| `queued` | kept, sent on a later poll once the run has started |

When delivered, whistle adds a 👀 reaction to the comment.

On the very first start, comments older than the start are not read.

## Known gaps

- **Replies to messages are not reported.** A `message` reaches the coordinator, but its text reply lives in the coordinator session, not in the Lassie event ledger. whistle only reports events, so a question asked with `/lassie` on a finished run gets no answer on GitHub. Fixing this needs Lassie to record the coordinator's replies as events.
- **Branch names.** Lassie names the run branch `lassie/<run-id>`; whistle cannot choose it. `Closes #N` in the PR is what links the PR to the issue.
- **Crash between run creation and link.** If whistle stops after Lassie created the run but before the link is stored, the next poll starts a second run for the issue.
