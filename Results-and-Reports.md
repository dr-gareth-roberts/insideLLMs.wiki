# Results and Reports

## results.jsonl

One JSON object per line, per example per model per probe. Typical fields:

- `experiment_id`
- `model_type`, `model_name`, `model_id`
- `probe_type`, `probe_name`, `probe_category`
- `dataset`, `dataset_format`
- `example_index`
- `input`, `output`
- `status`, `error`, `error_type`
- `latency_ms`
- `started_at`, `completed_at`

## summary.json

Aggregates and confidence intervals (where possible), grouped by model and probe.
This file is designed for downstream dashboards or quick checks in CI.

## report.html

A human-readable comparison report. If `plotly` is installed it is interactive;
otherwise a basic HTML report is generated.

## Tips

- Treat outputs as sensitive. Do not store PII or secrets in results.
- Use `max_examples` to control cost and runtime.
