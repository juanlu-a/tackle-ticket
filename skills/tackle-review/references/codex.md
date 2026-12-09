# Codex reviewer

Codex is the one reviewer from a different vendor, which is the point: it is trained differently
from the Claude models, so its blind spots differ too. It runs as a plain shell call, in read-only
sandbox mode, in the same turn as the model reviewers.

## The call

Write the prompt to `<scratch>/codex-prompt.txt` with your file-writing tool, never with `echo`
or an unquoted heredoc, then run:

```bash
rm -f <scratch>/codex-review.txt
perl -e 'alarm shift; exec @ARGV' 1800 {codexCmd} exec -c model_reasoning_effort=high -s read-only --skip-git-repo-check -o <scratch>/codex-review.txt - < <scratch>/codex-prompt.txt > <scratch>/codex-console.log 2>&1
```

The prompt file:

```
Review this diff. Report findings only — do NOT edit files. Terse: one finding per line as [severity] file:line — problem. Fix: change. Severity = critical|major|minor|nit; output NO FINDINGS if clean.

INTENT: <ticket + acceptance criteria, or what the change should do>
CONVENTIONS: <excerpt>
DIFF:
<the diff>
```

- `{codexCmd}` is the config value (default `codex`). It can be a path or a full command, such as
  `npx -y @openai/codex@<version>` when the `codex` on PATH is too old for the account.
- **The prompt goes through a file on stdin (`-`), never inside a quoted argument.** A diff can
  contain backticks or `$(...)`, which the shell would run inside double quotes.
- `-c model_reasoning_effort=high`: without it, `codex exec` can run with reasoning off, which
  makes for a shallower review. To pick the model too, put it in `codexCmd` (`codex -m <model>`),
  and check the console's `model:` line once: an old CLI ignores `-m` placed before `exec`.
- `perl -e 'alarm shift; exec @ARGV' 1800`: a 30-minute deadline that works on macOS, which has no
  `timeout`. At high effort a large diff can take longer than a 10-minute foreground limit, so run
  the call in the background and wait for its completion notice. A first `npx` run also
  downloads the package before it reviews.
- `<scratch>` is a temp directory (the session scratchpad if there is one).

## Traps, and why each line is there

- **Stdin from the prompt file**: with stdin left open (no redirect), `codex exec` waits on it
  until the deadline.
- **`rm -f` first**: keeps a previous round's file from being read as this round's result.
- **Console to a log file**: Codex echoes the whole prompt and diff to the console. Keep it out of
  context. On failure, show only its `ERROR:` lines or its last ~20 lines.
- **Read the `-o` file, never the console.** The echoed prompt itself contains `NO FINDINGS` and the
  finding format, so the console always looks like a review.

## Failure

- If `codexCmd` starts with the bare command `codex` and it is not on PATH, skip Codex silently.
  The model reviewers still run.
- Codex **failed** if it exits non-zero, hits the deadline (the shell reports `Alarm clock`, exit
  142), the command is not found, or the `-o` file is
  missing, empty, or has neither finding lines nor `NO FINDINGS`.
- An `ERROR:` line on the console is **not** a failure by itself: Codex also logs non-fatal errors
  (for example an MCP server that didn't start) and still reviews.
- On failure, do not retry, in this round or later ones. Drop Codex for the rest of the loop, show
  its error line in the synthesis, and suggest re-running `tackle-setup` to re-detect `codexCmd`.
  A pinned CLI can fall behind the account's default model
  (`model is not supported when using Codex with a ChatGPT account`).
- **Never call a round clean without saying Codex didn't run.**
