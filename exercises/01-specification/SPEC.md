# SPEC: occurrence-summary

## Goal

Given a CSV of species occurrences with columns `species,lat,lon,year`, print a per-species count of
records and the number of records missing coordinates, so that an ecologist can check coverage and
coordinate quality of a dataset before analysing it.
