# Creating a Brick

A brick is one YAML file. Two ways to add one: ask the orchestrator, or write the file yourself.
Every key is described in the [[Brick Reference]].

## Through the orchestrator

Ask it in the chat: "add a brick that ...", "edit the review brick so that ...", or give it a link
or a path to install (a repository, a folder, a file).

- It reads the schema and a brick close to yours, then calls `propose_catalogue_change`.
- Atlas shows a card with the files it would write. Nothing is written until you validate it, and
  Atlas checks the change again at that moment.
- A source holding several items is proposed item by item, skills and subagents first.

A repository of bricks to share is laid out like `~/.atlas`:

```
bricks/<id>.yml
skills/<name>/SKILL.md      # with its other files
subagents/<name>.md
```

## By hand

### 1. Create the file

`~/.atlas/bricks/<id>.yml` (or `$ATLAS_HOME/bricks/`). The file name must be the id.
`brick.schema.json`, written next to it by the daemon, gives completion and validation in an
editor:

```yaml
# yaml-language-server: $schema=./brick.schema.json
```

### 2. Write the brick

A minimal brick has eight keys:

```yaml
id: changelog
name: Changelog
description: >
  Writes the changelog entry of the work from the case file. To put after the review, before
  the ship, when the repository keeps a CHANGELOG.md.
model: haiku
session: build
thresholdMinutes: 10
writes:
  entry: "The entry added, word for word."
  commit: "The commit created (short hash and subject)."
instructions: |
  Goal: one changelog entry that says what the work brings.

  To do:
  - Read the format of the existing entries and follow it.
  - One entry, in the section of the next version, with the ticket reference of the case file.
  - Commit it alone, in the format of the repository.

  Forbidden: changing any other file, running the build or the tests.

  Done when: the entry is committed and git status is clean.
```

Then add what the step needs:

```yaml
requires: [review]              # must come after one of these
reads: [qualification, review]  # sections of the case file it receives
requiresCleanTree: true         # the step only closes with everything committed
```

### 3. Let Atlas pick it up

- No restart: a brick added or edited is taken into account from the next step on.
- An invalid catalogue is reported in the chat, and Atlas keeps the previous one.
- To have it in every default workflow, add its id to `defaultSteps` in `config.yml`. Otherwise the
  orchestrator picks it when its `description` matches the request.

## Writing it well

**`description` is all the orchestrator reads** to compose a workflow. Say what the brick does,
when to put it, and when it is useless. Compare with the shipped ones:

> Runs the full suite once and checks that the tests protect the changed code. To put after any
> brick that changed code, before the review.

**`instructions` are read by an agent that has no conversation**, only the sections named in
`reads`. The shipped bricks all follow the same shape, worth keeping:

| Part | Content |
| --- | --- |
| `Goal:` | One sentence: the result expected |
| `To do:` | The steps, short, in order |
| `Forbidden:` | What belongs to another step (running the full suite, pushing, refactoring) |
| `Done when:` | A criterion the agent can check, not assume |

**`writes` is the contract with the next steps.** Each field says what it must hold. Ask for paths,
names, commands and hashes; ask for "empty list when there are none" rather than leaving a field
optional.

More rules of thumb:

- Written once, in English. The agent is told which language to speak to the master.
- Add `labels` with a French and an English name and description: that is what the master reads
  in the settings.
- Pick the cheapest model that does the job: `haiku` to execute a recipe, `sonnet` to build, `opus`
  for a judgement.
- Same `session` and same `model` as a neighbour lets both share one session. Use
  `freshSession: true` when resuming would reread a long history for nothing.
- `reads` only what the step needs: every section is paid for on every turn.
- `needsDependencies: true` as soon as the step builds or runs the code.
- `subagents: false` unless the brick really delegates: the Agent tool is withheld otherwise.

## A brick driven by a skill

A skill that can only be triggered as a command starts the session through `command`:

```yaml
subagents: true
skills: [deep-review]
subagentTypes: [minos]
maxPasses: 1
command: /deep-review {mrUrl} post
```

See [[Skills and Subagents]] and the placeholders in the [[Brick Reference]].

## A reviewing brick that loops

```yaml
maxPasses: 3                         # passes before the master is asked
failOn: [critical, high, medium]     # severities that call for a correction
fixedBy: correction                  # the brick alternated with the later passes
laterPassModel: sonnet               # passes 2 and 3 reread only the fix commits
```

Its `complete_step` must give `findingsAboveThreshold`. See the review loop in [[Workflows]].

## Editing a shipped brick

- Edit the file in `~/.atlas/bricks/`. From then on Atlas never rewrites it: you no longer get its
  updates.
- A shipped brick you have not edited follows the updates of Atlas.

## Disabling a brick

A brick is never deleted. Switch it off in the **Bricks** tab of the settings, or list its id in
`~/.atlas/bricks/.disabled.json`:

```json
["rapport"]
```

- It leaves the orchestrator's catalogue and no new workflow may take it.
- Agents that already have it keep it.
- A shipped brick stays disabled through the updates.
- Atlas refuses to disable a brick that a brick in service needs (`requires`, `fixedBy`).
- A brick that `follows` another is no longer added once disabled: disable `mr-watch` to ship
  without waiting for the feedback of the merge requests.

## Shipping a brick with Atlas

For a contribution to the repository rather than to your own catalogue:

1. One file in `crates/atlas-daemon/bricks/`, valid for the `Brick` type. `build.rs` embeds it.
2. Skills and subagents it names go in `crates/atlas-daemon/skills/` and `subagents/`.
3. `cd crates && cargo test -p atlas-daemon`. The prompts are pinned by fixtures: a new or changed
   text shows in a fixture diff, rewritten on purpose with `ATLAS_UPDATE_FIXTURES=1`.
4. Give it `labels` in French and in English.
5. Update the count and the list of bricks in the README and in [[Shipped Bricks]].

## Checklist

- [ ] The file is named `<id>.yml`, the id is lowercase letters, digits and dashes
- [ ] `description` says what, when, and when not
- [ ] `requires` and `reads` only name bricks that exist (`note` is allowed in `reads`)
- [ ] Every `writes` field is camelCase and says what it must hold
- [ ] `instructions` end with a checkable `Done when`
- [ ] No key the schema does not know: a misspelled key is refused, not ignored
