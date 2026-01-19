# insideLLMs Wiki

insideLLMs is a Python library and CLI for comparing LLM behaviour across models using
shared probes and datasets. It produces deterministic run artefacts for reporting and CI
diffs.

## Docs Start Here

If you are new, start with **Getting Started** and then move to **Harness** and
**Results and Reports** once you have a baseline run.

```mermaid
flowchart LR
  Run[Run / Harness] --> Validate[Validate Outputs]
  Validate --> Report[Report]
  Report --> Diff[Diff]
  Diff --> Decide[Decide]
```

## Quick Links

- [Getting Started](Getting-Started)
- [Harness](Harness)
- [CLI](CLI)
- [Probes and Models](Probes-and-Models)
- [Results and Reports](Results-and-Reports)
- [FAQ](FAQ)

## Core Concepts

- Models: Providers and local models share a single interface.
- Probes: Small, focused tests for specific behaviours (logic, bias, safety).
- Harness: Run the same probe suite across models and datasets in one pass.
- Outputs: `records.jsonl`, `summary.json`, `report.html`, and `diff.json`.
