# SPEC: &lt;name&gt;

> Fill this in **before** writing any code. Keep it to one page. If it needs two pages, the task is too
> big — split it.

## Goal

&lt;One sentence: what it does, for whom.&gt;

## Inputs

- Format: &lt;e.g. CSV&gt;
- Fields: &lt;e.g. species (str), lat (float), lon (float), year (int)&gt;
- Example (3 lines of real input):

```
species,lat,lon,year
Quercus robur,45.1,-93.2,2019
...
```

## Outputs

- Format and shape (e.g. a table, a JSON file, stdout).
- An example of the exact output for the example input above.

## Constraints

- Language / runtime: &lt;e.g. Python 3.11+, stdlib only&gt;
- Environment: &lt;offline? OS? memory/time budget?&gt;
- Dependencies: &lt;list, or "none"&gt;

## Non-goals

&lt;At least three things this explicitly does NOT do. This is the most important section — it is what
stops scope creep.&gt;

- Does not ...
- Does not ...
- Does not ...

## Definition of done

&lt;The exact command and the expected output that proves it works.&gt;

```
$ python summarize.py sample.csv
&lt;expected output&gt;
```

## Failure modes

| Situation | Expected behaviour |
|---|---|
| Input file missing | ... |
| Bad/unparsable row | ... |
| Missing coordinates | ... |
| Duplicate rows | ... |

## Open questions

&lt;Anything still undecided. Mark as `TBD`.&gt;
