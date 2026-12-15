---
name: tackle-review
description: Multi-model code review loop on the current diff or a PR. Fans out read-only reviewers on different models (Opus, Sonnet, Haiku, plus OpenAI Codex when installed), dedupes their findings, fixes the critical and major ones, and re-reviews the touched files until a round comes back clean. On your own PR it can push one commit per round and post a summary comment. Use before or after opening a PR, to review a branch or someone else's PR, or when asked for a "tackle review", a "multi-model review" or a "review loop". Needs no ticket system. Also phase 2 of tackle-ticket.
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
`reviewModels`, `reviewLoopCap`, `useCodex`, `codexCmd`, `baseBranch`, `testCmds`, `lintCmd`,
`typecheckCmd`, `commitConvention` and `coAuthorLine`.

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

1. When `tackle-ticket` called this skill: the approved plan it passes (acceptance criteria,
   decisions, assumptions, and the answers used for unanswered questions), which takes
   precedence over the raw ticket text.
2. A sentence in the user's request describing what the change should do.
3. The PR body (`gh pr view <n> --json title,body`) when reviewing a PR.
4. The commit messages on the branch (`git log <base>..HEAD`). These often carry the *why*.
5. If all of that is thin, such as a one-line commit and no PR body, **ask the user what the change
   is supposed to do before spawning anyone.** One question. A reviewer with no intent finds style
   nits and misses the bug.

**The conventions.** The repo's `CLAUDE.md` or `AGENTS.md`, and any skill the repo uses for this
kind of work. Pass the **relevant excerpt**, not the whole file.

## 2. Review loop

Repeat until a round produces **no open `critical` and no open `major` findings** (fixed or
declined, see 2c), or `reviewLoopCap` rounds have run. If the cap is hit, list what remains instead
of calling it clean.

### 2a. Fan out, in one turn, in parallel

- **Model reviewers.** For each model in `reviewModels`, spawn a subagent with its `model` set to
  that model and its `effort` set to `high` (a subagent otherwise inherits the session's effort,
  often `medium`). Use the `ticket-reviewer` agent type when it exists (the Claude Code plugin
  ships it, with read-only tools and high effort, as `tackle-ticket:ticket-reviewer`). Otherwise
  use a general-purpose subagent. Either way, the prompt is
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

- Fix every `critical` and `major` finding, unless you judge it not worth fixing. Then
  **decline** it: give a one-line reason (out of scope, already handled at `file:line`, the cost
  outweighs a narrow edge case), and report it as `declined` in the summary. Declining a
  `critical` needs the user's OK. Don't decline to save effort.
- Apply `minor` and `nit` when cheap and safe; otherwise note them.
- Update or add tests for anything the fixes change.
- Decide whether another round runs:
  - Any `critical` or `major` was fixed → loop back to 2a.
  - Only `minor` and `nit` findings, or every major was declined → the loop is done, with one
    exception: if a fix you applied changes behavior (not just a comment, a name or a test), run
    one more round on those files only.
  - **One reviewer escalating:** if after round 2 only a single reviewer still raises majors, each
    a narrower variant of the last (one retry, then a race during the retry), stop and ask the user
    whether to fix, decline, or spend the remaining rounds on it.

**Progress file.** If `tackle-ticket` passed one, keep its Review section current:

- Right after 2b, before fixing anything: the round number, which reviewers ran (and why one was
  dropped), and every finding as `open`, with who raised it.
- As you go: each finding as fixed (with the commit once there is one) or declined, with the reason.
- In step 4: when the fixes are pushed, and the URL of the summary comment once posted.

After a compaction, read it before continuing, so the round count, the declined findings and the
half-applied fixes aren't lost.

Re-review rounds focus on the files you just touched, but **give each reviewer the full PR diff as
context**, plus one line on what earlier rounds settled. Shown only the touched files, a reviewer
flags code as missing when it lives in an untouched file.

**Someone else's PR is report-only.** If the diff came from a PR whose head branch is not checked
out, fix nothing: report, and offer to post the findings as PR comments.

## 3. Checks

Run `testCmds`, `lintCmd` and `typecheckCmd` and fix what they flag. If the repo has none of them,
skip with a note.

If a check fails only in files the diff doesn't touch, find out whether it is yours before
anything else: run the same check on a clean checkout of `baseBranch`. If the base fails the same
way, the failure is pre-existing. Don't fix it in this PR. When CI is green on the same code, the
cause is usually local; try these before anything else, re-running the check after each:

- Incremental build state: delete `*.tsbuildinfo` files (and the build tool's cache, such as
  `.turbo` or `node_modules/.cache`), then re-run without the cache (`--force` for turbo).
- Built workspace packages that other packages import from `dist/`: rebuild them.
- Dependencies: reinstall (`pnpm install`, `npm ci` and so on), and check that the runtime version
  matches CI.

If the failure persists and a commit hook blocks on it, **ask the user before committing with
`--no-verify`**, and say so in the PR summary comment.

## 4. Finish

**Called directly by the user:** report what was found, what was fixed and what remains, one line
each. **Do not commit, push, open a PR or merge.** It reviews; the user decides what happens next.

**PR mode** (when `tackle-ticket` calls it on the PR it just opened, or the user asks for fixes to
go to the PR):

1. After each round that changed files, commit those fixes as one commit, following
   `commitConvention`, for example `fix: address review round 1 findings`, ending with
   `coAuthorLine`. One commit per round keeps the PR history readable.
2. After the last round and the checks in step 3, `git push`.
3. Post one summary comment on the PR with `gh pr comment <n> --body-file <file>`:

   ```markdown
   ## Multi-model review

   Reviewers: opus, sonnet, haiku, codex · 2 rounds · result: clean

   | Severity | Finding | Raised by | Status |
   |---|---|---|---|
   | critical | `api/billing/refund.ts:88` refund can exceed captured amount | 3/4 | fixed in a1b2c3d |
   | major | `api/billing/refund.ts:41` no test for partial refund | 2/4 | fixed in a1b2c3d |
   | major | `api/billing/refund.ts:63` retry may race a concurrent refund | 1/4 | declined: refunds are serialized by the queue (`queue.ts:20`) |
   | nit | `api/billing/refund.ts:12` unused import | 1/4 | left as is |
   ```

   Say which reviewers ran, and if Codex was dropped, why. If a commit skipped hooks, say which
   and why. If the cap was hit, the result line says
   so and the open findings are listed as `open`. If round 1 was already clean, post a one-line
   comment saying so.
4. Hand back to `tackle-ticket` with the commit SHAs and the comment URL.

## Example prompts

- "Run tackle-review on this branch before I open the PR."
- "tackle-review #482" (someone else's PR: report-only)
- "tackle-review my PR #479 and push the fixes." (PR mode)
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
