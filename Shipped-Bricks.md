# Shipped Bricks

Atlas ships twelve bricks, embedded in the binary and written to `~/.atlas/bricks/` on first run.
Sources: [`crates/atlas-daemon/bricks/`](https://github.com/Cairn-Foundry/atlas/tree/main/crates/atlas-daemon/bricks).

| Id | Role | Model | Session | Threshold | After one of | Approval |
| --- | --- | --- | --- | --- | --- | --- |
| `qualification` | Reads the ticket and the code, sets the acceptance criteria, estimates the size | sonnet | `cadrage` | 15 min | - | orchestrator |
| `plan` | Writes the trajectory and has the master validate it | opus | `cadrage` | 15 min | `qualification` | master |
| `implementation` | Writes the code and its tests | sonnet | `build` | 60 min | `qualification` | none |
| `tests` | Runs the full suite once, completes the missing tests | sonnet | `build` | 20 min | `implementation`, `correction` | none |
| `review` | Review by a fresh agent with `/deep-review`; reports, fixes nothing | opus, then sonnet | `review` | 25 min | - | none |
| `correction` | Fixes the findings at the threshold | sonnet | `build`, fresh | 30 min | `review`, `review-mr` | none |
| `ship` | Pushes the branch, opens or updates the merge request | haiku | `ship` | 10 min | `review` | none |
| `review-mr` | Reviews someone else's MR and publishes the feedback, one pass | opus | `review` | 25 min | - | none |
| `tache` | Free task: analysis, research, audit, writing | sonnet or opus | `tache` | 45 min | - | none |
| `rapport` | Writes a Markdown report shown in Atlas | haiku | `rapport` | 10 min | - | none |
| `mr-watch` | Run by Atlas itself, without a session: waits for the pipelines of the agent's merge requests, then a quiet while, and hands over the failed jobs and open threads | - | `watch` | 120 min | `ship` | none |
| `address-threads` | Fixes the failed jobs, fixes or declines each open thread and answers it in its thread | sonnet | `build`, fresh | 40 min | - | none |

## What each one hands in

| Id | Fields of its section (`writes`) |
| --- | --- |
| `qualification` | `need`, `ticket`, `criteria`, `files`, `approach`, `size`, `risks`, `questions` |
| `plan` | `plan`, `commits`, `tests` |
| `implementation` | `done`, `deviations`, `commits`, `checks` |
| `tests` | `command`, `result`, `added`, `uncovered` |
| `review` | `findings`, `criteria`, `dropped` |
| `correction` | `fixed`, `refused`, `checks` |
| `ship` | `mrUrl`, `otherMrs` |
| `review-mr` | `findings`, `published` |
| `tache` | `result`, `method`, `limits` |
| `rapport` | `report` |
| `mr-watch` | `feedback` |
| `address-threads` | `fixed`, `declined`, `checks` |

## Division of labour

- `implementation` and `correction` run only the tests of the files they touched; `tests` is the
  only step that runs the full suite.
- `review` and `review-mr` change no file and run nothing.
- `implementation`, `tests`, `correction` and `ship` set `requiresCleanTree`: later steps read
  commits, not a dirty tree.
- Nothing is pushed before `ship`, which never merges.
- `address-threads` never resolves a thread: its author does. It answers each one with
  `reply_to_thread`, and its step does not close until every thread has its answer.
- Only the review bricks may launch subagents (`minos`, through the `deep-review` skill).

## Usual workflows

| Request | Workflow |
| --- | --- |
| A ticket to deliver | `qualification > plan > implementation > tests > review > correction > ship` |
| A small fix without risk | The same; the orchestrator removes `plan` after the qualification |
| Comment an existing MR | `review-mr` |
| Comment an MR and fix the feedback | `review-mr > correction > tests > review > ship` |
| Fix the comments of your own MR | `correction` and what follows, started with the MR link and a note |
| An analysis, an audit, a search | `tache`, optionally `> rapport` |
| A free task that produces code | `tache > review > ship` |

## Following the merge requests

`mr-watch` declares `follows: [ship]`: Atlas adds it after every `ship` on its own, as long as the
brick is in service and the agent has a merge request Atlas can read (GitHub through `gh`, GitLab
through `glab`).

- It waits for every pipeline to end, then, once all are green, for 5 minutes without a new
  comment (`watch.quietMinutes`), so reviewers and bots have their say.
- Nothing to handle: the agent is done. Feedback: Atlas runs `address-threads > ship` and watches
  again, up to 5 passes (`maxPasses`).
- Past 120 minutes (a pipeline that never ends, a merge request nobody can read) the agent is held
  and you decide.
- To deliver without waiting for the feedback, disable `mr-watch`.

These are habits, not templates: the orchestrator starts from the request.
