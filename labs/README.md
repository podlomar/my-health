# labs

## Structure

- `raw/` original lab PDFs, named `YYYY-MM-DD_<panel>.pdf`. Never edit these.
  They are the source of truth and contain PII.
- `results.csv` transcribed numeric values so you can trend and analyze them.

## results.csv schema

Columns: `date, panel, test, value, unit, ref_low, ref_high, flag, source_file`

- `date` collection date YYYY-MM-DD
- `panel` grouping: CBC, thyroid, vitamins, inflammation, lyme, metabolic, etc.
- `test` snake_case test name
- `value` the result
- `unit` as reported by the lab
- `ref_low` / `ref_high` the lab's reference range for that test. Ranges differ
  by lab and method, so record the range printed on *that* report, not a generic one.
- `flag` blank if normal, else L / H / abnormal
- `source_file` filename in `raw/` this came from

## Why transcribe at all

The PDF is authoritative, but numbers trapped in PDFs cannot be plotted or
trended. Transcribing lets you see, for example, ferritin drifting down over a
year. Double-check every transcription against the PDF. A wrong number here is
worse than no number.

## Suggested initial workup

Given nonspecific fatigue plus mild neurological symptoms, a broad first pass is
more informative than a narrow Lyme-only test. Discuss with a clinician, but the
common differential-narrowing panel includes: full blood count, ferritin/iron
studies, TSH plus free T4, vitamin D (25-OH), vitamin B12 and folate, CRP, basic
metabolic panel, HbA1c. For Lyme specifically, standard practice is two-tier
serology (ELISA, then immunoblot if positive or equivocal) rather than
alternative-lab panels that tend to over-diagnose.
