# Exercise 01 — Write a specification (no code)

**Objective:** learn to **specify before you generate**. In this exercise you write a spec and
**nothing else**. No code.

**Why:** the spec is the contract between your intent and the agent's work. A vague spec produces code
that is wrong in ways you cannot see. This is the single highest-leverage skill in the whole curriculum.

## Task

Pick the running example (or your own small task) and write its specification using
[`templates/SPEC_TEMPLATE.md`](../../templates/SPEC_TEMPLATE.md):

> **`occurrence-summary`** — given a CSV of species occurrences with columns `species,lat,lon,year`,
> produce a per-species count and flag rows with missing coordinates.

Prompt Hermes to **draft the spec with you, then stop** — for example:

> I want to build `occurrence-summary`. Do **not** write code. First write a specification: goal,
> inputs (with a tiny example), outputs, constraints, non-goals, definition of done, and failure modes.
> Then stop and wait for my edits.

Then **edit it as the human**: strengthen the non-goals, make the definition of done observable, and
list the failure modes you actually care about. Save it as `SPEC.md` in this folder.

## Deliverable

`exercises/01-specification/SPEC.md` with, at minimum:

- Goal (one sentence), for whom.
- Inputs/outputs with a **3-line example** of real CSV.
- Constraints (language, no extra deps, offline, etc.).
- **Non-goals** (at least three).
- **Definition of done**: the exact command and expected output that proves it works.
- **Failure modes**: bad input, missing file, unparsable rows, duplicate rows.

## How it is reviewed

A reviewer reads only your spec and answers:

- Can they predict, without seeing code, what the program will do and print?
- Are the non-goals and the definition of done specific enough to be checked?

## Stretch

Write a second, *worse* version (vague goal, no non-goals) and note, in two lines, how a given agent
could satisfy the vague spec while violating your intent. This teaches you why specs matter.
