# Configuration

One YAML file: `~/.config/lassie/whistle/config.yaml` (`$XDG_CONFIG_HOME/lassie/whistle/config.yaml` when `XDG_CONFIG_HOME` is set). Terms are defined in the [glossary](glossary.md).

```yaml
lassie:
  url: http://localhost:8765

github:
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

## `lassie`

| Field | Default | Meaning |
|---|---|---|
| `url` | `http://localhost:8765` | Base URL of the Lassie HTTP API. |

## `github`

| Field | Default | Meaning |
|---|---|---|
| `token_env` | `GITHUB_TOKEN` | Name of the environment variable that holds the GitHub token. The token itself is never written in the file. whistle reads issues and comments and writes comments and reactions with it, so it needs read/write access to issues on every watched repo. |
| `allowed_users` | the token owner | GitHub logins that may start runs in unfiltered repos and send command comments. |
| `ignore_existing` | `true` | On the very first start, baseline the issues that already match instead of starting runs for them. Set to `false` to start runs for them. |
| `poll_interval` | `60s` | Time between polls of each watched repo. A longer `X-Poll-Interval` from GitHub wins. |
| `repos` | — (required, at least one) | Watched repos, keyed by `owner/name`. |

## `github.repos.<owner/name>`

| Field | Default | Meaning |
|---|---|---|
| `project` | — (required) | The Lassie project the repo maps to. Must exist in `GET /v1/projects` at startup. |
| `workflow` | empty | Workflow to preselect. Empty: the coordinator triages. |
| `assignee` | empty | Filter: the issue must be assigned to this GitHub login. |
| `labels` | empty | Filter: the issue must have **all** these labels. |

With no `assignee` and no `labels`, an issue matches only when an allowed user opened it.

## State

whistle keeps its own state (links, the baseline, handled comments, the event cursor) in SQLite at `~/.local/share/lassie/whistle/whistle.db` (`$XDG_DATA_HOME/lassie/whistle/whistle.db` when set). Deleting it is like a first start.
