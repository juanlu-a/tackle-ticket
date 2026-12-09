# Codex reviewer

Codex is the one reviewer from a different vendor, which is the point: it is trained differently
from the Claude models, so its blind spots differ too. It runs as a plain shell call, in read-only
sandbox mode, in the same turn as the model reviewers.

## The call

Write the prompt to `<scratch>/codex-prompt.txt` with your file-writing tool, never with `echo`
or an unquoted heredoc. Write this script to `<scratch>/codex-run.sh` the same way, then run
`bash <scratch>/codex-run.sh` in the background and wait for its completion notice:

```bash
set -m
rm -f <scratch>/codex-review.txt
{codexCmd} exec -c model_reasoning_effort=high -s read-only --skip-git-repo-check -o <scratch>/codex-review.txt - < <scratch>/codex-prompt.txt > <scratch>/codex-console.log 2>&1 &
pid=$!
( sleep 1800; kill -TERM -- -$pid; sleep 10; kill -KILL -- -$pid ) 2>/dev/null &
watchdog=$!
wait $pid; rc=$?
kill -- -$watchdog 2>/dev/null
echo "exit=$rc"
exit "$rc"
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
- **The 30-minute watchdog.** At high effort a large diff can take longer than a 10-minute
  foreground limit, and a first `npx` run also downloads the package first, so the script runs in
  the background with its own deadline. `set -m` gives Codex its own process group, so the
  watchdog stops Codex and anything `npx` started, not just the launcher. macOS has no `timeout`,
  and zsh can't do this in a script, so run it with `bash`. `{codexCmd}` is parsed by the shell, so
  a value such as `CODEX_HOME=/path codex` works.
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
- Codex **failed** if it exits non-zero, hits the deadline (the script prints `exit=143`, or `exit=137` if Codex ignored the first stop
  signal), the command is not found, or the `-o` file is
  missing, empty, or has neither finding lines nor `NO FINDINGS`.
- An `ERROR:` line on the console is **not** a failure by itself: Codex also logs non-fatal errors
  (for example an MCP server that didn't start) and still reviews.
- On failure, do not retry, in this round or later ones. Drop Codex for the rest of the loop, show
  its error line in the synthesis, and suggest re-running `tackle-setup` to re-detect `codexCmd`.
  A pinned CLI can fall behind the account's default model
  (`model is not supported when using Codex with a ChatGPT account`).
- **Never call a round clean without saying Codex didn't run.**
