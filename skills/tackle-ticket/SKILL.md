---
name: tackle-ticket
description: Takes a ticket from key to reviewed pull request in two phases. Phase 1 builds - fetch the ticket (Jira or GitHub Issues), plan and ask, branch, then iterate code, tests and self-critique until it is the best solution it can find, create the ticket if there was none, and open the PR. Phase 2 reviews - run the tackle-review multi-model loop on the open PR, push the fixes, comment a summary, and end with a manual-QA checklist. Use when asked to tackle, take, pick up or implement a ticket or issue end to end ("tackle PROJ-123", "take issue #45 to a PR"), or to build something from a description that has no ticket yet.
license: MIT
compatibility: Claude Code. Install together with tackle-review (phase 2) and tackle-setup (per-repo config). Needs git, gh, and a ticket CLI (acli or jira for Jira, gh for GitHub Issues). Codex CLI optional.
metadata:
  maintainer: "@juanlu-a"
  status: experimental
---

# Tackle ticket

Take one piece of work from ticket (or description) to a reviewed PR, in two phases:

- **Phase 1, build:** understand → plan and ask → branch → iterate code, checks and self-critique
  until the solution is the best you can make it → create the ticket if missing → open the PR.
- **Phase 2, review:** multi-model review loop on the open PR → push fixes → comment a summary →
  manual-QA checklist.

Phase 1 is about getting the solution right. Phase 2 is independent eyes on the result. Keeping
them apart means the reviewers see a finished, green PR instead of a moving target, and the PR
history shows what the review changed.

## Config

Load `.claude/tackle-ticket.json`. If it does not exist, tell the user to run `tackle-setup` first,
and offer to detect the conventions for this one run as a fallback. `{KEY}`, `{slug}`,
`{summary}`, `{QUERY}` and `{PROJECT}` below are filled into that config's templates.

# Phase 1: build

## 1. Understand the work

- A ticket key → fetch it with `ticketViewCmd`. Read the description and acceptance criteria before
  planning.
- A description → look for an existing ticket with `ticketSearchCmd`, and confirm the match with the
  user if it is ambiguous. **If there is none, continue without one.** The description is the
  intent, and step 6 creates the ticket once the work is done.
- If the ticket CLI fails on auth, stop and tell the user how to log in. Don't work around it.

## 2. Plan and ask before coding

**Investigate before planning.** A plan written from the ticket text alone is a guess. Read the
code the change will touch: the entry point, its callers, the data it reads and writes, the tests
around it, and any similar feature the repo already has. Find out where the behavior comes from
today, not just where the fix will go. Questions come out of this reading; a well-written ticket
still leaves choices that only the code reveals.

**Then write the plan** in these sections, and get the user's approval (plan mode, where the agent
has one). Be as long as the change needs and no longer: a one-line fix gets one line per section.

1. **Root cause or current behavior:** what the code does today and why, with `file:line`.
2. **Approach:** the change, file by file. If there was a real alternative, name it and say why
   you didn't pick it.
3. **Acceptance criteria:** the ticket's, restated as checkable statements. Without a ticket, these
   are the ones you will hold yourself to; they become the ticket's in step 6.
4. **Tests:** which cases, at which level (unit, integration, e2e), and which existing tests change.
5. **Risks and blast radius:** other callers, other platforms or apps that share the code,
   migrations, permissions, translations, anything the ticket doesn't mention.
6. **Assumptions:** every decision you're making that the ticket doesn't settle, one line each, so
   the user can correct any of them by number.
7. **Questions:** only what changes what gets built, each with the options and your recommendation.

Ask the questions in one batch, with the plan. "No questions" is a valid result only when the
assumptions list shows you looked. Don't guess on anything that changes what gets built, and write
no code until the plan is approved.

## 3. Branch from the base branch

Right after approval, **ask whether to work in a git worktree**, so several tickets can run in
parallel without stashing. One question, two options: worktree, or plain branch in the current
checkout. Recommend the worktree when the working tree has uncommitted changes.

Skip the question when a user or repo rule already decides it (for example a memory or conventions
doc that says never to use worktrees): follow the rule and say so in one line.

