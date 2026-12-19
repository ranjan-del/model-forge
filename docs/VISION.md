# Vision

*A laboratory where one change to a language model can be isolated, reproduced and understood.*

## Purpose

Model Forge is a controlled and reproducible language model development laboratory for studying how architecture, data, tokenisation and training decisions affect model capabilities and efficiency, with a focus on small multilingual models.

## What Success Looks Like

- A researcher changes one configuration field (for example normalisation, or the language sampling ratio), runs a comparison across seeds, and receives a report that states what was held constant, the measured difference, its uncertainty and whether it exceeds seed variance.
- Anyone with the same commit, dataset manifest and hardware class can reproduce that result.
- Every exported checkpoint can be traced back to its data, tokeniser, configuration, code and training history, and can be loaded by a separate tool such as Inference Lab.
- Negative and inconclusive results are published alongside positive ones.

## Intended Users

| User | Need |
|---|---|
| Machine learning researchers and students of model training | Run small, honest, reproducible comparisons of architecture and training choices. |
| Engineers adapting models to Indian languages | Measure how corpus composition and tokeniser choice affect per-language quality. |
| Tokeniser researchers (for example users of Indic Tokenizer Lab) | Evaluate tokenisers by their effect on trained models, normalised by bits per byte. |
| Inference engineers (for example users of Inference Lab) | Obtain controlled checkpoints that differ in one known variable, with full lineage. |

## Principles

1. Experimental control before scale.
2. Correctness before features: validate the baseline mathematically before adding variants.
3. Reproducibility is a feature, tested like any other.
4. Affordable hardware first; GPU work is budgeted and justified.
5. Reuse reliable components; implement from scratch only where transparency or a hypothesis requires it.
6. Never claim a result that a recorded experiment does not support.

## Non-Goals

- A generic Transformer tutorial or a clone of an existing minimal GPT repository.
- Training competitive foundation models.
- Serving, inference endpoints or production monitoring.
- Bundling unlicensed or non-redistributable corpora.
- A central platform that the related projects depend on at runtime.
