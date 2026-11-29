# Brick Reference

The `Brick` type of
[`brick.rs`](https://github.com/Cairn-Foundry/atlas/blob/main/crates/atlas-daemon/src/brick.rs) is
the only definition. `~/.atlas/bricks/brick.schema.json` is derived from it.

Keys are camelCase. Parsing is strict: an unknown or misspelled key is refused.

## Required keys

| Key | Type | Rule |
| --- | --- | --- |
| `id` | string | `^[a-z][a-z0-9-]*$`, equal to the file name without `.yml`, unique in the catalogue |
| `name` | string | Not empty. Shown on the board |
| `description` | string | Not empty. All the orchestrator reads to compose a workflow |
| `model` | string | Not empty. Model of the session (`haiku`, `sonnet`, `opus`, ...). Not needed by a `watch` brick |
| `session` | string | `^[a-z][a-z0-9-]*$`. Session group: consecutive bricks of the same group and model share a session |
| `thresholdMinutes` | integer | At least 1. Active time past which the step is reported |
| `writes` | map | At least one field. Key `^[a-z][A-Za-z0-9]*$`, value not empty: what the field must hold |
| `instructions` | string | Not empty. What the agent receives with `next_step`. Not needed by a `watch` brick |

## Optional keys

| Key | Type | Default | Role |
| --- | --- | --- | --- |
| `labels` | `name` and `description`, each with `fr` and `en` | none | What the master reads in the settings, in his language. Without it he reads `name` and `description`, written for the orchestrator |
| `requires` | list of ids | `[]` | At least one of these bricks must come earlier in the workflow. A brick cannot require itself |
| `reads` | list of ids | `[]` | Sections of the case file handed to the brick: brick ids, or `note` for the master's note |
| `approval` | `none`, `master`, `orchestrator` | `none` | Who validates the end of the step |
| `subagents` | boolean | `false` | Whether the session keeps the Agent tool |
| `skills` | list of names | `[]` | Skills of `~/.atlas/skills` given to the session |
| `subagentTypes` | list of names | `[]` | Subagents of `~/.atlas/subagents` given to the session. Requires `subagents: true` |
| `requiresCleanTree` | boolean | `false` | The step only closes with everything committed |
| `freshSession` | boolean | `false` | Each step of the brick opens a session of its own |
| `needsDependencies` | boolean | `false` | The step waits for the setup command Atlas runs in a new worktree |
| `command` | string | none | Slash command the session starts with, as if the master had typed it |
| `follows` | list of ids | `[]` | Bricks after which the daemon adds this one by itself, as long as it is in service |
| `answersThreads` | boolean | `false` | The step only closes once the agent answered, with `reply_to_thread`, each thread its section of the case file hands over |

## Review keys

| Key | Type | Requires | Role |
| --- | --- | --- | --- |
| `maxPasses` | integer, at least 1 | - | Passes allowed before the master is asked |
| `failOn` | list of `critical`, `high`, `medium`, `low` | `maxPasses` | Severities that call for a correction and another pass |
| `laterPassModel` | string | `maxPasses` | Model of the passes after the first |
| `fixedBy` | brick id, or a list of ids | `failOn`, or `watch` with `maxPasses` | The brick that fixes the findings, or the bricks run in order before the next pass |

A brick that sets `maxPasses` always gets a session of its own.

## Watch keys

| Key | Type | Default | Role |
| --- | --- | --- | --- |
| `watch` | map | none | The daemon runs the step itself, without a session: it waits for the agent's merge requests and hands over their failed jobs and open threads as findings |
| `watch.quietMinutes` | integer, at least 1 | `5` | Once every pipeline is green, the time without a new comment before the feedback is handed over |

A `watch` brick has no `command`, no `subagents` and no `skills`. Every feedback counts as a
finding: it needs no `failOn`, and a `fixedBy` asks for `maxPasses`. A `watch` brick is added only
after work with a merge request Atlas can read.

## Labels

```yaml
labels:
  name:
    fr: Revue
    en: Review
  description:
    fr: Un agent neuf relit le travail sans rien corriger.
    en: A fresh agent reviews the work without fixing anything.
```

Both languages are required as soon as `labels` is set. Only the master reads them; the
orchestrator keeps reading `name` and `description`.

## Command placeholders

`{name}` in `command` is replaced when the session starts; an unknown name is left as it is, and
whitespace is collapsed to single spaces.

| Placeholder | Value |
| --- | --- |
| `{range}` | What to review: the whole branch on pass 1, the fix commits on later passes |
| `{worktree}` | Path of the agent's working folder |
| `{base}` | Base branch |
| `{need}` | The `need` field of an earlier section, when one exists |
| `{failOn}` | The severities of `failOn`, comma separated |
| `{passNote}` | A note on the current pass |
| `{repos}` | The other working folders of the agent, when it has some |
| `{mrUrl}` | The merge request given at launch. A workflow whose brick uses it needs one |

## Catalogue rules

Checked with every brick in hand, on load and on each proposed change:

- no duplicate id;
- `requires`, `fixedBy` and `follows` name known bricks;
- `reads` names known bricks or `note`;
- a brick in service does not have every brick of its `requires` disabled;
- a brick in service does not name a disabled brick in `fixedBy`.

## Tools withheld from an agent session

Whatever the brick, a session never gets `Artifact`, `Workflow`, `ScheduleWakeup`,
`ShareOnboardingGuide`, `ReportFindings`, `ListAgents` and `AskUserQuestion` (an agent asks through
`ask_user`, which tells Atlas and the master). `Agent` is withheld unless `subagents: true`.

## Files of the bricks folder

| File | Role |
| --- | --- |
| `<id>.yml` | One brick |
| `brick.schema.json` | The schema, rewritten by the daemon |
| `.defaults.json` | Hash of each shipped brick as Atlas last wrote it: tells an edited brick from an untouched one. Do not edit |
| `.disabled.json` | Ids of the disabled bricks, also written by the settings window |
