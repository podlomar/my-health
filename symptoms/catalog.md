# Symptom catalog

Defines every symptom you track and the fixed scale for each. The point of
defining these once and holding them fixed is that a "6" means the same thing in
July as it did in January. Without fixed anchors, your longitudinal data is noise.

When you want to track a new symptom, add it here first with its scale, then it
can appear in `log.csv`.

## How to score

- Log daily where practical, even a quick entry. Gaps are fine, but consistency
  makes trends readable.
- Score how the symptom was *that day overall*, not the worst moment, unless the
  symptom's scale says otherwise.
- Use validated instruments where they exist so numbers are comparable and
  legible to clinicians.

## Tracked symptoms

### fatigue
Primary complaint. Consider scoring with the **Fatigue Severity Scale (FSS)**
weekly (9 items, each 1-7, report the mean) for a validated number, and a quick
daily 0-10 for granularity.

Daily 0-10 anchors:
- **0** no fatigue, normal energy
- **3** noticeable but fully functional
- **5** limiting, needing to pace myself, pushing through
- **7** most activities are an effort, resting often
- **10** unable to do much beyond basic self-care

### cognitive (brain fog)
Daily 0-10 anchors:
- **0** sharp, normal focus and word recall
- **3** slightly slower, occasional word-finding pauses
- **5** clearly impaired focus, rereading things, mistakes at work
- **7** struggling to hold a thought, conversations are hard
- **10** unable to do focused cognitive work at all

### neurological
Track specific phenomena separately in the `notes` field rather than collapsing
them: tingling/numbness (where), twitching, tremor, dizziness, visual
disturbance. Score the day's overall neuro burden 0-10, and describe specifics in
notes. Precise description here is more useful to a neurologist than a number.

### sleep_quality
Daily 0-10 anchors (10 = best). Pair with objective data in `../vitals/` if you
have a wearable.

### pain
Daily 0-10 standard pain scale. Put location in notes (joint, muscle, headache).

### mood
Daily 0-10 (10 = best). Relevant because fatigue, sleep, and mood form a loop,
and because low mood is itself on the differential for these symptoms. Tracking it
is not conceding anything, it is controlling for a confounder.

---

## log.csv schema

Columns: `date, symptom, severity, context, notes`

- `date` YYYY-MM-DD
- `symptom` one of the ids above (fatigue, cognitive, neurological,
  sleep_quality, pain, mood)
- `severity` integer 0-10 per the scale above
- `context` short tag: what was going on (e.g. work_heavy, rest_day, poor_sleep,
  post_exercise, ill)
- `notes` free text: specifics, especially for neurological
