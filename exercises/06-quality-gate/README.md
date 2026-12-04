# Exercise 06 — Add a check that fails on break

**Objective:** make "it works" **checkable**, not hoped-for.

**Why:** a test that can only pass is decoration. The value of a check is that it **fails when the
behaviour breaks**. This is the difference between a claim and evidence.

## Task

1. Add **at least one automated test** that asserts the tool's behaviour on the sample — including the
   **missing-coordinate** edge case from your data model.
2. Add a **linter/formatter** (for Python, `ruff`) and make it clean.
3. Provide **one command** that runs all checks and **exits non-zero** on failure (a small `check.sh`,
   or a Makefile/`just` target).
4. Prove it works: break the code on purpose, show the check fail, then fix it and show it pass.

## Deliverable

- The test file(s) under `exercises/06-quality-gate/`.
- A failing→passing demonstration in `exercises/06-quality-gate/check-evidence.md` (commands + outputs).
- A one-command check script (e.g. `check.sh`).

## How it is reviewed

- Does the test fail if the behaviour is broken? (Reviewers will break it and check.)
- Is the check cheap enough to run on every change?
- Does it assert **behaviour**, not implementation details?

## Stretch

Add a check for each invariant you wrote in Exercise 03. Keep each one a few lines.
