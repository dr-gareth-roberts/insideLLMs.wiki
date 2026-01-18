# FAQ

## Do I need API keys?

Only for hosted providers. You can use `DummyModel` for offline tests.

## Can I run local models?

Yes. insideLLMs supports local runners like Ollama and llama.cpp.

## How do I reduce cost?

Use `max_examples`, enable caching, and avoid large prompt sets in early iterations.

## Where can I find datasets?

Start with `data/` and `benchmarks/`, or use the built-in datasets in
`insideLLMs.benchmark_datasets`.

## How do I turn off coloured output?

Set `NO_COLOR=1` in your environment.
