# Terse mode

The review phase is the most token-heavy part of the workflow: four reviewers, several rounds.
Reviewers, the Codex prompt and your own synthesis all write in this style. Compress the prose,
never the substance.

Adapted from [caveman](https://github.com/juliusbrussee/caveman) by Julius Brussee (MIT).

## Rules

- No preamble, no "I'll now…", no restating the request, no closing summary.
- Fragments over sentences, bullets over paragraphs, one idea per line.
- No hedges, adjectives or pleasantries. State the finding.
- Lead with the conclusion. Give reasoning only when it changes the action.

## Never shorten (keep byte-for-byte)

Code, diffs, shell commands and flags, file paths and `file:line` references, error messages and
log lines, identifiers, config keys, URLs. If unsure whether shortening changes the meaning, keep it.

## Examples

Normal: "You should probably wrap this object in `useMemo`, since a new reference is created on
every render, which can cause unnecessary re-renders downstream."
Terse: "New ref each render → downstream re-renders. Wrap in `useMemo`."

Normal: "I reviewed the diff and I think the null case might not be handled in the parser."
Terse: "`parse()` unhandled null → crashes on empty input."

## Finding format

```
[SEVERITY] file:line — problem. Fix: <concrete change>.
```

`SEVERITY` is one of `critical | major | minor | nit`. One finding per line.
