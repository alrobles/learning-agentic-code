# Exercise 03 — Model the data first

**Objective:** learn to define the **data model before** building on top of it.

**Why:** the data model is the part that is most expensive to change later. For scientific work it is
also where silent errors hide: wrong units, duplicate records, imputed values treated as real. Getting
this right early is most of the battle.

## Task

Take the running example's input (`species,lat,lon,year`) and write its data model.

1. Ask Hermes to draft a data model, then **you** tighten it.
2. Decide and write down:
   - Each field: type, units, allowed range, required/optional.
   - **Keys / uniqueness** — what makes a row unique? What happens on duplicates?
   - **Missing-value policy** — how are blanks handled? (Here: rows with missing coords are *flagged*,
     not dropped — say so explicitly.)
   - **Invariants** — properties that must always hold.
   - **Provenance** — where the data comes from and under what terms.
3. Include a **tiny sample** (3–5 rows) as a fixture (`sample.csv`) — small enough to commit.

## Deliverable

- `exercises/03-data-model/docs/data-model.md`
- `exercises/03-data-model/sample.csv` (3–5 rows, including one row with missing coordinates)

## How it is reviewed

- Are units and missing-value rules explicit?
- Do the invariants actually hold for the sample?
- Is the sample small and does it exercise the interesting edge case (missing coords)?

## Stretch

For each invariant, write the single check that would catch a violation (one line each). You will turn
one of these into a real test in Exercise 06.
