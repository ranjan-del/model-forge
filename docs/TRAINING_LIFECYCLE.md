# Training Lifecycle Checklist

*The checks every Model Forge run must pass, stage by stage, from data to export.*

Use this list when designing a run and when reviewing a pull request that adds a stage. Automated tests should cover each item once the code exists. The experiment record format is in `docs/EXPERIMENTAL_PROTOCOL.md`.

## Data

- Verify usage and redistribution rights before download.
- Record source, version, licence and acquisition date in the dataset manifest.
- Document every preprocessing step in order.
- Deduplicate exact duplicates and near duplicates; record method and counts.
- Split, then audit train and validation overlap (exact and near-duplicate).

## Tokeniser

- Train or select using training data only, never validation or test data.
- Record vocabulary size, special tokens, normalisation and revision.
- Test encode-decode round trip on every language slice.
- Measure sequence length (tokens per byte) by language and domain slice.

## Model

- Document architecture and analytic parameter count; test that the count matches the instantiated model.
- Test causal masking: changing a future token must not change earlier logits.
- Test autoregressive generation with and without any cache, for identical outputs.
- Record initialisation scheme and full configuration.

## Optimisation

- Define the next-token cross-entropy objective.
- Configure optimiser, schedule, warm-up, gradient clipping, gradient accumulation and precision.
- Log training and validation loss, gradient norms, learning rate, throughput (tokens per second) and peak memory.

## Checkpoint

- Save model, optimiser, scheduler, scaler, step, random number generator states, data position, configuration, tokeniser and dataset references, and code commit.
- Test resume: interrupted-and-resumed training must match uninterrupted training (exactly on deterministic CPU settings, otherwise within a recorded tolerance).

## Evaluation

- Use held-out data only.
- Report tokeniser-aware metrics: perplexity only within one tokeniser, bits per byte across tokenisers.
- Add task probes appropriate to model scale and training data.
- Report per-language results, sample sizes and uncertainty across seeds.
- Write a short error analysis with limitations.

## Export

- Write weights in a non-executable format, with configuration, tokeniser, lineage record and model card.
- Hash every file in the export manifest.
- Reload the export and confirm tokeniser and configuration hashes match lineage.
- Compare logits between export and source checkpoint on a fixed input.
- Smoke-test generation from the reloaded export.
- Latency and memory profiling of the exported model belongs to Inference Lab, not this checklist (decision 0001).
