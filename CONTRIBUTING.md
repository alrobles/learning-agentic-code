# Contributing

This is a **teaching repo**: you contribute by doing the exercises and opening pull requests so your work
gets reviewed — the same loop real projects use.

## Workflow

1. **Fork** the repo (or create a branch if you have write access):
   `git checkout -b ex04-yourname`
2. Do one exercise from `exercises/`.
3. **Commit per logical unit**; write messages that say what and why:
   ```
   feat(ex04): flag rows with missing coordinates

   Percent done from ex03 data-model: rows with blank lat/lon are reported,
   not dropped. Adds the flag column and one test.
   ```
4. **Open a pull request.** In the description, state:
   - Which exercise, and what you produced.
   - What you verified **and how** (the command + output).
   - Anything you skipped, and why.
5. You will be reviewed against [`templates/REVIEW_CHECKLIST.md`](templates/REVIEW_CHECKLIST.md).
   Iterate until it passes.

## Expectations

- **Spec first.** No code without a spec for the exercise.
- **Design first.** Structures and non-trivial decisions get an ADR.
- **Independent review.** Use a **clean** agent session (DiDAL) and include its findings plus your
  decisions on them.
- **One fact, one source.** Verified notes win over prose; unverified statements are labelled.
- **The human decides.** You accept or reject each finding explicitly.

## What gets a PR closed

- Committing secrets, keys, tokens, or large data.
- A "test" that can only pass (it does not fail when the behaviour breaks).
- A claim of a result you did not reproduce (no command + output).
- Skipping a step silently (skipping **with a stated reason** is fine).

## Style

- Markdown for docs; keep files focused and short.
- Python: `ruff` clean; prefer stdlib over new dependencies.
- English for code, comments, and commits.

## Questions

Open an issue with your question, or ask in your PR description. A clarifying question is cheaper than a
wasted review cycle.
