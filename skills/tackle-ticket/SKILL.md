---
name: tackle-ticket
description: 'Takes a ticket from key to reviewed pull request in two phases. Phase 1 builds - fetch the ticket (Jira or GitHub Issues), investigate the code deeply, brief the user and ask every open question, plan and get approval, branch, then iterate code, tests and self-critique until it is the best solution it can find, create the ticket if there was none, and open the PR. Phase 2 reviews - run the tackle-review multi-model loop on the open PR, push the fixes, comment a summary, and end with a manual-QA checklist. Resumes an interrupted run from its progress file. Use when asked to tackle, take, pick up or implement a ticket or issue end to end ("tackle PROJ-123", "take issue #45 to a PR"), to continue one ("continue PROJ-123"), or to build something from a description that has no ticket yet.'
license: MIT
compatibility: Claude Code. Install together with tackle-review (phase 2) and tackle-setup (per-repo config). Needs git, gh, and a ticket CLI (acli or jira for Jira, gh for GitHub Issues). Codex CLI optional.
metadata:
  maintainer: "@juanlu-a"
  status: experimental
---

# Tackle ticket

Take one piece of work from ticket (or description) to a reviewed PR, in two phases:

- **Phase 1, build:** understand → investigate the code deeply → brief and ask every open question
  → plan and approval → branch → iterate code, checks and self-critique until the solution is the
  best you can make it → create the ticket if missing → open the PR.
- **Phase 2, review:** multi-model review loop on the open PR → push fixes → comment a summary →
  manual-QA checklist.

Phase 1 is about getting the solution right. Phase 2 is independent eyes on the result. Keeping
them apart means the reviewers see a finished, green PR instead of a moving target, and the PR
history shows what the review changed.

## Progress file: survive a compaction or a new session

A run is long, and a compaction keeps only a summary of the conversation and the start of this
skill. Keep the state of the run in a file, and trust the file over your memory of the
conversation.

**After a compaction, or whenever you are unsure where the run is, resume before doing anything
else:**

1. Read the progress file. Then re-read this SKILL.md from the step it names to the end, and
   `.claude/tackle-ticket.json`.
2. Go to its `Path` and check that its `Branch` is checked out there. Before step 5 the branch is
   `none yet`, and there is nothing to check.
   - Not there → look at the current branch and `git worktree list` first: step 5 or 8 may have
     created or renamed the branch just before the interruption. If so, correct the file.
   - Another branch is checked out → if there are uncommitted changes, stash them by name as in
     step 5, even if git would let you switch with them. Then switch.
   - The branch or the path is gone → ask the user.
3. Compare the file with `git status`, `git log` and the PR on that branch. They win where they
   disagree: `Next` may already be done, so check before repeating anything that creates or
   publishes something (a ticket, a push, a PR, a comment).
4. Tell the user in one line where you are picking up, and continue. Don't repeat questions they
   already answered. Only a plan marked approved by the user counts as approved.

**Where it lives:** `<main checkout>/.claude/tackle/<KEY>.md`, or `<slug>.md` while there is no
ticket. The main checkout is the first path in `git worktree list`, so the place is the same from
any worktree. If `<slug>.md` already exists for different work, add a suffix (`<slug>-2.md`).

**Never commit it.** Before writing the first one, and from the root of the main checkout, run
`git check-ignore -q .claude/tackle/<file>`. If it isn't ignored, append `.claude/tackle/` to the
file that `git rev-parse --git-path info/exclude` prints (create it if missing; it is local to this
clone) and check again. If it still isn't ignored, don't write the file: tell the user this run has
no progress file, and go on without it, ignoring every later instruction to update or pass it.

**When to update it:** at the end of steps 1 to 11, when you ask the user something, as soon as they
answer or approve the plan, after each build iteration, and during the review as tackle-review describes.
Rewrite it so it shows the current state; it is not a log. When an approved plan changes, set it
back to draft until the user approves it again. Plan mode can block writing: update the file before
entering it, with the path of the plan file if there is one, and again as soon as it ends.

**No secrets:** no tokens, keys or personal data, even if the ticket has them.

```markdown
# <KEY>: <summary>
Request: <what the user asked for, in one line>
Step: <number and name> · Branch: <branch, or none yet> · Path: <checkout or worktree> · PR: <url or none>
Next: <the one next action>

## Findings
<what the investigation found, with file:line>
## Answers
<each question: open, the user's answer, or the answer you used because they delegated it>
## Plan (<draft | approved by the user>)
<the full plan>
## Build
<what is done, what is left, check status, approaches tried and dropped>
## Review
<per round: which reviewers ran or why one was dropped, each finding with who raised it and its
status (open, fixed in <sha>, declined and why); then whether the fixes are pushed and the URL of
the summary comment>
## QA checklist
<from step 11>
## Remember for the user
<stashes to restore, anything the final message must mention>
```

