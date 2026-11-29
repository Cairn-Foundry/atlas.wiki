# Concepts

| Term | Meaning |
| --- | --- |
| **Master** | You. The only one who validates a plan, answers an agent's question, or accepts a catalogue change |
| **Orchestrator** | A `claude -p` run that composes workflows, validates qualifications, follows the agents and warns you. It writes no code and reviews none |
| **Agent** | One piece of work (a ticket, an MR to review, a free task) carried through a workflow, in its own worktree |
| **Feature** | A group of agents that deliver one piece of work together, such as the tickets of an epic. The orchestrator decides it; the board draws it as a foldable frame |
| **Merge request** | Every MR an agent opens, one per repository, kept by Atlas and followed on GitHub or GitLab: state, pipeline, open threads |
| **Brick** | One step an agent can go through: a `.yml` file holding instructions, a model, the fields to hand in and its dependencies |
| **Catalogue** | The set of bricks in `~/.atlas/bricks/`, with the skills and subagents they name |
| **Workflow** | The ordered list of bricks of one agent. It can change while the agent runs; only the steps to come change |
| **Step** | One brick in one agent's workflow, with its state, duration and tokens |
| **Case file** | The memory of an agent: one section per finished step, made of the fields that step handed in, plus the master's `note` |
| **Session** | One Claude Code process on a pseudo-terminal. An agent goes through several; consecutive bricks may share one |
| **Worktree** | The git working folder of an agent, created under `~/.atlas/worktrees/` unless you name a branch, a folder, or ask for the main folder |
| **Project** | A declared git repository, found by the prefix of the ticket, with its setup command and its notes |
| **Daemon** | The local process that holds the registry, the sessions and the MCP servers. It outlives the window |

## Three goals

Every decision of the orchestrator is judged on all three:

1. The quality of the result.
2. Delivering faster than a Claude Code session alone.
3. Consuming far fewer tokens than a session alone.

One brick too many costs time and tokens; one brick too few costs quality.

## The case file is the only memory

- A step often runs in another session than the previous one: it does not have the conversation.
- What a step hands to `complete_step` (the `writes` fields of its brick) becomes its section.
- A brick only receives the sections it lists in `reads`.
- So a section holds paths, names and commands, not prose.

## Step states

| State | Meaning |
| --- | --- |
| `upcoming` | Not started |
| `current` | The agent is on it |
| `done` | Closed by `complete_step` |
| `external` | Done outside Atlas: placed before the starting step (`startAt`) |
| `skipped` | Given up, by a workflow change or a jump |

## Agent statuses

| Status | Meaning |
| --- | --- |
| `working` | A session is at work on the current step |
| `waiting` | The agent waits for the master or for a validation |
| `blocked` | Stopped, or facing an obstacle it reported with `block` |
| `done` | The workflow is finished |

The status does not say what the session is doing: the terminal does.
