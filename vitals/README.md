# vitals

Objective measured metrics over time. Long, thin format so any metric can be
added without changing the schema, and so plotting is trivial.

## measurements.csv schema

Columns: `date, metric, value, unit, source`

- `date` YYYY-MM-DD
- `metric` snake_case id, e.g. weight, resting_hr, hrv, sleep_duration,
  temperature, steps, hrv_night, spo2
- `value` numeric
- `unit` kg, bpm, ms, h, C, etc.
- `source` where it came from: scale, wearable, manual, clinic

The example rows use value 0 as placeholders. Replace or delete them.

Keep this to *objective* measurements. Subjective daily scores belong in
`../symptoms/log.csv`. Temperature is worth logging if low-grade fever is ever in
the picture.
