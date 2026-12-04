# Review Checklist

Use this to review a pull request in this repo — and to review your own work before submitting.
Every item is a yes/no; a "no" is a finding, not a failure. Copy this into your `REVIEW.md` and fill it.

## Specification

- [ ] A spec exists and precedes the code.
- [ ] Goal, inputs, outputs, non-goals, and definition of done are present.
- [ ] The definition of done is **observable** (a command + expected output).
- [ ] The code does nothing the spec said it would **not** do.

## Design

- [ ] The structure is agreed and the boundaries are named.
- [ ] Non-trivial decisions are recorded as ADR(s), with a real alternative considered.
- [ ] Failure behaviour is decided (fail closed where it matters).

## Data

- [ ] The data model is defined before the code depends on it.
- [ ] Units, missing-value rules, and invariants are explicit.
- [ ] Provenance is recorded (source, date, terms) for real data.

## Build

- [ ] Changes are small and each commit is a single logical unit.
- [ ] Commit messages say what and why.
- [ ] The code is explainable in plain language. If not, it is flagged.

## Review

- [ ] A self-review against the spec was done.
- [ ] An **independent** review (clean agent session or colleague) was done — with the spec and diff,
      not the author's reasoning.
- [ ] Each finding has a decision: fixed / deferred (with reason) / rejected (with reason).

## Quality gate

- [ ] A check exists that **fails when behaviour breaks** — and a reviewer confirmed it fails.
- [ ] The check runs cheaply and asserts behaviour, not implementation.

## Ship

- [ ] README + license present; a fresh clone reproduces the result.
- [ ] No secrets and no large data committed.
- [ ] At least one observable metric/summary is produced.

## Overall

- [ ] The human made the accept/reject decision, explicitly.
- [ ] Anything unverified is labelled as such (not stated as fact).
