# `.claude/tackle-ticket.json`

Written by `tackle-setup`, read by `tackle-ticket` and `tackle-review`. `tackle-review` works
without it, using the defaults marked below.

## Example (Jira via acli)

```json
{
  "ticketProvider": "jira",
  "ticketViewCmd": "acli jira workitem view {KEY}",
  "ticketSearchCmd": "acli jira workitem search --jql \"{QUERY}\"",
  "ticketProject": "SHOP",
  "ticketCreateCmd": "acli jira workitem create --project {PROJECT} --type Task --summary \"{summary}\" --description-file {bodyFile} --json",
  "baseBranch": "main",
  "branchNaming": "{KEY}-{slug}",
  "quickfixNaming": "quickfix-{slug}",
  "worktreeDir": "../{repo}-worktrees",
  "testCmds": ["pnpm test"],
  "lintCmd": "pnpm lint",
  "typecheckCmd": "pnpm tsc",
  "prTitleFormat": "[{KEY}] {summary}",
  "prBase": "main",
  "commitConvention": "conventional-no-scope",
  "coAuthorLine": "Co-Authored-By: Claude <noreply@anthropic.com>",
  "prFooter": "🤖 Generated with [Claude Code](https://claude.com/claude-code)",
  "conventionsDoc": "CLAUDE.md",
  "reviewModels": ["opus", "sonnet", "haiku"],
  "useCodex": true,
  "codexCmd": "codex",
  "reviewLoopCap": 4
}
```

## Ticket commands per provider

| Provider | `ticketViewCmd` | `ticketSearchCmd` |
|---|---|---|
| Jira, [acli](https://developer.atlassian.com/cloud/acli/) | `acli jira workitem view {KEY}` | `acli jira workitem search --jql "{QUERY}"` |
| Jira, [jira-cli](https://github.com/ankitpokhrel/jira-cli) | `jira issue view {KEY} --plain --comments 5` | `jira issue list --plain -q "{QUERY}"` |
| GitHub Issues | `gh issue view {KEY} --comments` | `gh issue list --search "{QUERY}"` |

`ticketCreateCmd`, used when `tackle-ticket` starts from a description with no ticket:

| Provider | `ticketCreateCmd` |
|---|---|
| Jira, acli | `acli jira workitem create --project {PROJECT} --type Task --summary "{summary}" --description-file {bodyFile} --json` |
| Jira, jira-cli | `jira issue create --no-input -p {PROJECT} -t Task -s "{summary}" --template {bodyFile}` |
| GitHub Issues | `gh issue create --title "{summary}" --body-file {bodyFile}` |

## Keys

| Key | Default | Meaning |
|---|---|---|
| `ticketProvider` | detected | `jira` or `github`. |
| `ticketViewCmd` | per provider | Fetches one ticket. `{KEY}` is the ticket key. |
| `ticketSearchCmd` | per provider | Finds a ticket from a description. `{QUERY}` is the search. |
| `ticketProject` | detected key prefix | Jira project key for new tickets (`{PROJECT}`). Unused for GitHub. |
| `ticketCreateCmd` | per provider | Creates a ticket when the work started without one. `{bodyFile}` is a temp file with the description and acceptance criteria. Omit it to never create tickets. |
| `baseBranch` | repo default | Branch to start from and diff against. |
| `branchNaming` | `{KEY}-{slug}` | New branch name. `{slug}` is a short kebab-case summary. |
| `quickfixNaming` | `quickfix-{slug}` | Branch name when there is no ticket. |
| `worktreeDir` | `../{repo}-worktrees` | Parent folder for worktrees, when the user opts in. |
| `testCmds` | detected | Run in every build iteration and after review fixes. A list. |
| `lintCmd` | detected | Run in every build iteration and after review fixes. |
| `typecheckCmd` | detected | Run in every build iteration and after review fixes. |
| `prTitleFormat` | `[{KEY}] {summary}` | PR title. |
| `prBase` | `baseBranch` | PR target branch. |
| `commitConvention` | detected | For example `conventional`, `conventional-no-scope`, `free`. |
| `coAuthorLine` | none | Appended to every commit message. |
| `prFooter` | none | Appended to every PR body. |
| `conventionsDoc` | `CLAUDE.md` | Where reviewers' convention excerpts come from. |
| `reviewModels` | `["opus","sonnet","haiku"]` | One reviewer subagent per model, each round. These are aliases: `/model` shows which release each one runs. Before adding `fable`, check in `/usage` that your account can use it: without access or usage credits, Claude Code can run another model in its place without saying so. |
| `useCodex` | `true` | Add the Codex CLI as a reviewer. |
| `codexCmd` | `codex` | Binary or full command for Codex, such as `npx -y @openai/codex@0.162.1`, or `codex -m <model>` to pick the model. Substituted as-is, so quote a path with spaces. |
| `reviewLoopCap` | `4` | Maximum review rounds before reporting what remains. |

Placeholders `{KEY}`, `{QUERY}`, `{PROJECT}`, `{bodyFile}`, `{slug}`, `{summary}` and `{repo}` are filled in at run time.
Older configs may have a `terseMode` key. It is ignored: terse output is always on for reviews.
