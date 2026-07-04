# Hypotheses index

The differential diagnosis. Every candidate explanation for the current symptoms
lives here as its own file, with a status and a current probability. This index
is the summary view.

The discipline: nothing is "the diagnosis." Everything is a competing hypothesis
until a test moves it. Probabilities are your honest current belief and should be
revisited whenever new evidence lands. They do not need to sum to exactly 100
(causes can co-occur and there is always a "something else" bucket), but if one
hypothesis is sitting at 90% while its file has an empty "evidence against"
section, that is a red flag about you, not about the disease.

## Status values

- `active` under investigation, not yet confirmed or excluded
- `supported` evidence is accumulating in favor
- `confirmed` established by an appropriate test
- `ruled-out` excluded by an appropriate test
- `parked` plausible but deprioritized for now

## Current differential

| Hypothesis | File | Status | Prob | Key next test |
|-----------|------|--------|------|---------------|
| Lyme / post-Lyme | lyme.md | active | ?% | two-tier serology, review history |
| Thyroid dysfunction | thyroid.md | active | ?% | TSH + free T4 |
| Iron deficiency / anemia | iron-anemia.md | active | ?% | CBC + ferritin |
| Vitamin D / B12 deficiency | vitamin-deficiency.md | active | ?% | 25-OH D, B12, folate |
| Sleep disorder (e.g. apnea) | sleep.md | active | ?% | sleep study / screening |
| Depression / anxiety | mood.md | active | ?% | validated screen (PHQ-9 / GAD-7) |
| Post-viral / CFS-type | post-viral.md | active | ?% | diagnosis of exclusion |
| Other / unknown | - | active | ?% | - |

Update the probabilities as evidence comes in. When something is ruled out, set
its probability near zero and redistribute, and write down *what test* did it.
