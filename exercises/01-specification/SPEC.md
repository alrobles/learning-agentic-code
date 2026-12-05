# SPEC: occurrence-summary

## Goal

Given a CSV of species occurrences with columns `species,lat,lon,year`, print a per-species count of
records and the number of records missing coordinates, so that an ecologist can check coverage and
coordinate quality of a dataset before analysing it.

## Inputs

- Format: a dataframe of species occurrences (in-memory table), not a file path.
- Fields: `species` (str), `lat` (float), `lon` (float), `year` (int).
- Example (3 lines of real CSV, which is what the dataframe is loaded from):

```
species,lat,lon,year
Quercus robur,45.1,-93.2,2019
Pinus sylvestris,,,2020
Betula pendula,45.4,-93.5,2019
```

## Outputs

- Format: a table, one row per species (written to stdout).
- Columns: species name, total number of occurrences, total number of coordinates, total number of
  missing coordinates.
- Example of the exact output for the input above:

```
species            total  coords  missing
Betula pendula         1       1        0
Pinus sylvestris       1       0        1
Quercus robur          1       1        0
```

## Open questions

- `TBD` Input unit: the text says "a dataframe", the running example says "a CSV file". Does
  `summarize.py` take a path and build the frame (stdlib `csv`), or does the summary live as a
  function over a dataframe (needs pandas)?
- `TBD` Sort order of the output rows (alphabetical, as illustrated, or by total descending).
- `TBD` Output rendering: fixed-width text as illustrated, or CSV with a header line.
- `TBD` Does a row with missing coordinates still count in "total number of occurrences"?
