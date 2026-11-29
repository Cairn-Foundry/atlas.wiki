# Atlas

Atlas is a desktop application (Tauri) that runs a factory of Claude Code agents. You, the
**master**, hand a piece of work to the **orchestrator**; it composes a **workflow** out of
**bricks** and launches an **agent** that follows it in its own git worktree.

The orchestrator never does the work: it composes, follows, restarts, and warns you when an agent
needs you.

## Using Atlas

| Page | What it covers |
| --- | --- |
| [[Concepts]] | The vocabulary: master, orchestrator, agent, feature, brick, workflow, case file, session |
| [[Workflows]] | How a workflow is composed, validated and run; the review loop; session sharing |
| [[Shipped Bricks]] | The twelve bricks Atlas ships and the usual workflows built from them |
| [[Creating a Brick]] | Writing, installing, editing and disabling a brick, step by step |
| [[Brick Reference]] | Every key of a brick file and the rules the daemon enforces |
| [[Skills and Subagents]] | Handing a skill or a subagent to the sessions of a brick |
| [[Orchestrator]] | What the orchestrator can do and how it decides |
| [[Agents]] | How an agent works: its tools, its rules, its statuses |
| [[Configuration]] | `~/.atlas`, `config.yml`, projects and their memory |

## Working on Atlas

| Page | What it covers |
| --- | --- |
| [[Development]] | Layout, commands, invariants, the Rust and TypeScript contract, safe manual runs |
| [[Contributing]] | Commits, branches, sign-off, license header, languages |

## In one picture

```mermaid
flowchart LR
    M[Master] -->|request in the chat| O[Orchestrator]
    O -->|composes a workflow from| C[(Catalogue of bricks)]
    O -->|launch_agent| A[Agent in its worktree]
    A -->|next_step / complete_step| D[Atlas daemon]
    D -->|case file, next brick| A
    A -->|ask_user / block| M
    D -->|wakes on validation or anomaly| O
```

The reference for the product itself is the
[README](https://github.com/Cairn-Foundry/atlas/blob/main/README.md); the rules for changing the
code are in [AGENTS.md](https://github.com/Cairn-Foundry/atlas/blob/main/AGENTS.md).