**Finishing:** step 12 writes the user's work log, if they keep one, and only then deletes the file.
A run that stops early keeps it.

## Config

Load `.claude/tackle-ticket.json`. If it does not exist, tell the user to run `tackle-setup` first,
and offer to detect the conventions for this one run as a fallback. `{KEY}`, `{slug}`,
`{summary}`, `{QUERY}` and `{PROJECT}` below are filled into that config's templates.

# Phase 1: build

Phase 1 runs in stages with two user gates:

```
understand → investigate → [GATE 1: brief + questions, repeat while answers raise more]
           → [GATE 2: plan approval] → branch → build loop → commit → ticket → PR
```

Don't put open questions and the plan in the same message. Questions asked alongside a finished
plan get rubber-stamped because the decisions already look made; questions asked before the plan
exists actually shape it.

**Gate 1 is skipped in exactly three cases**, and when in doubt it isn't:

- **Nothing to ask:** the ticket and code settle every decision. The brief then goes through each
  Part B category in one line, with what settles it (`file:line` or the ticket), so the skip can
  be checked. For a change that touches one area, the plan follows in the same message.
- **The user said not to ask, or delegated the decisions** (in the request, at any point, or
  through a repo or memory rule; both are treated the same from here on). What would have been
  questions goes into the plan's **Unanswered questions**, each with the answer you're using. That
  covers every later question too: the investigation check-in, the worktree choice, anything the
  plan surfaces.
- **No one can answer** (a headless or scheduled run). Same as above: don't invent answers, list
  them under Unanswered questions. Then output the plan, create no branch and write no code, and
  end the run.

In an interactive run where the user kept the decisions, a change with nothing to ask that spans
several areas still stops after the brief, for the user to confirm before you plan. Gate 2, plan approval, is never skipped in an interactive run.

## 1. Understand the work

- **First, look for a progress file** in `<main checkout>/.claude/tackle/`. With a key, that is
  `<KEY>.md`. Without a key, or if that file doesn't exist, compare the `Request`, title and branch of the files there with what the
  user asked, and confirm with them if one looks like the same work.
  - Found one, and the user asked to continue or this is the same conversation → resume from it, as
    described above.
  - Found one, but the user asked for the ticket as if it were new → say what it contains and ask
    whether to resume or start over. Never reuse an old plan approval without asking.
  - The user wants to start over → first tell them what the old run left (branch, worktree, PR,
    stashes) and ask whether to reuse that branch or use a new name. Delete none of it unasked.
    Then replace the file, carrying over any stash still to restore.
  - No one can answer (a headless run) → don't resume past plan approval and don't overwrite an
    interactive run's state. If the file has a draft plan and no branch, refresh the plan and output
    it; otherwise report what the file contains and end the run.
  - Its PR is already merged or closed → say so, and ask whether to close that run (steps 11 and 12) or
    start fresh.
- A ticket key → fetch it with `ticketViewCmd`. Read the description, acceptance criteria,
  comments, linked tickets and the parent epic if there is one. If `ticketViewCmd` doesn't return
  comments or links, fetch them (for example `gh issue view <n> --comments`, or `ticketViewCmd` on
  each linked key).
- A description → look for an existing ticket with `ticketSearchCmd`, and confirm the match with the
  user if it is ambiguous. If you find one, look for that key's progress file as above before
  writing one. **If there is no ticket, continue without one.** The description is the intent, and
  step 8 creates the ticket once the work is done.
- If the ticket CLI fails on auth, stop and tell the user how to log in. Don't work around it.

## 2. Investigate deeply

Know the code before forming an opinion about the change. The goal is to be able to explain, without
guessing, how the feature works today end to end. Investigation is never skipped. Items 1, 2, 3, 5
and 7 apply to every change; 4 and 6 can be brief for a small, local change, and any item that
doesn't apply (a greenfield feature has no history) gets one line saying so in the brief.

1. **Entry points:** where the user (or a job, webhook, socket) reaches this behavior, every one of
   them, not just the first you find.
2. **Data flow:** follow the data from input to storage and back: components, state, API calls,
   controllers, services, entities, schemas, migrations. Note where it is validated and where it is
   transformed.
3. **Callers and shared code:** everything else that uses what you'll touch: other apps or platforms
   in the repo (web, mobile, server, shared packages), admin tools, exports, PDFs, emails.
