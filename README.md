# autoqa-slack

This is a Slack bot which connects Slack and AutoQA.

## Session storage

AutoQA stores session journals and fetched artifacts under
`~/.local/share/autoqa-slack/sessions/<channel>-<thread>/`. Set
`AUTOQA_STATE_DIR` to use a different root, including a persistent volume when
running in a container. Run only one bot process against a state directory.
Journals contain Slack conversation text and tool results; restrict access and
include the directory in your data-retention policy.

On startup, AutoQA restores session history and centralized job watches without
starting a worker for every thread. A new Slack message or job update wakes the
session. `SIGINT` and `SIGTERM` preserve state; mentioning `@AutoQA bye` stops
that session, removes its watches, and deletes its state. A later mention starts
a fresh conversation. Inactive sessions still expire according to
`AUTOQA_SESSION_TTL_MS` (default 24 hours); watched jobs prevent that expiry.

The opt-in `hold` tool waits 60 seconds by default (5–300 seconds allowed).
New human input cancels the timer immediately. AutoQA may hold silently once,
then ask a visible question and hold once more; it cannot keep holding without
another human message. Clear, complete requests do not need a hold. Hold
deadlines are intentionally not restored after a process restart.

Journal writes are serialized in the main process. An incomplete final record
is removed during recovery before further appends. Accepted inputs remain
pending until their transcript is committed, so an interrupted turn may run
again. External side effects, such as job submission, are not exactly-once;
check job state before retrying an interrupted request. Slack delivery itself
is not journaled: a crash after a turn commits but before its reply reaches
Slack can leave a reply in the saved history that the thread did not receive.
In-flight artifact downloads stop with their worker and may need to be fetched
again after restart; completed artifact paths are restored.

Legacy `.session-state.json` snapshots can be imported without deleting the
source. The old release used temporary directories without persisted Slack
routing metadata, so those sessions cannot be discovered and routed
automatically. Existing snapshots need their original channel/thread metadata
to resume. Older releases do not read the journal format; retain a backup
before rolling back.

## Configuration

The bot is configured with environment variables.

| Variable | Default | Required | Purpose |
| --- | --- | --- | --- |
| `SLACK_BOT_TOKEN` | — | required | Slack bot token for the app. |
| `SLACK_APP_TOKEN` | — | required | Slack app-level token used with socket mode. |
| `SLACK_OPERATOR_CHANNEL` | — | optional | Channel for operator alerts; without it alerts are only written to stderr. |
| `AUTOQA_STATE_DIR` | `~/.local/share/autoqa-slack` | optional | Root for session journals, watches, and fetched artifacts. |
| `CONTROL_TOWER_BASE_URL` | `http://127.0.0.1:18091` | optional | Base URL of the Control Tower operator API; must be a loopback address. |
| `AUTOQA_MODEL_ID` | `anthropic/claude-opus-5.5` | optional | Model id used by the agent. |
| `AUTOQA_MAX_LIVE_WORKERS` | `6` | optional | Maximum concurrently live worker sessions. |
| `AUTOQA_MAX_STORED_SESSIONS` | `50` | optional | Maximum sessions kept in state. |
| `AUTOQA_IDLE_HIBERNATE_MS` | `600000` (10 min) | optional | Idle time before a session hibernates. |
| `AUTOQA_SESSION_TTL_MS` | `86400000` (24 h) | optional | How long an inactive session stays alive before expiring. |
| `GITHUB_TOKEN` | — | optional | Token for the read-only `github_graphql` tool. |
| `CLINE_API_KEY` | — | optional | API key for the Cline provider, used when not resolved from provider settings. |

## Control Tower

Control Tower ([cline/qwanban](https://github.com/cline/qwanban), `control-tower` dir) provides
Hyper-V hosts for agentic workers. AutoQA talks to its unauthenticated operator API, which only
answers on loopback addresses: `CONTROL_TOWER_BASE_URL` (default `http://127.0.0.1:18091`) must
resolve to `127.0.0.0/8`, `::1`, or `localhost`. The listener runs on the controller host, so it is
normally reached directly there or through an `ssh -L` tunnel.

Endpoints used: `GET /api/jobs`, `POST /api/jobs`, `POST /api/jobs/{id}/cancel`, and
`GET /api/jobs/{id}/artifact`.

A single `ControlTowerWatcher` in the main process polls `GET /api/jobs` every 30 seconds on behalf
of all sessions, deduplicating shared job watches and waking hibernated sessions only when a job's
status changes. Jobs run in two configurations: `linux` (`assets/linux-setup-script.sh`) and
`windows` (`assets/windows-setup-script.ps1`). Verdicts map to `passed` (completed), `failed` (the
test reported failure), `cancelled`, `lost` (infrastructure: the VM disappeared), and `timed_out`
(infrastructure: exceeded the job time limit); a job whose phase is `blocked` needs an operator to
fix the error and retry.

## Agent tools

- `submit_qa_job` — start a QA run on a fresh `linux` or `windows` VM and automatically watch it.
- `list_qa_jobs` — list active jobs, or one job by id.
- `cancel_qa_job` — cancel a job submitted by this bot (source `autoqa`); other sources are refused.
- `watch_qa_job` / `unwatch_qa_job` — start or stop receiving updates for a job.
- `artifacts_fetch`, `artifacts_list`, `artifact_upload` — fetch (up to a 250 MB extract cap),
  list, and upload a completed job's artifacts.
- `github_graphql` — read-only GitHub GraphQL queries.
- `hold` — opt-in wait timer (see above).

## Development

Requires Node 24. Install dependencies with `npm ci`, then:

```sh
npm run dev      # watch mode with an inspect server; loads .env.dev
npm run build    # compile TypeScript to dist/
npm start        # run the compiled bot (dist/index.js)
npm test         # run the unit tests
```

`npm test` extracts zstd artifact archives with `tar --zstd`, so the system `zstd` binary must be
on `PATH`.

See also:

- [Qwanban](https://github.com/cline/qwanban), specifically `control-tower`
- [AutoQA](https://github.com/cline/autoqa.git), a set of test cases
