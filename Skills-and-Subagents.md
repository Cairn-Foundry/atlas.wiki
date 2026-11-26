# Skills and Subagents

A brick can hand its sessions skills and subagents, on top of what Claude Code already loads from
`~/.claude`.

## Layout

```
~/.atlas/skills/<name>/SKILL.md     # one folder per skill, with its other files
~/.atlas/subagents/<name>.md        # one file per subagent
```

Same layout as Claude Code. Names follow the brick id rule: lowercase letters, digits and dashes.

## Naming them in a brick

```yaml
subagents: true              # required as soon as subagentTypes is set
skills: [deep-review]
subagentTypes: [minos]
```

- They are handed to that session only, as a plugin kept in `~/.atlas/agents/<id>/`.
- In the session a subagent is called `atlas:<name>`.
- A skill or a subagent reaches the skill's own files through
  `${CLAUDE_PLUGIN_ROOT}/skills/<skill>/`.
- A session gets them at start: a brick that needs one the open session lacks opens a new session.

## Starting from a skill

A skill that can only be triggered as a command, not by the model, is started with `command`:

```yaml
command: /deep-review {mrUrl} post
```

The session starts as if the master had typed it; the `instructions` of the brick then say what to
do with the result.

## Installing one

- Ask the orchestrator, with a link or a path: it proposes each item in a card, with every file it
  would write, and nothing is written until you validate.
- Or copy the folder or the file in place by hand.

A skill must hold its `SKILL.md`, and its files stay inside its folder (relative paths, no `..`).

## What ships with Atlas

| Item | Used by | Role |
| --- | --- | --- |
| `deep-review` skill | `review`, `review-mr` | The review method: whole files at the head, callers, a calibration list, publication on the MR |
| `minos` subagent | launched by `deep-review` | Reviews one slice of a large diff, read-only |

Sources:
[`skills/`](https://github.com/Cairn-Foundry/atlas/tree/main/crates/atlas-daemon/skills) and
[`subagents/`](https://github.com/Cairn-Foundry/atlas/tree/main/crates/atlas-daemon/subagents).
Like a brick, a shipped file follows the updates until you edit it.
