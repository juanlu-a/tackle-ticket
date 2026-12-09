---
name: tackle-setup
description: Configures tackle-ticket and tackle-review for the current repository. Detects the ticket system (Jira via acli or jira-cli, or GitHub Issues), base branch, branch naming, test, lint and typecheck commands, commit and PR conventions, and a working Codex CLI, confirms them with the user, and writes .claude/tackle-ticket.json. Use once per repo before the first tackle-ticket run, or again when conventions change or the Codex reviewer starts failing.
license: MIT
compatibility: Claude Code. Needs git. Uses gh, acli or jira, and the Codex CLI only to detect them.
metadata:
  maintainer: "@juanlu-a"
  status: experimental
---

# Tackle setup

Inspect this repository and write `.claude/tackle-ticket.json`, the config `tackle-ticket` and
`tackle-review` read. The skills stay generic; this file makes them fit the repo. Safe to re-run.

## 1. Detect (read-only)

- **Conventions doc:** `CLAUDE.md`, then `AGENTS.md`, `CONTRIBUTING.md`, `README.md`. Read it for
  branch, commit, PR and test rules.
- **Ticket provider:**
  - A Jira key prefix in recent history (`git log --oneline -30`, branch names) and
    `command -v acli` → `jira` with the `acli` commands.
  - Same, with `command -v jira` instead → `jira` with the `jira` (jira-cli) commands.
  - Otherwise, `command -v gh` and a GitHub remote (`git remote -v`) → `github`.
- **Base branch:** `git symbolic-ref refs/remotes/origin/HEAD`, or whether `staging`, `develop`,
  `main` or `master` exist. A conventions doc that names the PR base wins.
- **Ticket key prefix:** from recent branch and commit names (for example `SHOP-`). For Jira it is
  also `ticketProject`, the project new tickets are created in.
- **Ticket creation:** the provider's `ticketCreateCmd` from the reference. Ask the user which issue
  type new tickets should get (Task, Story, Bug) and whether `tackle-ticket` may create tickets at
  all; if not, leave `ticketCreateCmd` out.
- **Commands:** `package.json` scripts (or `Makefile`, `pyproject.toml`, `Gemfile`) for test, lint
  and typecheck, and the package manager from the lockfile.
- **Commit and PR conventions:** conventional commits or not, a co-author line, the PR title format,
  a PR footer.

## 2. Propose

Show the proposed config as a table. Ask the user to confirm or adjust anything ambiguous: base
branch, provider, commands, PR format. Don't guess silently on anything that changes behavior.

## 3. Write `.claude/tackle-ticket.json`

Plain JSON, no comments. Every key, its default and its meaning are in
[references/config.md](references/config.md).

## 4. Verify Codex

Smoke-test the Codex reviewer with a 10-minute (600000 ms) timeout:

```bash
rm -f <tmp>/codex-ok.txt
<cmd> exec -c model_reasoning_effort=high -s read-only --skip-git-repo-check -o <tmp>/codex-ok.txt "Reply with the single word OK." < /dev/null 2>&1
```

Keep `< /dev/null`: without it, `codex exec` waits on stdin and hangs. It **passes** only if it
exits 0 and `<tmp>/codex-ok.txt`, trimmed, is exactly `OK`. Don't look for `OK` on the console:
Codex echoes the prompt there, so it always matches.

- The config already has a `codexCmd` (for example `codex -m <model>`) → smoke-test it first, and
  keep it if it passes. If it fails, show the error and ask before replacing it.
- A `codexCmd` that names a model passes only if the console's `model:` line shows that model too:
  an old CLI ignores `-m` and answers `OK` from its default model.
- `codex` is on PATH and passes → `"codexCmd": "codex"`.
- `codex` is missing, or fails because it is too old (for example
  `ERROR: ... model is not supported when using Codex with a ChatGPT account`, typical of an
  app-bundled `codex` that lags the account's default model) → run `npx -y @openai/codex --version`,
  take the semver from its `codex-cli X.Y.Z` line, smoke-test the pinned
  `npx -y @openai/codex@X.Y.Z`, and if it passes, write exactly that as `codexCmd`.
- `codex` fails for another reason (not logged in, network, rate limit) → don't switch binaries.
  Set `"useCodex": false`, show the error, and tell the user to fix it (for example `codex login`)
  and re-run this skill.
- Nothing passes → `"useCodex": false`, and say why. The three model reviewers still run.

Then confirm the file is valid JSON and tell the user they can run `tackle-ticket <KEY>` or
`tackle-review`.

## Example prompts

- "Set up tackle-ticket for this repo."
- "Re-run tackle-setup, the Codex reviewer keeps failing."

A good result is a valid `.claude/tackle-ticket.json` whose every value the user has seen, with
`codexCmd` either smoke-tested or `useCodex` off and the reason stated.
