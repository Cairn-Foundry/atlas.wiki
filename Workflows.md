# Workflows

A workflow is the ordered list of bricks one agent goes through. The orchestrator composes it from
your request; the daemon checks it and runs it.

## Lifecycle of an agent

```mermaid
flowchart TD
    R[Request of the master] --> L[Orchestrator: launch_agent with steps]
    L --> V{Workflow valid?}
    V -- no --> L
    V -- yes --> W[Worktree and branch, setup command]
    W --> S[Session opened for the current brick]
    S --> N[Agent: next_step]
    N --> X[Agent does the step]
    X --> C[Agent: complete_step with the writes fields]
    C --> A{approval}
    A -- none --> T{Steps left?}
    A -- orchestrator --> OA[Orchestrator: approve_step] --> T
    A -- master --> MA[Master answers in the session] --> T
    T -- yes --> S
    T -- no --> D[Done]
```

## Composition rules

The daemon refuses a workflow that breaks one of these (`workflow_issues` in `workflow.rs`):

- every id is a brick of the catalogue;
- no brick is disabled;
- a brick with a non-empty `requires` comes after **at least one** of the bricks it lists. Bricks
  the agent already went through count.

What the orchestrator adds on top:

- It starts from the request, not from a template: only the bricks whose result is useful.
- It always picks the starting step. When part of the work exists (code written, MR open), it
  writes the whole workflow and gives `startAt`: the bricks before are marked "done outside Atlas".
- `ship` only goes in when you expect a merge request as output.
- An agent launched without a specific workflow follows `defaultSteps` of `config.yml`:
  `qualification > plan > implementation > tests > review > correction > ship`.

## Validation of a step

Set by the `approval` key of the brick.

| `approval` | Who closes the step | Shipped example |
| --- | --- | --- |
| `none` | Nobody: `complete_step` is enough | `implementation`, `tests`, `ship` |
| `orchestrator` | The orchestrator, with `approve_step`. Past `approvalTimeoutSeconds` (180 s) the step is approved as it stands | `qualification` |
| `master` | You, by answering in the agent's terminal | `plan` |

### After the qualification

The orchestrator decides once, on the fields handed in, without reading the ticket or the code again:

- `size` is small, `questions` is empty, and you did not require a plan: it removes `plan`.
- Medium or large size, an open question, or a risk that calls for your choice (existing data,
  migration, contract between services, security): it keeps `plan`, or adds it.
- The qualification is incomplete or contradicts the note: it sends it back, in one sentence.

## The review loop

A brick is a looping review when it sets `failOn`, `maxPasses` and `fixedBy`. Write the pair
`review, correction` once: the daemon replays it.

```mermaid
flowchart TD
    P[Review pass n] --> F{Findings at the threshold?}
    F -- none --> CV[Converged: the planned correction is dropped]
    F -- some --> E{Is a fix expected?}
    E -- no --> RO[Report only: the agent moves on]
    E -- yes --> M{n >= maxPasses?}
    M -- no --> FX[Correction, then pass n+1 on the fix commits]
    FX --> P
    M -- yes --> EX[Exhausted: the master decides]
```

- **At the threshold** means a severity listed in `failOn`. The reviewer gives the count in
  `findingsAboveThreshold`; an uncovered acceptance criterion counts as critical.
- **A fix is expected** when a correction follows the review, when the pass was born from one, or
  when a later step depends on the review (a `ship` never leaves with open findings).
- Pass 1 reads the whole branch with `model`; later passes read only the fix commits with
  `laterPassModel`.
- Without a correction after it, a review only reports: the case of an MR you just want commented.

## Following the merge requests after a ship

A brick with `follows` is added by the daemon after the bricks it names. The shipped `mr-watch`
follows `ship`: the daemon runs it itself, without a session, and it loops like a review whose
fix is `address-threads > ship`.

```mermaid
flowchart TD
    S[ship] --> W[mr-watch: pipelines, then a quiet while]
    W --> F{Failed jobs or open threads?}
    F -- none --> D[Done]
    F -- some --> M{n >= maxPasses?}
    M -- no --> A[address-threads: fix, answer each thread] --> S
    M -- yes --> EX[Exhausted: the master decides]
```

- Every feedback counts: there is no severity threshold.
- A merge request Atlas cannot read (another forge, `gh` or `glab` missing or signed out) is not
  watched; the agent finishes after the ship.
- Disable `mr-watch` to ship without waiting for the feedback.

## Session sharing

Opening a session costs a cold start; resuming one rereads its history on every turn. The next
brick carries on in the open session only when all of these hold (`can_share_session`):

- same `session` group and same model;
- the next brick has no `command`, no `maxPasses`, and not `freshSession: true`;
- it needs no subagents, skills or subagent types the session was opened without.

Otherwise a new session starts, fed by the case file.

Shipped groups: `cadrage` (qualification, plan), `build` (implementation, tests, correction),
`review`, `ship`, `tache`, `rapport`, and `watch` for `mr-watch`, which opens no session.

## Thresholds and anomalies

- `thresholdMinutes` is the active time a step may take. Time spent waiting for the master does
  not count.
- The supervisor passes every `supervisorIntervalSeconds` (30 s) and reports three anomalies to
  the orchestrator: a step over its threshold, a session that died, a session idle while the agent
  should be working.

## Changing a workflow in progress

| Need | Orchestrator tool |
| --- | --- |
| Replace the steps not started yet | `set_workflow` |
| Give up the current step and go on elsewhere (deliver without the end of a review) | `jump_to_step` |
| Stop an agent where it stands | `stop_agent`, then `resume_agent` |
| Reopen the session with its context | `resume_agent` |
| New session on the same step, fed by the case file | `restart_agent` |
| Take a finished or abandoned agent off the board | `archive_agent` (branch and worktree stay) |

Each launch, validation or change carries a `reason`: one factual sentence Atlas shows as a card in
the chat.

## Where the agent works

| Case | What happens |
| --- | --- |
| New code, nothing specified | New branch `{type}/{ticket}/{name}` in a new worktree, started from the base branch freshly fetched from `origin` |
| An existing branch is named | The worktree where it is open, otherwise a new one on that branch. Found nowhere and a `baseBranch` given: created from that base |
| An existing merge request | The agent settles on the branch of the MR (`work_on_branch`) |
| A precise worktree is named | That folder; Atlas never deletes a worktree it did not create |
| No code change (review alone, analysis) | No branch |
| You explicitly ask for the main folder | In place, without a worktree |
| A second repository is needed | Same agent: it calls `request_repo` and gets a folder on the same branch |