4. **Similar features:** the closest thing the repo already does, which the change should probably
   copy or reuse.
5. **Tests:** the existing tests around this code, what they cover and what they don't.
6. **History:** `git log` on the main files, and the PRs or tickets that shaped this code, for
   intent that the code alone doesn't show.
7. **Conventions:** the repo's docs (CLAUDE.md, CONTRIBUTING, design system, memory) that apply.

Read the files, don't skim names. For a change that spans several areas, fan out read-only explore
agents, one per area, and read the key files yourself afterwards. Depth follows the change: a
cross-app feature gets all of it; a copy fix gets the file, its callers and its tests. The
investigation is the cheapest place to find out the ticket is wrong, incomplete, or already done.
If it keeps growing (many areas, a much larger change than the ticket suggests), brief the user
early with what you have, ask whether to go deeper, and stop until they answer. In a headless run,
go as deep as the plan needs and say how far you went at the top of the plan. When the user
delegated, decide yourself and note it under Unanswered questions.

## 3. Brief the user and ask every open question

Brief the user, then ask, then **stop until the user answers**. If nothing is left to ask, see
the gate 1 rule above.

**Part A, what I found** (short, `file:line` everywhere):

- How it works today, end to end, in a few lines or a small flow.
- Where the change would land, and what else shares that code.
- Anything surprising: the ticket contradicts the code, part of it already exists, a dead path, a
  bug next door, a hidden coupling.

**Part B, questions.** The bar: ask about anything open that would change what gets built, and
when in doubt, ask. Consider every category below and ask where it isn't settled. Name the
categories that are settled in one line, with what settles them, so it's visible you checked:

- **Scope:** what's in and out, which platforms or apps, which roles or user types.
- **Behavior:** the exact rule in each case the ticket doesn't spell out, including empty, error,
  loading and conflict states.
- **UX and copy:** layout, placement, wording, translations, mobile vs desktop, what it should look
  like if the repo has more than one pattern for it.
- **Data:** new fields or tables, migrations, defaults, what happens to existing rows, backfill.
- **Compatibility:** old clients, stored data in the old shape, APIs other code depends on.
- **Edge cases:** the ones the investigation surfaced, each as a concrete scenario.
- **Rollout:** flags, staged release, anything that must ship together.
- **Testing:** what level of tests is expected, and anything that needs manual QA.
- **Contradictions:** every place the ticket and the code disagree: which one wins?

Rules for the questions:

- Each question gives the options and your recommendation with a one-line reason. Send Part A as
  text first, then the questions: with the agent's question tool where it has one (short option
  labels, the reason in the option's description, as many calls as the round needs), otherwise as
  a numbered list the user can answer by number and letter.
- Prefer asking over assuming. A question the user answers in two seconds is cheaper than a wrong
  build. Skip only what the ticket or the code settles outright, and say so.
- Answers often raise new questions. Ask a follow-up round until nothing open would change what gets
  built. Don't drip questions one by one: batch each round.
- If the user says to skip the questions or "use your judgment", stop asking: what's still open
  goes into the plan's Unanswered questions, and you go to step 4. Plan approval still applies.
- Ask the worktree question from step 5 in the first round (or with the plan when gate 1 is
  skipped), unless a rule already decides it or the user delegated the choice.
- If the investigation shows the ticket shouldn't be built as written (already done, wrong premise,
  much larger than it looks), say so here with the options (drop it, rescope it, split it, build
  it anyway) and let the user pick before planning.

## 4. Plan and get approval

Write the plan from the investigation and the answers, and get the user's approval (plan mode, where
the agent has one). Be as long as the change needs and no longer: a one-line fix gets one line per
section.

1. **Current behavior:** what the code does today and why, with `file:line` (the root cause, for a
   bug).
2. **Approach:** the change, file by file. If there was a real alternative, name it and say why
   you didn't pick it.
3. **Decisions:** each answer from step 3 and where it lands in the approach.
4. **Acceptance criteria:** the ticket's, restated as checkable statements and reconciled with the
   answers: add what the answers added, and mark any criterion an answer replaced or dropped as
   superseded, with the answer that did it. Without a ticket, these are the ones you will hold yourself to; they become the ticket's
   in step 8.
5. **Tests:** which cases, at which level (unit, integration, e2e), and which existing tests change.
6. **Risks and blast radius:** other callers, other platforms or apps that share the code,
   migrations, permissions, translations, anything the ticket doesn't mention.
7. **Assumptions:** only details that can't change what gets built, one line each, numbered so
   the user can correct one by number. When in doubt, it's a question, not an assumption: if
   writing the plan surfaces a decision that could change what gets built, go back to step 3 and
   ask it (or, when the user delegated or the run is headless, add it to Unanswered questions).
