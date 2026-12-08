# AutoQA (Case Catalog & Planner Prototype)

> **Status:** Unfinished prototype. The active AutoQA product is the Slack bot on the `autoqa-slack` branch (soon to become `main`). This branch holds an earlier, partially built design for heuristic test selection and agent-driven crawling.

## The concept (and what is actually built)

The goal behind this branch is to run targeted, agent-executed QA in response to changes such as pull requests, without running every test on every change. The design has three parts:

1. **Tests (`cases/`):** Small, nameable QA cases grouped by surface and theme (`cli`, `desktop`, `ide`), each with explicit steps, `expect` assertions, and a title that completes "*X* is broken when …".
2. **Metadata (`cases/**/prerequisites.yaml`, `touches`, `scores.yaml`):** Per-case metadata describing target surfaces, platforms, build kinds (`release`, `nightly`, `dev`), prerequisite graphs (`requires`, `invalidates`), source-path prefixes (`touches`), related issues/PRs (`refs`), rough duration (`minutes`), and external priority weights (`scores.yaml`).
3. **A planning and execution engine (not built):** A system that watches events such as PRs, merges, or staleness, computes heuristic scores in `scores.yaml` from `touches` and run history, schedules hosts, and drives end-to-end execution automatically.

**What exists today:** Parts 1 and 2 are checked in as YAML catalogs plus a local prerequisite-tracking helper (`src/`, `.cline/plugins/autoqa/`, and `.cline/skills/crawl/`). Part 3 does not exist. `scores.yaml` is hand-edited, `touches` is validated by the schema but unread by any code in this repo, and no PR trigger, churn scorer, staleness scorer, or automated execution engine has been implemented. Running a crawl today requires manually invoking `/crawl` in an interactive Cline session on a host configured with `qbt`.

## Layout

| Path | What |
| --- | --- |
| `cases/prerequisites.yaml` | Surfaces (`desktop`, `vscode`, `jetbrains`, `cli`) and global prerequisites with `check`/`establish`/`teardown` notes and groups such as `ready`. |
| `cases/<dir>/prerequisites.yaml` | Directory-scoped prerequisites (for example, GUI-only prerequisites under `cases/ide/`). |
| `cases/<dir>/*.yaml` | QA test cases grouped by theme. |
| `scores.yaml` | Hand-maintained extra weights per case (intended output of future churn/staleness/request producers; read-only during a crawl). |
| `src/` | Zod schemas (`schema.ts`), loader and cross-reference validator (`load.ts`, `validate.ts`), prerequisite/weight ranker (`plan.ts`), and local run-directory state machine (`run.ts`). |
| `.cline/plugins/autoqa/` | Thin Cline plugin wrapping `src/` (`autoqa_run_start`, `autoqa_next`, `autoqa_prereq_info`, `autoqa_prereq_set`, `autoqa_case_start`, `autoqa_record`, `autoqa_note`, `autoqa_finish`). |
| `.cline/skills/crawl/` | Agent instructions for running a manual `/crawl` session. |
| `docs/targets.md` | Target naming convention (`surface=build:version`). |
| `docs/spec-*.md` | Design specs for the plugin and `qbt` evidence tools. |

## How the local prototype works

Within a single manual `/crawl` session on one host, the plugin tracks which prerequisites currently hold (`run.yaml`), records verdicts (`results.yaml`, `journal.md`), and ranks runnable cases by `priority` plus any hand-entered entries in `scores.yaml`. Because prerequisites persist across cases, one session can run multiple cases without resetting the host between each one; failures are eligible for one standalone retest at the end to separate flakiness from consistent failures.

### Manual host run

```sh
git clone git@github.com:cline/autoqa.git ~/qa/autoqa && cd ~/qa/autoqa
bun install
# With qbt and the computer-use CLI configured, start an interactive session from this directory:
cline -i "/crawl targets: cli=release:$(cline version), vscode=release:<marketplace version>"
```

Both the skill and the plugin load from `.cline/` when this repository is the open workspace. For a `dev` target, the agent builds Cline in a worktree under `~/qa/wt/<ref>` (see the `installed` prerequisite).

## Develop

```sh
bun run validate linux      # schema + cross-reference check; prints what a fresh host unlocks first
bun run test                # Run state machine tests against the checked-in cases
bun run typecheck
CLINE_REPO=../cline bun run smoke   # loads the plugin through Cline's loader (requires `bun run build:sdk` in ../cline)
```

To add a case, pick the theme file under `cases/`, give it a kebab-case `id` and a title in the "*X* is broken when …" form, list `requires` using prerequisites or groups visible from that directory, and write numbered `steps` with an `expect` line for each assertion. Put one-off setup in `setup:`; promote repeated setup to a named prerequisite in the nearest `prerequisites.yaml`. `bun run validate` rejects dangling prerequisite IDs and steps without an `expect`.
