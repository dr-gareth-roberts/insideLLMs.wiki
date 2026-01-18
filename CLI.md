# CLI

## Common Commands

```bash
# Run a single experiment from a config
insidellms run experiment.yaml

# Run a cross-model behavioural harness
insidellms harness harness.yaml

# Quick smoke test
insidellms quicktest "What is 2 + 2?" --model dummy

# List available components
insidellms list models
insidellms list probes

# Benchmark or compare models
insidellms benchmark --models openai,anthropic --probes logic,bias
insidellms compare --models openai,anthropic --input "Explain gradient descent"

# Validate a config file
insidellms validate experiment.yaml
```

## Helpful Flags

- `--verbose` for progress and tracebacks
- `--output` for saving results from `run`
- `--output-dir` for harness outputs
