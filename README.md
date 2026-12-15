# tackle-ticket

**Ticket in, reviewed PR out.** Three agent skills that take a ticket from its key to a pull request
in two phases: first the agent iterates until the solution is the best it can make, then several
models review the open PR and the agent fixes what they find until they agree it's clean.

```mermaid
flowchart LR
  subgraph R1 [Phase 1 · build]
    A[Fetch ticket<br/>or description] --> A2[Investigate<br/>the code]
    A2 --> Q[Brief + ask<br/>every question]
    Q -- answers raise more --> Q
    Q -- nothing left open --> B[Plan +<br/>approval]
    A2 -. one-line brief: nothing to ask,<br/>or told not to ask .-> B
    B --> C[Branch<br/>or worktree]
    C --> D[Code + tests]
    D --> E[Checks +<br/>self-critique]
    E -- can improve --> D
    E -- best it can be --> F[Create ticket<br/>if missing]
    F --> G[Open PR]
  end
  subgraph R2 [Phase 2 · review]
    H{{Multi-model<br/>review loop}} --> I[Push fixes +<br/>PR comment]
    I --> J[Manual-QA<br/>checklist]
  end
  G --> H
```

| Skill | What it does |
|---|---|
| [`tackle-ticket`](skills/tackle-ticket/SKILL.md) | Both phases above, from a Jira key, a GitHub issue, or just a description (it creates the ticket at the end). |
| [`tackle-review`](skills/tackle-review/SKILL.md) | Phase 2 on its own, on any diff: your branch, uncommitted work, your PR, or someone else's (report-only). No ticket system or config needed. |
| [`tackle-setup`](skills/tackle-setup/SKILL.md) | Detects a repo's conventions once and writes `.claude/tackle-ticket.json`. |

## Why two phases

**Phase 1 is about getting it right; phase 2 is about getting a second opinion.** Mixing them makes
both worse: reviewers that look at half-finished code report things the author was about to fix
anyway, and an author that stops at the first green build ships the first idea rather than the
best one.

- **Phase 1 iterates as long as it improves.** Each pass runs the tests, lint and typecheck, then
  the agent reads its own diff as a skeptic: every acceptance criterion proven by code or a test,
  edge cases, a simpler way, code the repo already has, leftovers from abandoned approaches, scope
  creep. It stops when a pass changes nothing, or asks you when it is stuck (the same failure three
  times) or when the best solution drifts from the plan you approved.
- **The ticket comes from what was built.** Started from a description? The ticket is drafted at the
  end of phase 1, from the actual change and its acceptance criteria, shown to you, then created,
  and the branch is renamed to the new key before anything is pushed.
- **Phase 2 reviews a finished, green PR.** Each review round's fixes land as their own commit, and
  a summary comment on the PR lists every finding, who raised it and what happened to it. The PR
  history shows exactly what the review changed.

## Why a multi-model review loop

One reviewer, even a strong one, has consistent blind spots. Asking the same model twice mostly
gets the same answer twice. So each round fans out **four reviewers in parallel**:

| Reviewer | Why it's there |
|---|---|
| **Opus** | Deepest reasoning. Best at logic errors and acceptance criteria that aren't really met. |
| **Sonnet** | A second Claude opinion at a different size. Often catches what Opus rationalizes away. |
| **Haiku** | Cheap and literal. Good at missing tests, null cases and the obvious thing everyone skipped. |
| **Codex** | A **different vendor** (OpenAI). Trained differently, so its blind spots don't overlap with Claude's. This is the reviewer most likely to find something the other three all missed. |

Then:

```mermaid
flowchart TD
  R[Fan out 4 reviewers in parallel<br/>read-only, terse output] --> S[Dedupe + rank by severity<br/>note agreement: 3/4 vs 1/4]
  S --> Q{Any critical<br/>or major?}
  Q -- no --> Done[Clean round → continue]
  Q -- yes --> Fix[Main agent applies fixes<br/>+ updates tests]
  Fix --> Cap{Round cap<br/>reached?}
  Cap -- no --> R2[Re-review only<br/>the touched files] --> S
  Cap -- yes --> Left[Report what remains]
```

- **Reviewers only report; one agent edits.** No conflicting parallel edits, and every fix is
  re-reviewed.
- **Agreement is a signal.** A finding three reviewers raised is shown as `(3/4)`; a split verdict is
  shown as a split, never resolved silently.
- **It stops.** A review round with no critical or major findings ends the loop; the cap (default 4) ends
  it otherwise, listing what's left instead of pretending it's clean.
- **Failures are loud.** If Codex errors or times out, it is dropped for the rest of the loop and the
  report says so. A round is never called clean without saying which reviewers ran.

Example round report:

```
Round 1: opus, sonnet, haiku, codex. 5 findings, 4 after dedupe.
[critical] api/billing/refund.ts:88 (3/4): refund can exceed captured amount. Fix: clamp to `charge.captured`.
[major]    api/billing/refund.ts:41 (2/4): no test for partial refund. Fix: add a case to refund.test.ts.
[minor]    web/RefundModal.tsx:17 (1/4): amount input allows negatives. Fix: `min={0}`.
[nit]      api/billing/refund.ts:12 (1/4): unused import `Decimal`.
Fixed critical + major + minor. Round 2 on refund.ts, RefundModal.tsx: NO FINDINGS. Lint + typecheck clean.
```

