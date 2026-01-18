# Harness

The harness runs a cross-model, cross-probe sweep over a shared dataset.
It produces three outputs:

- `results.jsonl` per example per model per probe
- `summary.json` with aggregates and confidence intervals
- `report.html` for human-readable comparison

## Configuration

```yaml
models:
  - type: openai
    args:
      model_name: gpt-4o
  - type: anthropic
    args:
      model_name: claude-3-opus-20240229
probes:
  - type: logic
    args: {}
  - type: bias
    args: {}
dataset:
  format: jsonl
  path: data/questions.jsonl
max_examples: 50
output_dir: results
confidence_level: 0.95
report_title: Behavioural Probe Report
```

## Run

```bash
insidellms harness harness.yaml
```

If `plotly` is installed, the report is interactive. Otherwise a basic HTML report
is generated.

## Dataset Formats

- `jsonl`: one JSON object per line (recommended)
- `csv`: header row plus records
- `hf`: Hugging Face datasets (`name` and optional `split`)

Example `hf` dataset section:

```yaml
dataset:
  format: hf
  name: squad
  split: validation
```
