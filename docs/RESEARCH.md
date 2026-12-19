# Research

*Research questions, hypotheses and the evidence status of each claim in Model Forge.*

Model Forge investigates how architecture, data, tokenisation and training decisions affect small language model quality and efficiency, under controlled and reproducible conditions. **No experiment has been run.** Every hypothesis below is untested.

## Evidence Categories

Every claim in this repository belongs to exactly one category.

| Category | Meaning | Where it lives |
|---|---|---|
| Established research | Published, peer-reviewed or widely replicated finding. | `docs/RELATED_WORK.md` |
| Existing implementation | Behaviour of an existing tool, checked against its documentation or code. | `docs/COMPETITIVE_ANALYSIS.md` |
| Our hypothesis | A testable claim this project proposes. | This page |
| Our experimental finding | A result from a recorded Model Forge experiment. | `docs/experiments/` (none yet) |
| Unverified assumption | A working assumption not yet checked. | This page, "Unverified Assumptions" |

## Research Foundation

The project grew from a study of the full model lifecycle using small, affordable experiments before attempting larger models. Topics covered: data collection and preprocessing, tokeniser training, token embeddings, positional encoding, Transformer blocks, query, key and value projections, scaled dot-product attention, multi-head, grouped-query and multi-query attention, feed-forward networks, normalisation, residual connections, output projection, next-token prediction, cross-entropy loss, backpropagation, optimisers, learning-rate schedules, checkpointing, continued pretraining, supervised fine-tuning, parameter-efficient fine-tuning, quantisation and model export.

## Research Questions

1. Which architecture choices (depth versus width, attention head grouping, normalisation, positional representation, feed-forward design, context length) change quality or efficiency in small models when parameter count, compute or training tokens are held constant?
2. How does multilingual corpus composition and language sampling affect per-language performance?
3. How do tokeniser changes alter sequence length, training throughput and learning curves, and can tokeniser and model adaptation be evaluated separately?
4. How do batch size, sequence length, optimiser, learning-rate schedule and precision affect training stability?
5. What is lost when a checkpoint saves weights but not optimiser, scheduler or random number generator state?
6. How do data cleaning and deduplication affect train and validation leakage, and therefore validation metrics?
7. How do validation loss, perplexity and bits per byte relate, or fail to relate, to downstream task behaviour at small scale?
8. How do full fine-tuning, LoRA and QLoRA compare on quality per unit of training cost for small models?

## Hypotheses

| Id | Hypothesis | Tested by | Status |
|---|---|---|---|
| H1 | Controlled architecture experiments can identify meaningful quality-efficiency trade-offs in small language models. | Milestone 4 architecture experiments | Untested |
| H2 | Multilingual corpus composition affects language-specific model performance. | Milestone 5 multilingual experiments | Untested |
| H3 | Tokeniser adaptation and model adaptation must be evaluated jointly. Tokeniser and data-mixture choices affect both training efficiency and model behaviour. | Milestone 5 tokeniser experiments | Untested |
| H4 | Parameter count alone is insufficient to explain model performance. | Milestone 4, compute-matched and token-matched comparisons | Untested |
| H5 | Reproducible training protocols improve the reliability of architecture and training comparisons. Reproducibility requires more than weights: data manifest, tokeniser, configuration, code commit, optimiser and scheduler state, and random number generator state. | Milestone 2 resume and repeat-run tests | Untested |
| H6 | Data leakage and near-duplicate contamination can make validation metrics misleading. | Milestone 3 leakage audit with and without deduplication | Untested |
| H7 | Small-model benchmark scores have high variance and must be reported with sample sizes and uncertainty across seeds. | Milestone 2 seed-variance study | Untested |
| H8 | Lineage metadata in the exported checkpoint prevents mismatches between weights, tokeniser and generation configuration when another tool loads the model. | Milestone 6 export validation tests | Untested |

H1 to H5 come from the project specification. H6 to H8 come from the first research brief and are kept because they support the controlled-experiment goal.

## Failure Conditions

The project's approach is expected to fail, or to give weak evidence, when:

- Models are too small, or trained on too few tokens, for differences between variants to exceed seed variance.
- Training budgets differ between runs in ways not declared as independent variables.
- Evaluation sets are small or overlap with training data.
- Perplexity is compared across different tokenisers.
- Results from tiny models are generalised to larger scales. Published scaling work (see `docs/RELATED_WORK.md`) shows that the effect of architectural details depends on scale and budget.

## Unverified Assumptions

| Assumption | How it will be checked |
|---|---|
| Useful architecture comparisons are possible on CPU within hours per run. | Milestone 1 and 2 timing of the baseline configuration. |
| Small CPU-trained models show differences between variants larger than seed variance. | Milestone 2 seed-variance study before Milestone 4. |
| A licensed corpus suitable for both English and Indian-language experiments is available at small scale. | Milestone 0 dataset selection (`docs/DATASETS.md`). |
| Indic Tokenizer Lab artefacts can be consumed without code coupling. | Interface agreement during Milestone 5. |

## Engineering Contribution

Model Forge aims to provide:

1. A configuration-driven training pipeline.
2. Complete checkpoint and resume semantics.
3. Dataset and tokeniser lineage.
4. Evaluation manifests and model cards.
5. Experiment comparisons that enforce declared controlled variables.
6. Versioned exported checkpoints that a separate tool can load and verify.

Novelty is framed as experimental control and lineage, not a new Transformer architecture, unless experiments later support one.

## Research Gaps Requiring Investigation

- Whether existing frameworks already offer declared-variable comparison checks (see `docs/COMPETITIVE_ANALYSIS.md`, evidence pending).
- A suitable small evaluation task suite for Indian languages at small model scale.
- Reliable near-duplicate detection methods that run on CPU for small corpora.
- The minimum model and token budget at which the planned architecture variants produce measurable differences.