8. **Unanswered questions** (only when the user delegated them or no one could answer): each
   question with the answer you're using and why, numbered, so the user can still overrule one.

Write no code until the plan is approved. If the user changes the plan, update it and ask again.
From here on, **the approved plan is the scope**: its acceptance criteria, decisions, assumptions
and the answers you used for unanswered questions, not the ticket text alone.

## 5. Branch from the base branch

Right after the plan is approved, create the branch. Whether to use a **git worktree** (so several
tickets can run in parallel without stashing) was asked in step 3: one question, two options,
worktree or plain branch in the current checkout, recommending the worktree when the working tree
has uncommitted changes.

- **A user or repo rule decides it** (for example a memory or conventions doc that says never to
  use worktrees): follow the rule and say so in one line. A rule always wins.
- **The user delegated:** the choice is already in the approved plan's Unanswered questions
  (worktree when the working tree has uncommitted changes, plain branch otherwise); apply it.
- **Not asked yet otherwise:** ask now.

The branch name is `branchNaming`. Without a ticket yet, use `quickfixNaming` for now: step 8
renames it once the ticket exists, which is free because nothing has been pushed.

If step 1 settled on reusing an earlier run's branch, don't create one: go to its worktree, or stash
any uncommitted changes as below and run `git checkout <branch>` without `-b`. If that branch
already has an open PR, step 9 pushes to it and updates its body instead of creating another.

**Worktree:**

```bash
git fetch origin
git worktree add -b <branch> <worktreeDir>/<branch> origin/<baseBranch>
```

Run every later step from that path, and tell the user where it is. Install dependencies there if
the repo needs them (`node_modules` does not carry over). Leave the worktree in place at the end and
mention `git worktree remove <path>` for after the merge.

**Plain branch:**

```bash
git checkout <baseBranch> && git pull
git checkout -b <branch>
```

If uncommitted changes block the checkout or the pull, they belong to some other work: never
discard them, and don't carry them into this branch. Stash them under a name that says where they
came from, then tell the user the exact command to get them back:

```bash
git stash push -u -m "<current branch> WIP (stashed for <KEY>)"
# restore later: git checkout <current branch> && git stash pop stash@{N}
```

Give the real `stash@{N}` from `git stash list`, and repeat the reminder in the final report. The
number changes when other stashes are added or dropped, so look it up again by its name each time.

Respect any branching exception in the repo's conventions doc.

## 6. Build loop: iterate until it is the best solution

Implement, then iterate. Each iteration:

1. **Code and tests.** Implement or refine. Tests cover the behavior beyond the happy path, with the
   repo's test framework, following the conventions doc.
2. **Checks.** Run `testCmds`, `lintCmd` and `typecheckCmd`. Fix what fails before anything else.
3. **Self-critique.** With the checks green, read your own full diff (`git diff <baseBranch>`) as a
   skeptical reviewer would, against:
   - **Acceptance criteria:** every item in the approved plan met, with the code or test that
     proves it.
   - **Decisions:** every decision, assumption and used answer in the approved plan honored.
   - **Edge cases:** empty, null, concurrent, permissions, the error path, the ones the ticket names.
   - **Simplicity:** is there a smaller or clearer way? Code that duplicates something the repo
     already has? Leftovers from an approach you abandoned?
   - **Fit:** does it follow the conventions and the patterns of the code around it?
   - **Scope:** nothing the approved plan didn't include.
4. **Decide.** If the critique found something worth changing, change it and iterate again. If it
   found nothing, the build loop is done: go on to step 7.

There is no fixed number of iterations: stop when an iteration improves nothing. Two guards:

- **Stuck:** if the same check fails three iterations in a row, or a fix keeps undoing an earlier
  one, stop and show the user what is going on. Don't thrash.
- **Plan drift:** if the best solution turns out to differ from the approved plan in a way the user
  would care about, stop, ask (step 3 style; if the user delegated, pick and note it under
  Unanswered questions), update the plan and get it approved again before switching.

Give the user one line per iteration (what changed, check status), not a narrative.

## 7. Commit

Commit with the repo's convention (`commitConvention`), ending the message with `coAuthorLine`.
Several logical commits are fine; don't commit failing checks.

If a commit hook fails on files this change doesn't touch, follow the pre-existing-failure rule in
tackle-review's Checks step: confirm it on the base branch, ask before `--no-verify`, and mention
it in the PR body.

## 8. Create the ticket if there was none

