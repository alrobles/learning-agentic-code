# Exercise 04 — Build it in small steps

**Objective:** learn to **direct the agent in small, context-rich steps** — not one monolithic prompt.

**Why:** a step you cannot review is a step you cannot trust. Small commits with clear messages are how
a project stays understandable as it grows — and how you and the agent stay honest about what changed.

## Task

Implement your agreed design (Exercise 02) against your spec (Exercise 01) and data model (Exercise 03).

- Feed Hermes the **minimum context** for each step: the spec, the ADR, the data model — not everything.
- Implement in **small, separate steps**. One logical unit per commit. Suggested breakdown:
  1. Read + parse the CSV (with the missing-value rule from the data model).
  2. Compute the per-species count.
  3. Flag rows with missing coordinates.
  4. Print the summary.
- Commit after **each** step, message saying what and why.

## Deliverable

- Working code under `exercises/04-build-in-pieces/` that runs on `sample.csv`.
- A **clean commit history** — several small commits, not one big one.

## How it is reviewed

- Does the code match the spec's definition of done?
- Is each commit a single logical change with a meaningful message (`git log --oneline`)?
- Would a reviewer understand the change from the commit **without** reading the whole diff?

## Stretch

Ask Hermes to implement one step *badly on purpose* (no missing-value handling), then review the diff
yourself and explain, in two lines, exactly what would go wrong in a real dataset.
