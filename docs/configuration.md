# Configuration

One YAML file: `~/.config/lassie/whistle/config.yaml` (`$XDG_CONFIG_HOME/lassie/whistle/config.yaml` when `XDG_CONFIG_HOME` is set). Terms are defined in the [glossary](glossary.md).

```yaml
lassie:
  url: http://localhost:8765

connectors:
  github-personal:
    type: github
    # the rest is the connector's own config, see docs/connectors/github.md
    token_env: GITHUB_TOKEN
    repos:
      kasappeal/lassie:
        project: lassie
        labels: [lassie]
```

## `lassie`

| Field | Default | Meaning |
|---|---|---|
| `url` | `http://localhost:8765` | Base URL of the Lassie HTTP API. |

## `connectors`

A map of connectors, keyed by a name you choose (`github-personal`, `github-bot`, ...). The name identifies the connector's links and state, so renaming it is like removing the connector and adding a new one. At least one connector is required.

| Field | Meaning |
|---|---|
| `type` | Required. A built-in connector (`github`), an npm package installed in the config directory, or an absolute path to a JavaScript file. See [loading](connector-api.md#loading). |
| any other field | The connector's own config, passed to it as is. Built-in connectors: [GitHub](connectors/github.md). |

## State

whistle keeps its state (links, held replies, the event cursor, and each connector's store) in SQLite at `~/.local/share/lassie/whistle/whistle.db` (`$XDG_DATA_HOME/lassie/whistle/whistle.db` when set). Deleting it is like a first start.
