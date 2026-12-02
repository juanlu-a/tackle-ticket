---
name: tackle-ticket
description: Takes a ticket from key to pull request in one run. Fetches the ticket (Jira or GitHub Issues), plans and asks before coding, branches (optionally in a git worktree), implements with tests, runs the tackle-review multi-model review loop until clean, lints, opens the PR, and ends with a short manual-QA checklist. Use when asked to tackle, take, pick up or implement a ticket or issue end to end ("tackle PROJ-123", "take issue #45 to a PR").
license: MIT
compatibility: Claude Code. Install together with tackle-review (the review step) and tackle-setup (per-repo config). Needs git, gh, and a ticket CLI (acli or jira for Jira, gh for GitHub Issues). Codex CLI optional.
metadata:
  maintainer: "@juanlu-a"
  status: experimental
---

# Tackle ticket

Take one ticket from start to PR:

**fetch → plan and ask → branch → code + tests → multi-model review loop → lint → PR → manual-QA
checklist.**

## Config

Load `.claude/tackle-ticket.json`. If it does not exist, tell the user to run `tackle-setup` first,
and offer to detect the conventions for this one run as a fallback. `{KEY}`, `{slug}`,
`{summary}` and `{QUERY}` below are filled into that config's templates.

Follow these steps in order.

## 1. Understand the ticket

- A ticket key → fetch it with `ticketViewCmd`. Read the description and acceptance criteria before
  planning.
- A description → find the ticket with `ticketSearchCmd`. Confirm the match with the user if it is
  ambiguous. If there is no ticket at all, use the description as the intent and `quickfixNaming`
  for the branch.
- If the ticket CLI fails on auth, stop and tell the user how to log in. Don't work around it.

## 2. Plan and ask before coding

- Write a short plan and get the user's approval (plan mode, where the agent has one).
- Ask up front about unknowns, edge cases, scope and design choices. Don't guess on anything that
  changes what gets built.
- Write no code until the plan is approved.

## 3. Branch from the base branch

Right after approval, **ask whether to work in a git worktree**, so several tickets can run in
parallel without stashing. One question, two options: worktree, or plain branch in the current
checkout. Recommend the worktree when the working tree has uncommitted changes.

**Worktree:**

```bash
git fetch origin
git worktree add -b <branchNaming> <worktreeDir>/<branchNaming> origin/<baseBranch>
```

Run every later step from that path, and tell the user where it is. Install dependencies there if
the repo needs them (`node_modules` does not carry over). Leave the worktree in place at the end and
mention `git worktree remove <path>` for after the merge.

**Plain branch:**

```bash
git checkout <baseBranch> && git pull
git checkout -b <branchNaming>
```

Respect any branching exception in the repo's conventions doc.

## 4. Implement with tests

Implement the change. Add tests for the behavior, beyond the happy path, with the repo's test
framework. Follow the conventions doc.

## 5. Review loop

Run the **tackle-review** skill on `git diff <baseBranch>...HEAD`, passing the ticket key, summary
and acceptance criteria as the intent. It fans out the reviewers, fixes critical and major findings,
and re-reviews until a round is clean or the cap is hit. When it hands back, continue here.

## 6. Tests, lint, typecheck

Run `testCmds`, `lintCmd` and `typecheckCmd`. Fix anything they flag before opening the PR.

## 7. Open the PR

Commit with the repo's convention (`commitConvention`), ending the message with `coAuthorLine`.
Then:

```bash
gh pr create --base <prBase> --title "<prTitleFormat>" --body "<summary, test notes><prFooter>"
```

Print the **PR URL** prominently. If the review cap was hit, list the remaining findings in the PR
body.

## 8. Manual-QA checklist

Give the user a short list of what a human still needs to click through. Automated tests cover the
rest.

Format: how to run the app (commands, the exact route or URL, and the worktree path if one was
used), then a numbered list. Each item is one action and one expected result, drawn from the
acceptance criteria and the actual diff.

- 3 to 8 items. If the diff warrants more, pick the 8 highest-risk ones.
- Only what needs human eyes: UI, flows across screens, real data, roles, translations, anything a
  test can't assert. Skip what a test already asserts.
- Include edge cases the ticket calls out, and one regression check on the nearest untouched
  behavior the change could break.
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
- "Tackle the ticket about saved carts not surviving logout."

A good run ends with a PR that has passed a clean review round, lint and typecheck, its URL printed
on its own line, and a QA checklist the user can finish in a few minutes.
