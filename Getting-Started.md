# Getting Started

## Requirements

- Python 3.10+

## Install

```bash
pip install insideLLMs
```

Optional extras:

```bash
pip install insideLLMs[nlp]
pip install insideLLMs[visualization]
pip install insideLLMs[all]
```

## Quick Test (No API Keys)

```bash
insidellms quicktest "What is 2 + 2?" --model dummy
```

## First Harness Run

1) Create a config:

```yaml
# harness.yaml
models:
  - type: openai
    args:
      model_name: gpt-4o
probes:
  - type: logic
    args: {}
dataset:
  format: jsonl
  path: data/questions.jsonl
max_examples: 20
output_dir: results
```

2) Run the harness:

```bash
insidellms harness harness.yaml
```

You will get:
- `results.jsonl` (one row per example per model per probe)
- `summary.json` (aggregates and confidence intervals)
- `report.html` (human-readable comparison)

## API Keys

Set the provider keys for hosted models:

- `OPENAI_API_KEY`
- `ANTHROPIC_API_KEY`
- `GOOGLE_API_KEY`
- `CO_API_KEY` or `COHERE_API_KEY`
- `HUGGINGFACEHUB_API_TOKEN` (optional, private models)
