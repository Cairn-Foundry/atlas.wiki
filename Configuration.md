# Configuration

Everything lives in `~/.atlas/`, or in `$ATLAS_HOME` when it is set. Atlas creates it on first run.

## The folder

| File | Role |
| --- | --- |
| `config.yml` | Port, orchestrator model, repositories, agent arguments, default workflow, branch names |
| `bricks/` | The catalogue: one `.yml` per brick, validated by `brick.schema.json` |
| `skills/` | One folder per skill, holding its `SKILL.md` |
| `subagents/` | One `<name>.md` per subagent |
| `atlas.db` | SQLite registry: agents, workflows with duration and tokens per step, sessions, chat, broadcasts, projects and their notes |
| `worktrees/` | The worktrees Atlas created, kept after the MR |
| `agents/<id>/` | What Atlas hands to an agent's sessions: MCP configuration, hooks, plugin |
| `orchestrator/` | The system prompt and the MCP configuration of the orchestrator |
| `token` | Secret shared between the daemon, the application, the hooks and the agents' MCP clients |
| `daemon.log` | Output of the daemon started by the shell |

## config.yml

| Key | Default | Role |
| --- | --- | --- |
| `port` | `4317` | Port of the daemon, on `127.0.0.1` |
| `orchestratorModel` | `sonnet` | Model of the orchestrator |
| `claudeCommand` | `claude` | Command that starts Claude Code. Give an absolute path if `claude` is not found |
| `agentArgs` | `[]` | Arguments added to every agent session |
| `repos` | `[]` | The declared projects |
| `defaultSteps` | the seven bricks from `qualification` to `ship` | Workflow of an agent launched without a specific one |
| `branchPattern` | `{type}/{ticket}/{name}` | Name of a new branch |
| `supervisorIntervalSeconds` | `30` | Delay between two supervisor passes |
| `approvalTimeoutSeconds` | `180` | Wait for a validation by the orchestrator before the step is approved as it stands |
| `orchestratorTimeoutSeconds` | `600` | Time after which a run of the orchestrator is given up |
| `orchestratorMaxContextTokens` | `60000` | Context size past which the chat moves to a fresh session |

## Projects

```yaml
repos:
  - name: atlas
    path: /path/to/the/repository
    setup: pnpm install --frozen-lockfile   # run in each new worktree
```

- The orchestrator can also add a project from the chat.
- The project of a piece of work is found by the prefix of its ticket.
- `setup` runs while the agent qualifies; the bricks with `needsDependencies` wait for it. On
  Linux it runs under `sh` (`dash` on Debian and Ubuntu): no `source`, no `[[ ]]`.

## Memory of a project

- Notes every agent of the project reads at the start of its session: the host of an API, an
  access, a habit.
- An agent that learns such a thing proposes it; you validate the card.
- A note can hold for all projects, present and future.
- What only concerns one piece of work goes in the note of the launch, not in the memory.

## Language

Atlas speaks French or English: the system's language until you pick one. It is kept in the
registry and changed while the daemon runs. The catalogue stays in English either way.

## Security

- The daemon listens on `127.0.0.1` only and refuses a non-local host (DNS rebinding).
- It refuses HTTP and WebSocket requests sent by another page than the application's.
- Every route but `/api/health` asks for the token, readable by its owner only.

## Systems

| OS | Specifics |
| --- | --- |
| macOS | Native notifications |
| Linux | `.deb` and `.rpm`, no AppImage. Notifications through `notify-send`. Closing the window quits the interface; the daemon and its agents carry on |
| Windows | Terminal through ConPTY; `claude.exe` is started directly, `claude.cmd` goes through `cmd.exe` |
