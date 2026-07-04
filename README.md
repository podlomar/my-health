# health

A personal, structured record of my health. The goal is rigorous progress, not
note hoarding. The structure is designed to enforce scientific discipline:
separate what is observed from what is believed, pre-register experiments, and
keep an audit trail.

## Design principles

1. **Facts and interpretation live in separate trees.** `symptoms/`, `vitals/`,
   and `labs/` hold raw observations. `hypotheses/` holds theories about those
   observations. Never edit a raw record to fit a current belief.
2. **Every intervention is a pre-registered n=1 experiment.** Prediction is
   written before the result. See `interventions/`.
3. **Every hypothesis carries evidence against it.** A hypothesis with no
   disconfirming evidence listed is not being tested, it is being defended.
4. **Git is the audit log.** Commit entries as they happen. History becomes a
   timestamped, tamper-evident record for free.
5. **Longitudinal data is machine-readable** (CSV/JSONL). Narrative is markdown.

## How to use it day to day

- Log symptoms daily in `symptoms/log.csv` using the fixed scales in
  `symptoms/catalog.md`.
- Drop new lab PDFs into `labs/raw/` and transcribe the numbers into
  `labs/results.csv`.
- When something notable happens, add a line to `timeline.md`.
- Before trying any supplement, protocol, or lifestyle change, create an
  intervention file from the template and fill in the prediction first.
- Before a doctor visit or an AI consult, generate a briefing from the
  templates in `reports/`.

## Current status snapshot

_Update this by hand every week or two. Keep it short. This is the "if you read
one thing" section._

- **Date of last update:** YYYY-MM-DD
- **Primary complaints:** (e.g. heavy fatigue, mild neurological symptoms)
- **Trend since last update:** better / stable / worse / mixed
- **Active hypotheses (top 3):** see `hypotheses/_index.md`
- **Running experiments:** see `interventions/_index.md`
- **Next scheduled appointment:**
- **Single most important open question:**

## Index

- `profile/` static facts about me: baseline, medications, history
- `timeline.md` append-only log of significant events
- `symptoms/` symptom definitions + daily log
- `vitals/` measured metrics over time
- `labs/` lab results (raw PDFs + transcribed values)
- `hypotheses/` the differential: competing theories with evidence and probabilities
- `interventions/` pre-registered experiments and their outcomes
- `appointments/` notes from each professional visit
- `research/` papers and summaries
- `reports/` generated briefings for doctors and AI models

## Privacy

This repo contains medical PII (full name, national ID on lab PDFs, detailed
health data). Keep it private or local-only. Consider encrypting data files with
git-crypt or age. Before pasting anything into a hosted AI model, strip
identifiers and prefer settings without training retention. See
`reports/README.md`.
