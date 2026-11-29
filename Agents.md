# Agents

An agent is a Claude Code session on a pseudo-terminal, started with
`--permission-mode bypassPermissions` in its own worktree. It pulls its work from a local MCP
server, step by step.

## The loop

1. `next_step`: the current step, its instructions, the sections of the case file it reads, the
   fields to hand in.
2. The work of the step.
3. `complete_step` with those fields. They become the step's section of the case file.
4. `next_step` again.

One step at a time, without skipping one or anticipating the next.

## Its tools

| Tool | When |
| --- | --- |
| `next_step` | At the start of the session, after each closed step, and in doubt |
| `complete_step` | Only when the step is done in full and checked |
| `ask_user` | A decision that is the master's: a question, the validation of a plan. The agent writes the full question in the terminal, ends its turn and waits |
| `block` | An obstacle it cannot remove alone, after having tried: access denied, missing tool, broken environment |
| `work_on_branch` | Its work is about code on a branch that already exists: Atlas opens that folder and restarts the session there |
| `request_repo` | The work requires changing a second repository: a worktree there on the same branch |
| `reply_to_thread` | Answers a thread of one of its merge requests: what it fixed and in which commit, or why it leaves it. Never resolves the thread |
| `propose_note` | The master taught it something every agent of the project should know. Does not block the work |

## Working rules

Handed to every agent
([`working-rules.txt`](https://github.com/Cairn-Foundry/atlas/blob/main/crates/atlas-daemon/assets/working-rules.txt)):

- A step is done when its completion criterion is met and checked, not assumed.
- Never close a step on partial work: `ask_user` for a decision, `block` for an obstacle.
- Decide alone what the ticket, the case file or the code decides; ask the master what is his to
  choose, not what can be checked.
- Write only in its working folders and on their branch. It may read neighbouring repositories.
  It does not read `~/.atlas`.
- Commit before closing a step that changes the code. Atlas prevails over a repository rule that
  forbids committing. Nothing is pushed before the Ship step.

Economy, since each turn reads the whole conversation again:

- Group independent commands and reads in a single call.
- Do not read a file twice, do not run a command twice.
- Keep the failures of a command output, not the successes.
- No subagent, unless the brick allows it.

## What a session receives

Kept in `~/.atlas/agents/<id>/`:

- its MCP configuration (the `atlas` server, with the token);
- its hooks: Claude Code calls `atlas-daemon hook <event>`, which always exits 0, so a hook never
  fails an agent;
- a plugin holding the skills and subagents of its brick.

At the start of a session an agent also reads the notes of its project.

## When you are needed

| What you see | What to do |
| --- | --- |
| The agent waits after `ask_user` | Answer in its terminal: only an answer there counts |
| The agent is blocked | Read its terminal, remove the obstacle, then have it resumed |
| A review is exhausted | Decide: ship as it stands, another correction, or stop |
| A catalogue or note card | Validate or refuse it in the chat |
| The watch of the merge requests is held | A pipeline never ended or an MR could not be read: check it, then have the agent resumed |

## On the board

- Each agent is a card, named `ticketRef: title`, inside the frame of its feature when it has one.
- Its merge requests show with their state, their pipeline and the threads left to handle; they
  also appear as cards in the chat and in the session.
- A finished step opens on its recap: what it delivered, its duration, its tokens and its tool
  calls. A finished workflow with a report shows a chip to open it.

## Trust

When the first agent is launched in a repository, Atlas marks it as trusted in `~/.claude.json`
(or `$CLAUDE_CONFIG_DIR/.claude.json`), so no agent stops on the trust question in a worktree.
