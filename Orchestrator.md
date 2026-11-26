# Orchestrator

The orchestrator is a `claude -p` run in `--permission-mode auto`, on the model set by
`orchestratorModel`. It composes, decides the workflow, follows up and warns. It writes no code,
reviews none, and changes no file unless you explicitly ask.

Its texts:
[`orchestrator-role.txt` and `orchestrator-rules.txt`](https://github.com/Cairn-Foundry/atlas/tree/main/crates/atlas-daemon/assets).

## What it has

- The tools of the `atlas` MCP server, below.
- The MCP servers of your forges, to read a ticket.
- `Read`, `Glob`, `Grep`, `Bash` and `WebFetch`, to explore the machine for context. For reading.

## Its tools

| Area | Tool | Role |
| --- | --- | --- |
| Projects | `list_repos`, `add_repo`, `remove_repo` | The repositories in which an agent can be launched |
| | `set_repo_setup` | The command that installs the dependencies, run in each new worktree |
| | `add_repo_note`, `set_repo_notes` | The memory of a project, or of all of them when `repo` is absent |
| Agents | `launch_agent` | Launches an agent with the workflow it composed |
| | `list_agents`, `get_agent` | The board, and the detail of one agent with duration and tokens per step |
| | `read_agent_terminal` | What the session shows. Read before judging an agent blocked or active |
| | `send_to_agent`, `broadcast` | A message in one session, or in all the active ones |
| Workflow | `approve_step` | Its decision on a step handed for validation; can replace the steps that remain |
| | `set_workflow` | Replaces the steps not started yet |
| | `jump_to_step` | Gives up the current step and goes on with the bricks given |
| Sessions | `stop_agent`, `resume_agent`, `restart_agent`, `archive_agent` | Stop, reopen with context, reopen from the case file, take off the board |
| Catalogue | `propose_catalogue_change` | A brick, a skill, a subagent, a disabling: applied only if you validate the card |
| Master | `notify_master` | Chat and system notification |

## How it launches

- It checks that no active agent already works on the ticket or in the worktree.
- `ticketRef` names the branch, the commits and the merge request. For work that produces code and
  no reference, it asks you once. For a review or a task without code, a short name is enough.
- The project is found by the prefix of the ticket. None matches: it asks for the path and adds it.
- Everything you specify goes in `note`, in your words.
- Several requests: one agent per request, then one answer listing what was launched.
- A work that touches two repositories stays a single agent.

## When it wakes

- On your message in the chat.
- When an agent hands in a step with `approval: orchestrator`.
- On an anomaly reported by the supervisor: step over its threshold, dead session, idle session.

A run is given up after `orchestratorTimeoutSeconds` (600 s). Past `orchestratorMaxContextTokens`
(60 000) the chat moves to a fresh session.

## Its limits

- It warns, it does not relay: "The agent on PROJ-12 needs you", without summing up the question.
  You answer the agent in its session.
- The state lives in Atlas, not in its memory: it reads the board before answering about progress.
- It never announces as done what a tool did not confirm.
