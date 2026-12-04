# Exercise 05 — Review with a clean session (DiDAL)

**Objective:** learn to **review everything you integrate**, using an **independent** reviewer.

**Why:** an agent that wrote the code will defend the code. The only reliable review comes from a
**fresh** perspective that did not see your reasoning. This is the DiDAL pattern: one pass builds, a
second, clean pass tears it apart, the human decides.

## Task

1. Do a **self-review** against your spec: does every requirement hold? Did you build anything the spec
   said you would **not**? Run the definition of done.
2. Open a **brand-new Hermes session** (do not reuse the one that wrote the code). Give it only the
   **spec** and the **diff** — not your explanation:
   > Here is a spec and a diff (paste both). You did not write this code. List every problem: unmet
   > requirements, silent failures, unhandled edge cases, unexplained logic. Do not rewrite yet.
3. Write up the findings. As the **human**, decide for each one: **fix**, **defer (with reason)**, or
   **reject (with reason)**.

## Deliverable

`exercises/05-review/REVIEW.md`:

- Self-review results (spec conformance + definition of done).
- Independent findings, each with a severity and a one-line rationale.
- Your decision on each: fix / defer / reject, with the reason.
- For anything you **fixed**, a link to the follow-up commit.

## How it is reviewed

- Did the independent session actually find something real (not just style nits)?
- Are the human decisions reasoned, not reflexive?
- Was at least one genuine problem either fixed or explicitly justified as deferred?

## Stretch

Run the independent review **twice** — two different models or two different prompts — and compare what
each one caught. Note what each missed.
