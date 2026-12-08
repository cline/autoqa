# autoqa-slack

AutoQA is a Slack bot that runs end-to-end QA tests on demand. Mention `@AutoQA` in a Slack channel or thread to start a session, describe what you want tested, and let the agent inspect GitHub, launch Windows or Linux test VMs through [Qwanban's `control-tower`](https://github.com/dominiccooney/qwanban.git), watch those jobs, fetch their artifacts, and share screenshots, flipbooks, or findings back in the thread.

## How it works

Each Slack thread gets its own isolated session backed by a worker thread and a persistent append-only journal.

- **Conversation and planning:** Mentioning `@AutoQA` starts a session for that thread; later replies in the same thread continue it without another mention. Mention `@AutoQA bye` to stop the session, drop its watches, and delete its stored state (AutoQA reacts with `:wave:`).
- **Job execution:** The agent submits Windows Server 2025 or Debian Linux X11 jobs to `control-tower`. A single centralized `ControlTowerWatcher` in the main process polls `GET /api/jobs` (every 30 seconds while any job is watched), deduplicates shared watches across threads, and wakes a hibernated session only when a watched job's status changes.
- **Artifacts and GitHub context:** The agent can run read-only GitHub GraphQL queries (when `GITHUB_TOKEN` is set), download and inspect job artifact archives inside the session's scratch root, and upload selected files back to Slack.
- **Opt-in holds:** When a teammate appears mid-thought, the agent can call `hold` (default 60 seconds, 5–300 seconds allowed) to wait for follow-up messages. Any new Slack message in the thread cancels the timer immediately. The agent may hold silently once, then ask a visible question and hold once more; it cannot keep holding without another human message. Hold deadlines are not restored across process restarts.

## Setup and running

Requires Node 24+ and a reachable `control-tower` operator listener (local or forwarded with `ssh -L`).

```sh
npm ci
npm run build
npm start
```

For local development with auto-rebuild and `.env.dev`:

```sh
npm run dev
```

### Environment variables

| Variable | Required | Default | Meaning |
| --- | --- | --- | --- |
| `SLACK_BOT_TOKEN` | yes | — | Slack bot OAuth token (`xoxb-...`) |
| `SLACK_APP_TOKEN` | yes | — | Slack app-level token for Socket Mode (`xapp-...`) |
| `CLINE_API_KEY` | unless configured in Cline settings | — | API key for the `cline` provider |
| `GITHUB_TOKEN` | no | — | Token for read-only GitHub GraphQL queries |
| `CONTROL_TOWER_BASE_URL` | no | `http://127.0.0.1:18091` | Base URL for `control-tower` |
| `SLACK_OPERATOR_CHANNEL` | no | — | Slack channel ID for operator error alerts (stderr only if unset) |
| `AUTOQA_MODEL_ID` | no | `anthropic/claude-opus-5.5` | Model ID for the Slack agent |
| `AUTOQA_STATE_DIR` | no | `~/.local/share/autoqa-slack` | Root directory for session journals and artifacts |
| `AUTOQA_MAX_LIVE_WORKERS` | no | `6` | Maximum concurrent live session worker threads |
| `AUTOQA_MAX_STORED_SESSIONS` | no | `50` | Maximum stored sessions retained on disk |
| `AUTOQA_IDLE_HIBERNATE_MS` | no | `600000` (10 min) | Idle time before a live worker hibernates |
| `AUTOQA_SESSION_TTL_MS` | no | `86400000` (24 hr) | Idle expiry for stored sessions (paused while jobs are watched) |

## Session storage and recovery

AutoQA stores each thread's journal and fetched artifacts under `<AUTOQA_STATE_DIR>/sessions/<channel>-<thread>/`. Mount `AUTOQA_STATE_DIR` on a persistent volume when running in a container, and run only one bot process against a given state directory. Because journals contain Slack conversation text and tool results, restrict filesystem access and include the directory in your data-retention policy.

On startup, AutoQA rehydrates persisted sessions and their centralized job watches without spawning a worker for every thread; a new Slack message or job status change wakes the worker on demand. `SIGINT` and `SIGTERM` shut down cleanly while preserving state.

Reliability boundaries to keep in mind:

- **Journal integrity:** Writes are serialized in the main process, and a truncated trailing record is stripped during recovery before new appends.
- **At-least-once inputs:** Accepted inputs stay pending until their turn commits, so a crash mid-turn may replay the input. External side effects such as job submission are not exactly-once; check `control-tower` before retrying an interrupted request.
- **Slack delivery:** Outbound Slack messages are not journaled. A crash after a turn commits but before Slack receives the reply can leave a reply in saved history that never appeared in the thread.
- **Artifact downloads:** Completed artifact paths are restored across restarts; in-flight downloads stop with their worker and must be fetched again.
- **Legacy snapshots:** Old `.session-state.json` snapshots can be imported without deleting the source, but because earlier releases stored them in temporary directories without Slack routing metadata, they require their original channel and thread metadata to resume. Older releases cannot read the current journal format, so keep a backup before rolling back.

## Tests

```sh
npm ci
npm test
npm run typecheck
```

## Related

- [Qwanban (`control-tower`)](https://github.com/dominiccooney/qwanban.git) — VM orchestration and computer-use backend
- Earlier QA case-catalog and prerequisite-planner prototype (on the companion branch of this repository)
