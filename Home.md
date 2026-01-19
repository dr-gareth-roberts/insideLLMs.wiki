# insideLLMs Wiki

insideLLMs is a cross-model behavioural probe harness for evaluating and comparing LLMs.
It gives you a consistent interface for models and probes, plus optional utilities for
benchmarking, safety checks, and reporting.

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

- Getting Started: [Getting Started](Getting-Started)
- Harness Runs: [Harness](Harness)
- CLI Reference: [CLI](CLI)
- Probes and Models: [Probes and Models](Probes-and-Models)
- Results and Reports: [Results and Reports](Results-and-Reports)
- FAQ: [FAQ](FAQ)

## Core Concepts

- Models: Providers and local models share a single interface.
- Probes: Small, focused tests for specific behaviours (logic, bias, safety).
- Harness: Run the same probe suite across models and datasets in one pass.
- Outputs: JSONL per-example results, summary stats with confidence intervals, and HTML reports.