## Features

- **Knows the code before it asks, asks before it plans.** It reads the ticket, then investigates
  the code end to end (entry points, data flow, shared callers, similar features, tests, history),
  briefs you on what it found, and asks every open question in rounds until nothing that changes
  the build is left open. If you tell it to use its judgment, it lists the answers it chose so you
  can overrule any. Only then does it write a plan, and it writes no code until you approve it.
- **Survives a compaction.** Each run keeps its state (findings, your answers, the approved plan,
  review rounds) in one file under `.claude/tackle/`, which is never committed. After a context
  compaction or in a new session the agent reads it and continues. When the run finishes, it
  writes your work log, if you keep one, and deletes the file.
- **No ticket? No problem.** Start from a sentence; the ticket is created from the finished work,
  after you OK the draft.
- **A PR that explains its review.** Phase 2 pushes one commit per review round and comments a
  findings table on the PR.
- **Config per repo, generic skills.** `tackle-setup` detects the ticket system (Jira via `acli` or
  `jira-cli`, or GitHub Issues), base branch, branch naming, test/lint/typecheck commands and
  commit/PR conventions, and shows them to you before writing anything.
- **Optional worktree per ticket.** Work on several tickets in parallel without stashing.
- **Review without a ticket.** `tackle-review` works on any diff and takes the intent from your
  sentence, the PR body or the commit messages. With no clear intent it asks one question first,
  because a reviewer that doesn't know the goal finds style nits and misses the bug.
- **Someone else's PR is report-only.** It never pushes fixes to a branch you don't have checked
  out; it offers to post the findings as PR comments instead.
- **Token-aware.** Reviewers get the diff plus a conventions excerpt, not the whole repo; re-review
  rounds only see touched files; all review output uses a terse format adapted from
  [caveman](https://github.com/juliusbrussee/caveman).
- **Codex that actually works headless.** The skill handles the traps: `codex exec` hanging on open
  stdin, the console echoing the prompt (so it always looks like a review), and app-bundled CLIs
  lagging the account's model. `tackle-setup` smoke-tests Codex and pins a working version via
  `npx` when needed.
- **Ends with a human QA list.** 3 to 8 click-through checks drawn from the acceptance criteria and
  the diff, skipping anything a test already covers.

## Install

### Claude Code plugin

```
/plugin marketplace add juanlu-a/tackle-ticket
/plugin install tackle-ticket@tackle-ticket
```

This also installs a read-only `ticket-reviewer` agent, so reviewers physically can't edit files.

### Agent Skills (`npx skills`)

```bash
npx skills add juanlu-a/tackle-ticket --skill tackle-ticket tackle-review tackle-setup -a claude-code
```

Install all three: `tackle-ticket` hands its review step to `tackle-review`, and both read the config
`tackle-setup` writes.

### First run

```
tackle-setup            # once per repo
tackle-ticket SHOP-512  # or: tackle-review
```

In Claude Code the plugin skills are also slash commands: `/tackle-ticket:tackle-setup`,
`/tackle-ticket:tackle-ticket SHOP-512`, `/tackle-ticket:tackle-review`.

## Requirements

- **Claude Code.** The fan-out needs subagents with a per-call model override.
- **git**, and **[gh](https://cli.github.com/)** for PRs and GitHub Issues.
- For Jira: **[acli](https://developer.atlassian.com/cloud/acli/)** or
  **[jira-cli](https://github.com/ankitpokhrel/jira-cli)**.
- Optional: **[Codex CLI](https://github.com/openai/codex)**, logged in, for the fourth reviewer.
  Without it the three Claude reviewers still run.

## Configuration

`.claude/tackle-ticket.json`, written by `tackle-setup`. Every key and default is in
[skills/tackle-setup/references/config.md](skills/tackle-setup/references/config.md). The ones you
are most likely to change:

| Key | Default | |
|---|---|---|
| `reviewModels` | `["opus","sonnet","haiku"]` | Drop `opus` to cut cost, or add a model (read the config reference before adding `fable`). |
| `useCodex` / `codexCmd` | `true` / `codex` | Turn the Codex reviewer off, or point it at a pinned CLI. |
| `reviewLoopCap` | `4` | Maximum review rounds. |
| `worktreeDir` | `../{repo}-worktrees` | Where opt-in worktrees go. |

## Cost and limits

- **Cost scales with diff size × reviewers × rounds.** Later rounds only see the files
  the previous round touched. For a quick check on a small diff, set
  `reviewModels` to `["sonnet"]` and keep Codex.
- **It reviews; it doesn't replace review.** It catches bugs before a human sees the PR. Design
  calls still belong to a person.
- **Claude Code only, for now.** Running the Claude reviewers through `claude -p --model <m>` would
  let Codex or Cursor host the loop; that's not built yet.

## Credits

Terse mode is adapted from [caveman](https://github.com/juliusbrussee/caveman) by Julius Brussee
(MIT).

## License

MIT. See [LICENSE](./LICENSE).
