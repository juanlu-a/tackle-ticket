---
name: tackle-review
description: Multi-model code review loop on the current diff. Fans out read-only reviewers on different models (Opus, Sonnet, Haiku, plus OpenAI Codex when installed), dedupes their findings, fixes the critical and major ones, and re-reviews the touched files until a round comes back clean. Use before opening a PR, to review a branch or someone else's PR, or when asked for a "tackle review", a "multi-model review" or a "review loop". Needs no ticket system. Also the review step of tackle-ticket.
license: MIT
compatibility: Claude Code. The model fan-out needs subagents with a per-call model override. The Codex reviewer is optional and needs the Codex CLI. Needs git; gh for PR targets.
metadata:
  maintainer: "@juanlu-a"
  status: experimental
---

# Tackle review

Review the work in progress with several models at once, fix what they find, and repeat until a
round is clean.

Different model families miss different things. Running Opus, Sonnet and Haiku side by side, plus
Codex from a second vendor, catches bugs that any single reviewer waves through. The reviewers only
report. You, the main agent, apply every fix, so there are never conflicting parallel edits.

## Config

Read `.claude/tackle-ticket.json` if it exists (written by the `tackle-setup` skill; keys in
[its reference](../tackle-setup/references/config.md) when installed together). Use
`reviewModels`, `reviewLoopCap`, `useCodex`, `codexCmd`, `baseBranch`, `lintCmd` and
`typecheckCmd`.

**Without a config file, do not stop.** Use these defaults: `reviewModels` `["opus", "sonnet",
"haiku"]`, `reviewLoopCap` 4, `useCodex` true, `codexCmd` `codex`, `baseBranch` the repo's default
branch, and lint/typecheck detected from `package.json` scripts (or skipped, saying so).

## 1. Work out what to review, and against what

**The diff:**

- A number in the request (`123`, `#123`) → that PR: `gh pr diff <n>`, and note its head branch.
- A branch name → `git diff <that branch>...HEAD`.
- Nothing → `git diff <baseBranch>...HEAD`. If that is empty, use the uncommitted working tree
  (`git diff HEAD`). If both are empty, say so and stop.

**The intent.** Reviewers are much weaker without it. Take the first that exists:

1. The ticket and its acceptance criteria, when `tackle-ticket` called this skill.
2. A sentence in the user's request describing what the change should do.
3. The PR body (`gh pr view <n> --json title,body`) when reviewing a PR.
4. The commit messages on the branch (`git log <base>..HEAD`). These often carry the *why*.
5. If all of that is thin, such as a one-line commit and no PR body, **ask the user what the change
   is supposed to do before spawning anyone.** One question. A reviewer with no intent finds style
   nits and misses the bug.

**The conventions.** The repo's `CLAUDE.md` or `AGENTS.md`, and any skill the repo uses for this
kind of work. Pass the **relevant excerpt**, not the whole file.

## 2. Review loop

Repeat until a round produces **no `critical` and no `major` findings**, or `reviewLoopCap` rounds
have run. If the cap is hit, list what remains instead of calling it clean.

### 2a. Fan out, in one turn, in parallel

- **Model reviewers.** For each model in `reviewModels`, spawn a subagent with its `model` set to
  that model. Use the `ticket-reviewer` agent type when it exists (the Claude Code plugin ships
  it, with read-only tools). Otherwise use a general-purpose subagent. Either way, the prompt is
  [references/reviewer.md](references/reviewer.md) followed by the intent, the conventions excerpt
  and the diff. Never use a fork of yourself: a fork ignores the model override.
- **Codex reviewer.** If `useCodex` is true, run it as a shell call in the same turn, exactly as
  [references/codex.md](references/codex.md) describes. It covers the stdin trap, where to read
  the output from, and what counts as a failure.

### 2b. Synthesize

- Collect the findings of every reviewer that ran. If Codex was dropped, say so and show its error.
- Dedupe (same `file:line` and same issue) and rank by severity. Note how many reviewers raised
  each one: a finding three models agree on is more likely real.
- When reviewers disagree, say so rather than silently picking a side. A split verdict is
  information.
- Show the deduped list to the user in the terse format of
  [references/terse.md](references/terse.md).

### 2c. Apply

- Fix every `critical` and `major` finding. Apply `minor` and `nit` when cheap and safe; otherwise
  note them.
- Update or add tests for anything the fixes change.
- Loop back to 2a, re-reviewing **only the files you just touched**.

**Someone else's PR is report-only.** If the diff came from a PR whose head branch is not checked
out, fix nothing: report, and offer to post the findings as PR comments.

## 3. Lint and typecheck

Run `lintCmd` and `typecheckCmd` and fix what they flag. If the repo has neither, skip with a note.

## 4. Report and stop

Report what was found, what was fixed and what remains, one line each. When the user called this
skill directly, **do not commit, push, open a PR or merge.** It reviews. When `tackle-ticket` called
it, hand back to `tackle-ticket`, which opens the PR.

## Example prompts

- "Run tackle-review on this branch before I open the PR."
- "tackle-review #482" (review someone else's PR, report-only)
- "Review my uncommitted changes. They should stop the cron from double-sending reminders."

A good round report looks like this:

```
Round 1: opus, sonnet, haiku, codex. 5 findings, 4 after dedupe.
[critical] api/billing/refund.ts:88 (3/4): refund can exceed captured amount. Fix: clamp to `charge.captured`.
[major]    api/billing/refund.ts:41 (2/4): no test for partial refund. Fix: add a case to refund.test.ts.
[minor]    web/RefundModal.tsx:17 (1/4): amount input allows negatives. Fix: `min={0}`.
[nit]      api/billing/refund.ts:12 (1/4): unused import `Decimal`.
Fixed critical + major + minor. Round 2 on refund.ts, RefundModal.tsx: NO FINDINGS. Lint + typecheck clean.
```
