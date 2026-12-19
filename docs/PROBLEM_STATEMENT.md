# Problem Statement

*Why it is hard to know which decision made a language model better, and who that affects.*

## The Problem

Language model development involves interacting decisions across training data, tokenisation, embedding dimension, depth, width, attention mechanism, positional representation, optimiser, training schedule, fine-tuning and regularisation. When several of these change at once, it is difficult to determine which decision caused an observed improvement.

Three further problems make small-scale comparisons unreliable:

1. **Hidden differences between runs.** Two runs described as "the same except for X" often also differ in seed, data order, training tokens, tokeniser revision or software version, none of which is recorded.
2. **Incomparable metrics.** Per-token perplexity changes with the tokeniser, so comparisons across tokenisers or languages are misleading without normalisation.
3. **Leaky evaluation.** Duplicate and near-duplicate text across training and validation splits inflates validation results. Published work has measured train-test overlap affecting over 4% of the validation set of some standard datasets (see `docs/RELATED_WORK.md`).

## Who Experiences It

- Researchers and students running small-model experiments on limited hardware.
- Engineers adapting models to Indian languages, where tokeniser and corpus choices interact strongly.
- Anyone who must reproduce, audit or build on a reported training result.

## How Existing Solutions Address It

Mature frameworks (Hugging Face Transformers, LitGPT, torchtune) make training and fine-tuning practical across many model families. Compact references (nanoGPT, minGPT) make the training loop readable. Research suites such as Pythia control data order across model sizes. See `docs/COMPETITIVE_ANALYSIS.md`.

## What Remains Unsolved

As far as reviewed so far (evidence partly pending), these tools do not make **declared, enforced single-variable comparison** the central workflow: recording every control, refusing comparisons that differ in undeclared ways, normalising metrics across tokenisers, and carrying lineage into exported checkpoints, on affordable hardware and for multilingual data.

## What Model Forge Investigates

Whether a small, transparent, configuration-driven laboratory that enforces experimental controls produces more reliable conclusions about architecture, data, tokeniser and training choices than ad hoc runs. The hypotheses are in `docs/RESEARCH.md`.

## Baseline to Outperform or Complement

- Correctness: a reference implementation (for example an equivalent Transformers configuration) must produce matching logits for the baseline model.
- Reproducibility: a plain training script with a fixed seed but no lineage or enforced controls.

## When This Approach Fails

- When models are too small for variant differences to exceed seed variance.
- When findings are extrapolated to scales the experiments did not cover.
- When affordable hardware cannot reach the token budget a comparison needs; the experiment must then be budgeted or dropped.
