# 2. The Full Software Development Lifecycle

This is the loop the exercises walk you through, end to end. It is general: it applies to a
three-line script and to a lab-scale pipeline. The point is not to do every step heavily — it is to
**never skip a step silently**.

```
specify → design → model data → build in pieces → review → quality gate → ship → observe → iterate
             ▲                                                                              │
             └───────────────────────────── (feedback) ─────────────────────────────────────┘
```

---

## 1. Specify

Produce a **spec** before any code. Use `templates/SPEC_TEMPLATE.md`.

- **Goal** in one sentence: what problem, for whom.
- **Inputs / outputs**: types, formats, examples. A tiny sample of real input beats a paragraph.
- **Constraints**: environment, no external dependencies you cannot install, runtime budget, offline?
- **Non-goals**: what this explicitly does *not* do (this prevents scope creep — the #1 student trap).
- **Definition of done**: the observable check that proves it works (a command, an expected output, a
  test that passes).
- **Failure modes**: what happens on bad input, missing file, network down.

Exit condition: a reviewer can read the spec and predict what the code will do.

## 2. Design

Decide the **structure** and record the risky decisions. Use `templates/ADR_TEMPLATE.md`.

- **Architecture:** how is it split? What are the modules/units and the boundaries between them?
- **Options with pros/cons:** present at least two approaches and the trade-offs. The human picks.
- **ADR** for each non-trivial decision: Context → Decision → Consequences (positive, negative,
  follow-ups).
- **Fail closed:** where do errors land? Which failures are fatal vs. recoverable?

Exit condition: you can draw the structure on a whiteboard and explain each boundary.

## 3. Model the data first

The data model is the part that is expensive to change later.

- Define the shape of the data **before** building on top of it: columns, types, units, keys,
  missing-value policy.
- State the **assumptions**: units, coordinate systems, time zones, encodings, sample vs. population.
- State the **invariants** the data must satisfy (e.g. "one row per occurrence", "no duplicate ids").
- For scientific data, record **provenance**: where it came from, when, and under what license.

Exit condition: a reviewer agrees the data model *before* code depends on it.

## 4. Build in pieces

Implement in **small, directed steps**, one logical unit per commit.

- Feed the agent the **minimum context** for each step.
- Each commit should be reviewable on its own, with a message saying what and why.
- Prefer a boring, obvious implementation you can explain over a clever one you cannot.

Exit condition: the code runs on the spec's examples and each step is a clean commit.

## 5. Review

Two reviews, always:

- **Self-review against the spec:** does it meet every stated requirement — and nothing the spec said
  it would *not* do? Run the "definition of done".
- **Independent review (DiDAL):** open a **clean** agent session (or ask a colleague) and give it the
  diff and the spec — *not* your reasoning. Ask: what is wrong here? What will fail? What is
  unexplained? Produce a `REVIEW.md` with findings.
- **The human decides** which findings to fix.

Exit condition: a `REVIEW.md` exists, and each finding is resolved or explicitly deferred.

## 6. Quality gate

Make "it works" **checkable**, not hoped-for.

- For code: a linter / formatter and at least one automated test that fails if the behaviour breaks.
- Keep the checks cheap enough to run on every change.
- Tests assert **behaviour**, not implementation details.

Exit condition: one command runs the checks and exits non-zero on failure.

## 7. Ship

Package something small and honest.

- A short README: what it is, how to run it, what it needs.
- A version and a license.
- A reproducibility note: exact command(s) to reproduce the result.
- **Never** commit secrets, large data, or local paths that only exist on your machine.

Exit condition: a fresh clone + the README reproduces the result.

## 8. Observe

Instrument enough to know it is working **with real use**.

- Log a **metric** (counts, timings, error rates) or produce a small summary output.
- Make failures visible: a clear error message beats a silent wrong answer.
- Keep the cost of running it visible (how many calls, how many tokens, how long).

Exit condition: you can answer "is it working, and how do I know?" with data.

## 9. Iterate

Feed what you learned back into the **spec**, not just the code.

- Update the spec and the ADRs when reality differs from the plan.
- If a decision was wrong, write a new ADR that supersedes the old one (don't quietly delete it).
- The loop is the point. A good project is many honest, small iterations.

---

## Checklist (copy into each exercise)

- [ ] Spec exists, with non-goals and a definition of done
- [ ] Structure agreed; decisions recorded as ADR(s)
- [ ] Data model defined before code depends on it
- [ ] Built in small commits, each reviewable
- [ ] Self-review + independent review done; `REVIEW.md` written
- [ ] A check that fails when behaviour breaks
- [ ] README + license; reproduces from a fresh clone
- [ ] At least one observable metric or summary
- [ ] Spec/ADRs updated with what was learned

Previous: [1. The Principles](01-principles.md) · Next: [3. Working with Hermes](03-working-with-hermes.md) →
