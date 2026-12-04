# Exercises

Hands-on, numbered tasks. **Do them in order** — each one uses the output of the previous. You drive
Hermes; the exercises are the scaffolding for the [full development lifecycle](../docs/02-lifecycle.md).

> **Each exercise has a matching GitHub issue** labeled `start-here` (plus a course map at
> [issue #1](https://github.com/alrobles/learning-agentic-code/issues/1)). Work the issue, open a PR
> with `Closes #<issue>`, and get reviewed. That is the loop.

## How exercises work

1. Create a branch: `git checkout -b ex04-yourname` (or fork the repo).
2. Do the task in that exercise's folder.
3. Produce the **deliverable** named in the exercise's `README.md`.
4. Open a **pull request**. It is reviewed against [`templates/REVIEW_CHECKLIST.md`](../templates/REVIEW_CHECKLIST.md).
5. Iterate until the checklist passes.

You may do more than asked, but never less. If you skip a step, say so and say why — silent skips fail
the review.

## The exercises

| # | Exercise | You produce |
|---|----------|-------------|
| [00](00-setup/README.md) | Setup & first contact | `notes/setup.md` |
| [01](01-specification/README.md) | Write a specification (no code) | `SPEC.md` |
| [02](02-design/README.md) | Design the structure + an ADR | `ADR-001-*.md` |
| [03](03-data-model/README.md) | Model the data first | `docs/data-model.md` |
| [04](04-build-in-pieces/README.md) | Build it in small steps | code + clean commit history |
| [05](05-review/README.md) | Review with a clean session (DiDAL) | `REVIEW.md` |
| [06](06-quality-gate/README.md) | Add a check that fails on break | a passing test + checks |
| [07](07-ship-and-observe/README.md) | Ship it and measure it | README + `metrics.json` |

## The running example

Exercises 01–07 all work on the **same small tool**:

> **`occurrence-summary`** — given a CSV of species occurrences with columns
> `species,lat,lon,year`, produce a per-species count and flag rows with missing coordinates.

It is small enough to finish in an afternoon and real enough to teach every step. You may pick a
different small task if you prefer (e.g. species richness per grid cell, a monthly presence count) —
but keep it small, and keep it the *same* task across 01–07.

## Rules

- **No secrets, no large data in git.** A tiny sample (a handful of rows) is fine; real datasets are not.
- **Commit per logical unit**, with a message saying what and why.
- **The human decides.** If Hermes proposes something, you accept or reject it explicitly.
