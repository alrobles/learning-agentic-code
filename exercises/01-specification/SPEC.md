# SPEC: occurrence-summary

## Goal

Given a CSV of species occurrences with columns `species,lat,lon,year`, print a per-species count of
records and the number of records missing coordinates, so that an ecologist can check coverage and
coordinate quality of a dataset before analysing it.

## Inputs

- Format: a CSV file, passed as a path on the command line (parsed with the stdlib `csv` module; no
  pandas, no dataframe in the API).
- Fields: `species` (str), `lat` (float), `lon` (float), `year` (int).
- Example (3 lines of real CSV):

```
species,lat,lon,year
Quercus robur,45.1,-93.2,2019
Pinus sylvestris,,,2020
Betula pendula,45.4,-93.5,2019
```

## Outputs

- Format: CSV written to stdout, with a header line.
- Columns: `species`, `total`, `coords`, `missing`.
- Rows sorted by `total` descending; ties broken alphabetically by `species`.
- A row whose `lat` or `lon` is empty is **not** counted in `total`; it is counted only in `missing`.
- Example of the exact output for the input above:

```
species,total,coords,missing
Betula pendula,1,1,0
Quercus robur,1,1,0
Pinus sylvestris,0,0,1
```

## Open questions

- `TBD` `total` and `coords` are now identical by construction (a row without coordinates counts in
  neither). Keep both columns, or drop one?
- `TBD` Does a species whose rows are *all* missing coordinates appear in the output (as
  `0,0,n`), as `Pinus sylvestris` does above?
- `TBD` Exit code and message to stderr when the file is missing or the header does not match.
