# Connector API

How to write a connector: the code that connects one platform (GitHub, Slack, Linear, ...) to the whistle core. Terms are defined in the [glossary](glossary.md); what the core does with your calls is in the [flow](flow.md).

A connector runs **inside the whistle process with full trust**: it gets the user's tokens and can start agents on their machine. Installing a connector means trusting its code.

## What a connector does

- **Detects** work and replies on its platform, in its own loop: polling, a streaming connection, Socket Mode — its choice.
- **Decides** what counts: filters, allowed users, the command form (`/lassie`, `@bot`, ...), and skipping its own messages.
- **Calls the core**: `trigger` to start a run for a thread, `reply` to send text to a thread's run.
- **Posts reports** the core gives it, formatted for its platform.
- **Keeps its own state** (cursors, ETags, handled message IDs) in the store the core gives it.

The core owns everything else: links between threads and runs, the Lassie API, the event stream, and choosing between answer and message.

## The interface

A connector is an npm package (or a local file) whose default export is a `CreateConnector` function. The types come from the `lassie-whistle` package (`import type`, so it is only a dev/peer dependency).

```ts
export type CreateConnector = (ctx: ConnectorContext) => Connector | Promise<Connector>;

export interface ConnectorContext {
  name: string;        // the connector's key in the config, e.g. "github-personal"
  config: unknown;     // the connector's own config block; the connector validates it
  core: Core;
  store: Store;        // persistent, private to this connector
  log: Logger;
  firstStart: boolean; // true the first time this connector runs (no state yet)
}

export interface Connector {
  run(signal: AbortSignal): Promise<void>;             // detect until aborted
  post(thread: string, report: Report): Promise<void>; // show a report in the thread
}

export interface Core {
  trigger(t: Trigger): Promise<"started" | "linked" | "busy">;
  reply(r: Reply): Promise<"delivered" | "held" | "not_linked">;
}

export interface Trigger {
  thread: string;      // stable ID, unique within this connector, e.g. "kasappeal/lassie#12"
  project: string;     // Lassie project
  workflow?: string;   // omitted: the coordinator triages
  title: string;
  input: string;       // the task text for Lassie
}

export interface Reply {
  thread: string;
  text: string;
}

export type Report =
  | { kind: "started"; run: RunInfo }
  | { kind: "needs_user"; run: RunInfo; question: string }
  | { kind: "recovered"; run: RunInfo }
  | { kind: "succeeded"; run: RunInfo; steps: { id: string; summary: string }[] }
  | { kind: "failed"; run: RunInfo; error: string }
  | { kind: "cancelled"; run: RunInfo };

export interface RunInfo {
  id: string;
  shortId: string;
  title: string;
  slug: string;
}

export interface Store {
  get<T>(key: string): T | undefined;
  set(key: string, value: unknown): void; // value must be JSON-serializable
  delete(key: string): void;
}

export interface Logger {
  info(msg: string, data?: object): void;
  error(msg: string, data?: object): void;
}
```

Rules:

- `run` returns when `signal` is aborted. If it throws, the core logs the error and calls `run` again after a delay.
- A thread ID must stay the same for the life of the thread. The core links `<connector name>` + `<thread>`, so two connectors can use the same thread IDs.
- Errors thrown by `post` are logged by the core; the report is not retried.

## Loading

In the [configuration](configuration.md), each connector has a `type`:

- a built-in name (`github`), or
- an npm package name, resolved from the config directory (`~/.config/lassie/whistle/`). Install it there with `npm install <package>`, or
- an absolute path to a JavaScript file, for developing a connector locally.

Published connectors must ship JavaScript: Node does not run TypeScript from `node_modules`.

## Example

```ts
import type { CreateConnector } from "lassie-whistle";
import { setTimeout as sleep } from "node:timers/promises";

const create: CreateConnector = ({ config, core, log }) => ({
  async run(signal) {
    while (!signal.aborted) {
      // poll the platform, then:
      // await core.trigger({ thread, project, title, input });
      // await core.reply({ thread, text });
      await sleep(60_000, undefined, { signal }).catch(() => {});
    }
  },
  async post(thread, report) {
    log.info("report", { thread, kind: report.kind });
  },
});

export default create;
```

The API is versioned with whistle's major version.
