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
Quercus robur,45.2,-93.1,2020
Pinus sylvestris,,,2020
```

## Outputs

- Format: CSV written to stdout, with a header line.
- Columns: `species`, `total`, `coords`, `missing`.
- `total` = every row for that species (including rows without coordinates).
- `coords` = rows for that species with both `lat` and `lon` non-empty.
- `missing` = `total - coords`.
- Rows sorted by `total` descending; ties broken alphabetically by `species`.
- A species whose rows are all missing coordinates still appears, with `coords = 0`.
- Example of the exact output for the input above:

```
species,total,coords,missing
Quercus robur,2,2,0
Pinus sylvestris,1,0,1
```

## Constraints

- Language / runtime: Python 3.11+.
- Dependencies: standard library only (`csv`, `sys`); no pandas, no third-party packages.
- Interface: one executable file run as `python summarize.py <arquivo.csv>`. No importable API required.
- Environment: no network, no writing to disk, no environment variables. Must behave the same on
  Linux, macOS and Windows.
- Determinism: the same input produces the same output bytes, in the same order.

## Non-goals

- Does not validate taxonomy or correct species names: the `species` string is accepted as written.
- Does not detect or repair wrong coordinates (e.g. `lat=999`, |lon| > 180): only an empty `lat` or
  `lon` counts as missing.
- Does not plot maps or produce figures.

## Definition of done

From a fresh clone, with `sample.csv` next to the script:

```
$ cd exercises/01-specification/solution
$ python summarize.py sample.csv
species,total,coords,missing
Quercus robur,2,2,0
Pinus sylvestris,1,0,1
```

`sample.csv` is exactly:

```
species,lat,lon,year
Quercus robur,45.1,-93.2,2019
Quercus robur,45.2,-93.1,2020
Pinus sylvestris,,,2020
```

Done means: the output matches the block above byte for byte, exit code is 0, and nothing is written
to stderr.

## Failure modes

| Situation | Expected behaviour |
|---|---|
| Input file does not exist | exit 2; stderr `error: cannot open <path>`; nothing on stdout |
| Header is not `species,lat,lon,year` | exit 2; stderr `error: expected header species,lat,lon,year`; nothing on stdout |
| Row has the wrong number of columns | exit 2; stderr names the line number; nothing on stdout |
| `lat` or `lon` is not a number (`abc`) | exit 2; stderr names the line number; nothing on stdout |
| `lat` or `lon` is empty | not an error: counts in `total`, not in `coords` |
| Duplicate rows | counted twice; no de-duplication |
| CSV with header only, no rows | header line on stdout only; exit 0 |