Skip this step when the work started from an existing ticket. If `ticketCreateCmd` is not
configured, skip it too: say so, leave the progress file under its slug name, keep the
`quickfixNaming` branch, and put the would-be ticket text in the PR body instead.

1. Draft the ticket from what was **actually built**, not the original request: a summary, a short
   description of the problem and the change, and the acceptance criteria from the plan, updated to
   match the result.
2. **Show the draft to the user and wait for an OK.** Creating a ticket is visible to the team.
3. When resuming here, first check with `ticketSearchCmd` that the ticket wasn't already created.
   Create it with `ticketCreateCmd` (pass a long description through a file, not inline quoting),
   and read the new key from the output.
4. Right away, rename the progress file to `<KEY>.md` and put the key in it.
5. Rename the branch to `branchNaming` with the new key: `git branch -m <new-name>`. In a worktree,
   the folder keeps its old name; say so. Update `Branch` in the progress file right away.
6. Mention the key in the commit messages only if the repo's convention requires it there, by
   amending (`git commit --amend`), since nothing is pushed yet.

## 9. Open the PR

```bash
git push -u origin <branch>
gh pr create --base <prBase> --title "<prTitleFormat>" --body "<summary, how it was tested><prFooter>"
```

Print the **PR URL** on its own line. Phase 1 is done.

# Phase 2: review

## 10. Multi-model review on the open PR

Run the **tackle-review** skill in **PR mode** on the PR just opened, passing the ticket key,
summary, and the approved plan's acceptance criteria, decisions, assumptions and used answers as
the intent, so reviewers don't flag deliberate choices as bugs. A review fix that would contradict
the approved plan is not applied: decline it, or ask the user, who may change the plan. It fans out the reviewers, fixes critical and major
findings, re-reviews until a round is clean or the cap is hit, then pushes one commit per review
round to the PR and posts a summary comment.

Pass the progress file's path too, so each round's result is recorded there.

If the review changes behavior, re-run `testCmds`, `lintCmd` and `typecheckCmd` before its final
push. It does this as part of its own steps.

## 11. Manual-QA checklist

Write this checklist into the progress file now; step 12 sends it. It has the PR URL again, then a
short list of what a human still needs to click through. Automated tests cover the rest.

Format: how to run the app (commands, the exact route or URL, and the worktree path if one was
used), then a numbered list. Each item is one action and one expected result, drawn from the
acceptance criteria and the final diff, including what phase 2 changed.

- 3 to 8 items. If the diff warrants more, pick the 8 highest-risk ones.
- Only what needs human eyes: UI, flows across screens, real data, roles, translations, anything a
  test can't assert. Skip what a test already asserts.
- Include edge cases the ticket calls out, and one regression check on the nearest untouched
  behavior the change could break.
- If a step starts from something the app generates (an email link, a redirect, a callback URL),
  check which host it uses locally. If it points somewhere the local app doesn't answer, such as
  `localhost:<port>` when the dev server runs on another host, say which setting builds it and
  what URL to open instead.
- No preamble, no test-plan template, no severity labels.

```
Run: pnpm dev  (from ../shop-worktrees/SHOP-512-saved-carts) → http://localhost:3000/cart

1. Add 2 items, log out, log back in → both items still in the cart.
2. Remove an item on one tab, refresh another tab → item gone there too.
3. Switch to Spanish → new "Saved for later" label translated, no raw keys.
4. Check out a saved cart → order total matches the cart total.
```

## 12. Close the run

In this order:

1. **Work log.** If the user's or the repo's rules keep one (a work-log skill, a memory file, a
   conventions doc that asks for an entry), write that entry now, using the progress file as the
   source. If this run's entry is already there (a resumed run), update it instead. The two do different jobs: the progress file is the state of one unfinished run, the
   work log is the lasting record of finished ones. Never skip the log because the file existed.
2. **Compose the final message:** the PR URL, the checklist, and what is under "Remember for the
   user".
3. **Delete the progress file**, only this run's: other files in `.claude/tackle/` belong to other
   runs.
4. **Send the final message.**

Keep the file, and tell the user where it is, if the run ends any other way: stopped by the user,
blocked, a headless run waiting for plan approval, or a review that hit its cap with critical or
major findings still open.

## Example prompts

- "tackle SHOP-512"
- "Take GitHub issue #45 to a PR."
- "Continue SHOP-512 where we left off."
- "Tackle this: saved carts should survive logout. There's no ticket yet."

A good run ends with a ticket, a PR that went green in phase 1 and through a clean review round in
phase 2, a summary comment on the PR saying what the reviewers found and fixed, the PR URL on its
own line, and a QA checklist the user can finish in a few minutes.
