# GitHub connector

The built-in connector `type: github`. It starts runs from GitHub issues and talks to them through issue comments. It uses the user's own token. Terms are defined in the [glossary](../glossary.md); what the core does with each call is in the [flow](../flow.md).

## Configuration

```yaml
connectors:
  github-personal:
    type: github
    token_env: GITHUB_TOKEN
    allowed_users: [kasappeal]
    ignore_existing: true
    poll_interval: 60s
    repos:
      kasappeal/lassie:
        project: lassie
        workflow: ""
        assignee: kasappeal
        labels: [lassie]
```

| Field | Default | Meaning |
|---|---|---|
| `token_env` | `GITHUB_TOKEN` | Name of the environment variable that holds the GitHub token. The token itself is never written in the file. It needs read/write access to issues on every watched repo. |
| `allowed_users` | the token owner | GitHub logins that may start runs in unfiltered repos and send command comments. |
| `ignore_existing` | `true` | On the connector's first start, baseline the issues that already match instead of starting runs for them. `false` starts runs for them. |
| `poll_interval` | `60s` | Time between polls of each watched repo. A longer `X-Poll-Interval` from GitHub wins. |
| `repos` | — (required, at least one) | Watched repos, keyed by `owner/name`. |
| `repos.<repo>.project` | — (required) | The Lassie project the repo maps to. |
| `repos.<repo>.workflow` | empty | Workflow to preselect. Empty: the coordinator triages. |
| `repos.<repo>.assignee` | empty | Filter: the issue must be assigned to this GitHub login. |
| `repos.<repo>.labels` | empty | Filter: the issue must have **all** these labels. |

With no `assignee` and no `labels`, an issue matches only when an allowed user opened it.

The thread ID is `<owner>/<repo>#<number>`.

## Detecting matching issues

Every `poll_interval`, for each watched repo:

```text
GET /repos/{owner}/{repo}/issues?state=open&assignee=<assignee>&labels=<l1,l2>&per_page=100
If-None-Match: <etag from the last poll>
```

- `assignee` and `labels` are sent only when set. GitHub's `labels` parameter already means "all of these".
- A `304 Not Modified` means nothing changed; it does not count against the rate limit.
- Items with a `pull_request` field are pull requests and are skipped.
- With no filter, issues whose author is not an allowed user are skipped.

Each matching issue that is not baselined is sent to `core.createRun` (an issue that already has a run gets `exists` and nothing happens). The input is:

```text
<issue title>

<issue body>

GitHub issue: <owner>/<repo>#<number> (<issue URL>)
```

On `busy`, the issue is tried again on the next poll.

**Baseline.** On the connector's first start with `ignore_existing: true`, every matching issue is baselined instead of sent to `core.createRun`. A baselined issue that no longer appears in the matching list loses its baseline mark, so it starts a run the next time it matches (for example, after being unassigned and assigned again).

**Pull requests.** Linking the pull request to the issue is the workflow's job: its PR step (a `command` step running `gh pr create`, for example) writes `Closes <owner>/<repo>#<number>` in the PR body. whistle never pushes or opens pull requests. Lassie names the run branch `lassie/<run-id>`; the connector cannot choose it.

## Command comments

Every `poll_interval`, for each watched repo:

```text
GET /repos/{owner}/{repo}/issues/comments?since=<last poll time>&sort=updated&direction=asc
```

A comment is a command comment when all of these are true:

- its author is an allowed user,
- its body starts with `/lassie`,
- it has no marker,
- the connector has not handled it before (edits of an already handled comment are ignored).

The text after `/lassie` is sent to `core.addMessage`. On `delivered` or `held`, the connector adds a 👀 reaction to the comment. On `no_run`, the comment is ignored.

On the connector's first start, comments older than the start are not read.

## Updates

The connector shows six updates, each as a new issue comment ending with the marker `<!-- lassie-whistle -->`, which is how the connector skips its own comments (they are posted with the user's token, so they look like the user's). It ignores every other update.

| Update | Comment |
|---|---|
| `created` | Run `<short id>` started (`<slug>`). How to talk to it: `/lassie <text>`. |
| `needs_user` | The question, and how to answer: `/lassie <answer>`. |
| `recovered` | The run was interrupted and waits; `/lassie <text>` resumes it. |
| `succeeded` | Each step's summary. |
| `failed` | The error. |
| `cancelled` | The run was cancelled. |