The branch name is `branchNaming`. Without a ticket yet, use `quickfixNaming` for now: step 6
renames it once the ticket exists, which is free because nothing has been pushed.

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

Give the real `stash@{N}` from `git stash list`, and repeat the reminder in the final report.

Respect any branching exception in the repo's conventions doc.

## 4. Build loop: iterate until it is the best solution

Implement, then iterate. Each iteration:

1. **Code and tests.** Implement or refine. Tests cover the behavior beyond the happy path, with the
   repo's test framework, following the conventions doc.
2. **Checks.** Run `testCmds`, `lintCmd` and `typecheckCmd`. Fix what fails before anything else.
3. **Self-critique.** With the checks green, read your own full diff (`git diff <baseBranch>`) as a
   skeptical reviewer would, against:
   - **Acceptance criteria:** every item met, with the code or test that proves it.
   - **Edge cases:** empty, null, concurrent, permissions, the error path, the ones the ticket names.
   - **Simplicity:** is there a smaller or clearer way? Code that duplicates something the repo
     already has? Leftovers from an approach you abandoned?
   - **Fit:** does it follow the conventions and the patterns of the code around it?
   - **Scope:** nothing the ticket didn't ask for.
4. **Decide.** If the critique found something worth changing, change it and iterate again. If it
   found nothing, phase 1 is done.

There is no fixed number of iterations: stop when an iteration improves nothing. Two guards:

- **Stuck:** if the same check fails three iterations in a row, or a fix keeps undoing an earlier
  one, stop and show the user what is going on. Don't thrash.
- **Plan drift:** if the best solution turns out to differ from the approved plan in a way the user
  would care about, ask before switching.

Give the user one line per iteration (what changed, check status), not a narrative.

## 5. Commit

Commit with the repo's convention (`commitConvention`), ending the message with `coAuthorLine`.
Several logical commits are fine; don't commit failing checks.

If a commit hook fails on files this change doesn't touch, follow the pre-existing-failure rule in
tackle-review's Checks step: confirm it on the base branch, ask before `--no-verify`, and mention
it in the PR body.

## 6. Create the ticket if there was none

Skip this step when the work started from an existing ticket. If `ticketCreateCmd` is not
configured, skip it too: say so, keep the `quickfixNaming` branch, and put the would-be ticket text
in the PR body instead.

1. Draft the ticket from what was **actually built**, not the original request: a summary, a short
   description of the problem and the change, and the acceptance criteria from the plan, updated to
   match the result.
2. **Show the draft to the user and wait for an OK.** Creating a ticket is visible to the team.
3. Create it with `ticketCreateCmd` (pass a long description through a file, not inline quoting),
   and read the new key from the output.
4. Rename the branch to `branchNaming` with the new key: `git branch -m <new-name>`. In a worktree,
   the folder keeps its old name; say so.
5. Mention the key in the commit messages only if the repo's convention requires it there, by
   amending (`git commit --amend`), since nothing is pushed yet.

## 7. Open the PR

```bash
git push -u origin <branch>
gh pr create --base <prBase> --title "<prTitleFormat>" --body "<summary, how it was tested><prFooter>"
```

Print the **PR URL** on its own line. Phase 1 is done.

# Phase 2: review

## 8. Multi-model review on the open PR

Run the **tackle-review** skill in **PR mode** on the PR just opened, passing the ticket key,
summary and acceptance criteria as the intent. It fans out the reviewers, fixes critical and major
findings, re-reviews until a round is clean or the cap is hit, then pushes one commit per review
round to the PR and posts a summary comment.

If the review changes behavior, re-run `testCmds`, `lintCmd` and `typecheckCmd` before its final
push. It does this as part of its own steps.

## 9. Manual-QA checklist

Print the PR URL again, then give the user a short list of what a human still needs to click
through. Automated tests cover the rest.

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

## Example prompts

- "tackle SHOP-512"
- "Take GitHub issue #45 to a PR."
- "Tackle this: saved carts should survive logout. There's no ticket yet."

A good run ends with a ticket, a PR that went green in phase 1 and through a clean review round in
phase 2, a summary comment on the PR saying what the reviewers found and fixed, the PR URL on its
own line, and a QA checklist the user can finish in a few minutes.
