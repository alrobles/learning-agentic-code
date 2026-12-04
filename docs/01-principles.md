# 1. The Principles

> **Generated code is no longer the scarce thing.**
> Anyone — or any agent — can produce code. What is scarce, and what the market and science actually
> pay for, is the ability to **direct** that production: to specify it well, design it well, review it
> well, and be accountable for the result. This curriculum teaches exactly that.

These principles are a **general, synthesized** version of the production philosophy used across a
real research software portfolio. They are deliberately tool-agnostic: they apply whether you drive
Hermes, another agent, or just yourself. Hermes is simply the first agent we teach them with.

---

## The four principles

### Principle 1 — Specify before you generate

*Spec-driven development.*

Define the **contract** — the requirements, inputs, outputs, constraints — **before** generating code,
content, or artifacts. No "generate first, clarify later".

- The spec is the interface between your intent and the agent's work. If the spec is vague, the code
  will be wrong in ways you cannot see.
- A spec answers: what does it do, what does it take, what does it return, what does it *not* do,
  and how will you know it worked?

### Principle 2 — Design the structure before you build

*Architecture first; the human decides.*

Propose how to **structure** the project — and lay out the options with their **advantages and
disadvantages**. The human puts the judgment.

- Record non-trivial decisions as an **ADR** (Architecture Decision Record): context, decision,
  consequences. Later you will not remember *why*, and the ADR will.
- Agree on the **data model before** building on top of it. The data model is the hard part; get it
  aligned first.

### Principle 3 — Direct the agent in manageable pieces

*Small steps, rich context.*

Generate **in pieces**, following the design you agreed on. Decompose big work into small, directed
steps. No monolithic prompts.

- Each step should be reviewable on its own. If a step is too big to review, it is too big.
- Give the agent the **minimum context** it needs for the step — not everything you know.

### Principle 4 — Review everything you integrate

*Design for failure. Explainability. Independent review.*

- **Design for failure:** ask "what happens if something unexpected arrives?" before you ship. Systems
  that touch files, networks, or external data *will* fail; decide now how they fail *closed*.
- **Explainability:** if you cannot explain this code to another person, do not integrate it. If it
  cannot be explained in plain language, it is not understood — by you either.
- **Independent review (the DiDAL pattern):** have a **second, clean** agent session (or a colleague)
  review the work. One intelligence reviews the other. **The human decides at the end.**

---

## Derived operating rules

- **The human decides at the end.** Agents propose and review; you accept and own the result.
- **Cost with judgment.** Do not burn expensive tokens on what a cheap model, a local script, or a
  single `grep` can do. Escalate model size only when the task earns it.
- **Commit discipline.** Commit each **logical unit** of work, with a message that says what and why.
- **One fact, one source.** When a document and a verified note disagree, the **verified** one wins.
  Mark anything unverified as `(unverified, <date>)` rather than stating it as true.

---

## Why this matters for a scientist

The same forces that make code cheap also make **software quality** fragile: it is now trivial to
produce code that *looks* right and is subtly wrong. For a scientist, the danger is not the compiler —
it is a pipeline that silently drops records, a model that "works" on the wrong data, a number that
cannot be reproduced.

The four principles above are, fundamentally, a **scientific method applied to software**: state your
model, design the test, run it, and check it independently. That is why they transfer directly to
ecology, evolution, and any data-driven science.

Next: [2. The Full Development Lifecycle](02-lifecycle.md) →
