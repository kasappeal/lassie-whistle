# Glossary

The vocabulary of lassie-whistle. New user-facing concepts are defined here before they appear in the config, the comments whistle writes, or the code. Lassie terms (run, project, workflow, coordinator, answer, message, event stream) keep the meaning they have in [Lassie's glossary](https://github.com/kasappeal/lassie/blob/main/docs/glossary.md).

**whistle** — this service. It watches GitHub issues, starts Lassie runs for them, and reports back on the issue. It only talks to Lassie through Lassie's public HTTP API; Lassie knows nothing about whistle or GitHub.

**Watched repo** — a GitHub repository listed under `github.repos` in the [configuration](configuration.md), mapped to exactly one Lassie project. whistle ignores every repository that is not listed.

**Filter** — the per-repo conditions an issue must meet to start a run: `assignee` (one GitHub login) and `labels` (the issue must have all of them). Either, both, or none can be set. With no filter, an issue matches only when an allowed user opened it.

**Allowed user** — a GitHub login listed in `github.allowed_users` (default: the token owner). Only allowed users can start a run through an unfiltered repo or talk to a run with a command comment. Everyone else is ignored.

**Matching issue** — an open issue (not a pull request) in a watched repo that passes the repo's filter.

**Link** — whistle's record that an issue belongs to a Lassie run. An issue has at most one link. While the linked run exists in Lassie, the issue never starts another run; when there is no link, or the linked run was deleted, a matching issue starts a new run.

**Baseline** — on its very first start, whistle records the issues that already match and does not start runs for them (unless `github.ignore_existing` is `false`). A baselined issue starts a run only after it stops matching and matches again (for example, it is unassigned and assigned again).

**Command comment** — an issue comment whose body starts with `/lassie`, written by an allowed user on a linked issue. The text after `/lassie` goes to the linked run: as an **answer** when the run is `waiting_for_user`, as a **message** otherwise. Every other comment is ignored.

**Report** — a comment whistle writes on the issue: when the run starts, when it needs the user, and when it settles. Each report is a new comment.

**Marker** — the hidden HTML comment `<!-- lassie-whistle -->` at the end of every report. whistle posts with the user's own token, so its reports look like the user's comments; the marker is how whistle recognizes and skips its own comments.

**Event cursor** — the sequence number of the last Lassie event whistle has handled. whistle resumes the Lassie event stream from it (`Last-Event-ID`), so events that happened while whistle was down are not lost.
