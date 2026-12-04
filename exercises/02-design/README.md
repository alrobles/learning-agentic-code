# Exercise 02 — Design the structure + an ADR

**Objective:** learn to **design the structure before building**, and to record decisions.

**Why:** structure is the expensive-to-change part. Two systems can pass the same tests and differ
wildly in how well they can grow. And if you don't record *why* you chose something, you lose the
reasoning the moment you forget it.

## Task

Given your approved `SPEC.md` from Exercise 01:

1. Ask Hermes to propose **two ways to structure** the code — for example a single script vs. a small
   package (`data.py`, `summarize.py`, `cli.py`) — with the **pros and cons** of each. No code yet.
2. As the human, **choose one** and say why.
3. Write an **ADR** for that choice using [`templates/ADR_TEMPLATE.md`](../../templates/ADR_TEMPLATE.md).

## Deliverable

`exercises/02-design/ADR-001-structure.md`:

- **Context** — what forced a decision (link the spec).
- **Decision** — the structure you chose, with the module boundaries.
- **Consequences** — positive, negative, and follow-ups (including how it fails).
- **Alternatives considered** — the option you rejected and why.

## How it is reviewed

- Is the chosen structure justified against a real alternative (not a strawman)?
- Could a new contributor read the ADR and understand the boundaries and the *why*?

## Stretch

Draw the structure as an ASCII diagram (boxes + arrows) inside the ADR and label each boundary with what
crosses it.
