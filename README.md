# Model Forge

A controlled and reproducible language model experimentation laboratory for studying how architecture, data, tokenisation and training decisions affect the quality and efficiency of small, multilingual language models.

## Development Status

**Research and design phase (Milestone 0).** This repository contains documentation only. There is no installable code, no trained model and no experimental result. Every capability below is at most `Designed`. The current state is tracked in [`docs/PROJECT_STATUS.md`](docs/PROJECT_STATUS.md).

## Problem Statement

Language model development involves interacting decisions: training data, tokenisation, embedding size, depth, width, attention mechanism, positional representation, optimiser, schedule, fine-tuning and regularisation. When several change at once, it is hard to tell which decision caused an improvement. Small-scale comparisons are further weakened by unrecorded differences between runs, perplexity compared across different tokenisers, and duplicated text leaking from training into validation data. See [`docs/PROBLEM_STATEMENT.md`](docs/PROBLEM_STATEMENT.md).

## Vision

Change one model or training variable, reproduce the run, and analyse the consequence with stated controls and uncertainty. Every exported checkpoint carries enough lineage to be traced to its data, tokeniser, configuration, code and training history. See [`docs/VISION.md`](docs/VISION.md).

## Intended Users

| User | Use |
|---|---|
| Machine learning researchers and learners studying model training | Small, reproducible comparisons of architecture and training choices. |
| Engineers adapting models to Indian languages | Measure how corpus mix and tokeniser choice affect per-language quality. |
| Tokeniser researchers | Judge tokenisers by their effect on trained models, using bits per byte. |
| Inference engineers | Obtain controlled checkpoints that differ in one known variable. |

## Research Questions

1. Which architecture choices change quality or efficiency in small models when parameters, compute or training tokens are held constant?
2. How does multilingual corpus composition affect per-language performance?
3. Must tokeniser adaptation and model adaptation be evaluated together?
4. How much does parameter count alone explain performance?
5. Do enforced, reproducible protocols make architecture and training comparisons more reliable?

Hypotheses and failure conditions: [`docs/RESEARCH.md`](docs/RESEARCH.md).

## Technical Differentiator

Model Forge is not another Transformer-from-scratch tutorial or a clone of an existing minimal GPT repository. Its differentiator is **experimental control and reproducibility**: each experiment declares its independent and controlled variables, every run records its full set of controls, the comparison tool refuses runs that differ in undeclared ways, cross-tokeniser results use bits per byte, and lineage is carried into the exported checkpoint. The focus is small multilingual models on affordable hardware. Comparison with existing tools: [`docs/COMPETITIVE_ANALYSIS.md`](docs/COMPETITIVE_ANALYSIS.md).

## Capabilities

| Capability | Status |
|---|---|
| Experimental protocol, metrics, dataset manifest | `Designed` |
| Baseline decoder-only Transformer in PyTorch | `Designed` |
| Training engine, full-state checkpoint and resume | `Designed` |
| Deduplication and leakage audit | `Designed` |
| Enforced controlled-variable comparison | `Designed` |
| Exported checkpoint with lineage and export validation | `Designed` |
| Architecture variants (RMSNorm, GQA, MQA, rotary, gated feed-forward) | `Proposed` |
| Multilingual, tokeniser, continued pretraining and fine-tuning experiments | `Proposed` |
| QLoRA | `Deferred` (needs GPU budget) |
| Serving and monitoring | `Rejected` (out of scope; see decision 0001) |

## Architecture

```mermaid
flowchart LR
    A[Dataset preparation<br/>dedup, split, leakage audit] --> B[Dataset manifest]
    B --> C[Tokeniser integration]
    C --> D[Configurable model]
    D --> E[Training engine]
    E --> F[Checkpoint manager]
    F --> G[Evaluation runner]
    G --> H[Experiment comparison]
    H --> I[Research findings]
    F --> J[Model export<br/>with lineage]
    J -.optional file handoff.-> K[(Inference Lab)]
    X[Experiment configuration] --> A & C & D & E & G
```

The pipeline ends at a versioned, exported checkpoint. Details: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Installation

There is no installable code yet, so there are no installation steps. Installation instructions will be added with the first working code in Milestone 1.

## Usage

No usage examples exist yet, because nothing can be run. Examples will be added only when they work and are covered by tests.

## Benchmark Methodology

Every experiment records the Git commit, dataset version and hash, tokeniser version, model configuration, parameter count, training-token budget, seeds, hardware, software versions, optimiser configuration, training duration, peak memory, checkpoint identifiers and evaluation protocol. Each comparison states whether parameters, compute or training tokens are held constant, uses at least three seeds where feasible, and reports uncertainty. Perplexity is compared only within one tokeniser; bits per byte is used across tokenisers. See [`docs/EXPERIMENTAL_PROTOCOL.md`](docs/EXPERIMENTAL_PROTOCOL.md) and [`docs/METRICS.md`](docs/METRICS.md).

## Experimental Results

None. No experiment has been run. Planned experiments are listed in [`docs/experiments/README.md`](docs/experiments/README.md).

## Roadmap

| Milestone | Focus |
|---|---|
| 0 | Research and repository audit (current) |
| 1 | Correct minimal baseline Transformer |
| 2 | Reproducible training, checkpointing and seed-variance baseline |
| 3 | Diagnostics: leakage audit, telemetry, evaluation runner |
| 4 | Enforced controlled comparisons and architecture experiments |
| 5 | Multilingual, tokeniser, continued pretraining, fine-tuning and efficiency experiments |
| 6 | Export, interoperability with Inference Lab, documentation and release |

Acceptance criteria for each milestone: [`docs/ROADMAP.md`](docs/ROADMAP.md).

## Known Limitations

No code, no dataset selected, no experiments and no licence yet. By design, Model Forge targets small models on affordable hardware, does not train foundation models, and does not serve models. Small-model findings may not transfer to larger scales. See [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md).

## Related Projects

| Project | Relationship |
|---|---|
| Indic Tokenizer Lab | May supply tokenisers and tokenisation measurements that Model Forge consumes by reference and hash. |
| Inference Lab | May load and profile Model Forge's exported checkpoints. |

Each project runs independently; integrations are optional and file-based.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Agents and automated tools must read [`AGENTS.md`](AGENTS.md) and [`docs/PROJECT_STATUS.md`](docs/PROJECT_STATUS.md) first.

## Research References

Verified references with findings and limitations: [`docs/RELATED_WORK.md`](docs/RELATED_WORK.md). Core sources:

- Attention Is All You Need, 2017: https://arxiv.org/abs/1706.03762
- Pythia: A Suite for Analyzing Large Language Models Across Training and Scaling, 2023: https://arxiv.org/abs/2304.01373
- Training Compute-Optimal Large Language Models, 2022: https://arxiv.org/abs/2203.15556
- Deduplicating Training Data Makes Language Models Better, 2021: https://arxiv.org/abs/2107.06499
- LoRA: Low-Rank Adaptation of Large Language Models, 2021: https://arxiv.org/abs/2106.09685

Decision records: [`docs/decisions/`](docs/decisions/README.md). Training checklist: [`docs/TRAINING_LIFECYCLE.md`](docs/TRAINING_LIFECYCLE.md). Citation metadata: [`CITATION.cff`](CITATION.cff).

## Licence

No licence has been chosen yet, so no usage rights are granted. The Apache License 2.0 is recommended and awaits an owner decision ([decision 0002](docs/decisions/0002-licence.md)).
