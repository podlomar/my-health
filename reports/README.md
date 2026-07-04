# reports

Generated briefings assembled from the rest of the repo. Two audiences, two
templates, one source of truth.

- `doctor-briefing-template.md` tight, objective, respects a short appointment.
- `ai-consult-template.md` fuller context for discussing with an AI model.

Regenerate a fresh dated copy each time rather than editing in place, e.g.
`2026-07-10_doctor-gp.md`. That keeps a record of what you actually presented.

## Privacy note for AI consults

These briefings pull together sensitive data. Before pasting into a hosted model:

- Strip direct identifiers (name, national ID, exact DOB, address). Age and sex
  are usually enough for clinical reasoning.
- Prefer providers and settings without training retention for health data.
- The `ai-consult-template.md` is written to be useful with identifiers removed.

Also worth remembering: an AI model is a thinking aid and a second set of eyes on
the data, not a diagnostician and not a substitute for the workup. Use it to
generate hypotheses and questions, then take those to a clinician.
