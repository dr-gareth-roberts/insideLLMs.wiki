# Results and Reports

```mermaid
flowchart LR
  Run[Run/Harness] --> Validate[Validate]
  Validate --> Report[Report]
  Report --> Diff[Diff]
  Diff --> Decide[Decide]
```

## records.jsonl

Canonical run log: one JSON object per line, per example per model per probe.
For backwards compatibility, `results.jsonl` is kept as a symlink or copy.

Typical fields:

- `model`, `probe`, `dataset`
- `example_id`, `input`, `output`
- `status`, `error`, `error_type`
- `scores`, `primary_metric`, `latency_ms`
- `started_at`, `completed_at`
- `custom.harness.*` (for harness grouping metadata)

## summary.json

Aggregates and confidence intervals (where possible), grouped by model and probe.
This file is designed for downstream dashboards or quick checks in CI.

## validate

Use `insidellms validate ./run_dir` to check manifest and records against the output schema
before reporting or diffing.

## report.html

A human-readable comparison report. If `plotly` is installed it is interactive;
otherwise a basic HTML report is generated.

## diff.json (DiffReport)

`insidellms diff --format json --output diff.json` emits a machine-readable
comparison with regressions, improvements, and change metadata. Use
`insidellms schema DiffReport` to inspect the JSON Schema.

## CI gating (baseline vs candidate)

1. Run and save a baseline once (commit the `records.jsonl` or store it as a CI artefact).
2. Run a candidate in CI and rebuild report outputs from records.
3. Gate on behaviour regressions using `diff --fail-on-regressions`.

Example:

```bash
insidellms harness harness.yaml --run-dir ./runs/baseline
insidellms report ./runs/baseline

insidellms harness harness.yaml --run-dir ./runs/candidate
insidellms report ./runs/candidate
insidellms diff ./runs/baseline ./runs/candidate --fail-on-regressions
```

## Tips

- Treat outputs as sensitive. Do not store PII or secrets in results.
- Use `max_examples` to control cost and runtime.
