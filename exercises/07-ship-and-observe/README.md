# Exercise 07 — Ship it and measure it

**Objective:** **ship something small and honest**, and instrument it so you can tell it works.

**Why:** software that cannot be reproduced is not finished. A short README, a license, and an
observable metric turn "it works on my laptop" into "it works, and here is how you know".

## Task

1. Write a **README** for your tool: what it is, how to run it, what it needs.
2. Add a **license** (MIT for code is fine) and a **reproducibility note**: the exact command(s) that
   reproduce the output from a fresh clone.
3. Emit at least one **observable metric or summary** when the tool runs — for example
   `metrics.json` with `{rows_in, rows_flagged, species_count}`.
4. From a **fresh clone** (or a clean directory), run your one-command check and your tool, and confirm
   the metric matches what you expect.

## Deliverable

- `exercises/07-ship-and-observe/README.md` (usage + reproducibility).
- `exercises/07-ship-and-observe/metrics.json` produced by the tool on the sample.
- A short note confirming the fresh-clone run reproduces the metric.

## How it is reviewed

- Does a fresh clone + README reproduce the output?
- Is the metric meaningful (not a placeholder), and does it change when the input changes?
- Are secrets and large data kept out of the repo?

## Stretch

Take the tool you built and describe, in five lines, the **next honest iteration** you would do — and
write it as a new spec fragment. Then stop. (Knowing where to stop is part of the skill.)

---

You have completed the loop: **specify → design → model data → build → review → check → ship → observe.**
That loop is the whole course. Now apply it to your own research software.
