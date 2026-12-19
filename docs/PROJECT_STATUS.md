# Project Status

*The current truth about Model Forge: what exists, what is planned, and what comes next.*

| Field | Value |
|---|---|
| Last updated | 20 December 2026 |
| Current milestone | Milestone 0: research and repository audit (`In progress`) |
| Current project phase | Phase 0: research protocol and baseline architecture |
| Code | None. The repository holds documentation only. |
| Experiments run | None |
| Releases and tags | None |
| Licence | None chosen (decision 0002, pending owner decision) |

Read this file and `AGENTS.md` before starting any work. Update it after every meaningful task.

## Capability Status

Status words: `Proposed`, `Researched`, `Designed`, `Implemented`, `Tested`, `Experimentally validated`, `Rejected`, `Deferred`.

| Capability | Status | Where defined |
|---|---|---|
| Review of existing frameworks and research | `Researched` | `docs/RELATED_WORK.md`, `docs/COMPETITIVE_ANALYSIS.md` |
| Experimental protocol and controls | `Designed` | `docs/EXPERIMENTAL_PROTOCOL.md` |
| Metric definitions, including bits per byte | `Designed` | `docs/METRICS.md` |
| Dataset manifest | `Designed` | `docs/DATASETS.md` |
| Deduplication and leakage audit | `Designed` | `docs/DATASETS.md`, `docs/TRAINING_LIFECYCLE.md` |
| Baseline decoder-only Transformer | `Designed` | `docs/ARCHITECTURE.md` |
| Training engine (optimiser, scheduler, accumulation, clipping) | `Designed` | `docs/ARCHITECTURE.md` |
| Full-state checkpoint and resume | `Designed` | `docs/ARCHITECTURE.md` |
| Experiment manifest | `Designed` | `docs/experiments/README.md` |
| Evaluation runner | `Designed` | `docs/METRICS.md` |
| Enforced controlled-variable comparison | `Designed` | `docs/ARCHITECTURE.md`, `docs/EXPERIMENTAL_PROTOCOL.md` |
| Exported checkpoint with lineage and model card | `Designed` | Decision 0004 |
| Export validation (hashes, lineage, logit comparison) | `Designed` | Decision 0004 (moved from the earlier serving design) |
| Architecture variants (RMSNorm, GQA, MQA, rotary, gated feed-forward) | `Proposed` | `docs/ARCHITECTURE.md` |
| Training telemetry | `Proposed` | `docs/ROADMAP.md` Milestone 3 |
| Multilingual corpus and sampling experiments | `Proposed` | `docs/ROADMAP.md` Milestone 5 |
| Tokeniser adaptation experiments | `Proposed` | `docs/ROADMAP.md` Milestone 5 |
| Continued pretraining | `Proposed` | `docs/ROADMAP.md` Milestone 5 |
| Full fine-tuning and LoRA | `Proposed` | `docs/ROADMAP.md` Milestone 5 |
| QLoRA | `Deferred` | Needs an approved GPU budget |
| Research report generation | `Proposed` | `docs/ARCHITECTURE.md` |
| Local serving adapter and monitoring | `Rejected` | Out of scope (decision 0001); inference work belongs to Inference Lab |

Nothing is `Implemented`, `Tested` or `Experimentally validated`.

## Minimum Viable Research Implementation

The smallest implementation that can produce one trustworthy finding:

1. A PyTorch decoder-only Transformer with configuration validation and the Milestone 1 correctness tests.
2. One small licensed corpus with a dataset manifest and hashed splits.
3. An existing tokeniser recorded by reference and hash, or a byte-level tokeniser.
4. A deterministic CPU training loop with full-state checkpoint and a passing resume test.
5. Validation loss and bits per byte.
6. An experiment manifest written automatically for every run.
7. One controlled comparison, LayerNorm versus RMSNorm at matched parameters and training tokens, over three seeds, with a generated report that states what was held constant and compares the difference to seed variance.

## Next Engineering Task

Select and document the first licensed corpus, then draft the versioned model configuration, dataset manifest and experiment manifest schemas, completing Milestone 0.

## Blockers

| Blocker | Effect | Needed to unblock |
|---|---|---|
| No licence chosen | Outside contributors cannot be accepted safely. | Owner decision on decision 0002. |
| No corpus selected | Milestone 2 and later cannot start. | Licence review of candidates in `docs/DATASETS.md`. |
| Target hardware not confirmed | Token budgets and run times cannot be planned. | Record the machine used for Milestones 1 to 4. |

## Dependencies

Planned, not installed. Versions are fixed in a lock file when code begins.

| Dependency | Purpose | Licence (checked 20 December 2026) | Required |
|---|---|---|---|
| Python 3 | Language | PSF licence (not re-verified) | Yes |
| PyTorch | Model, autograd, training | BSD-style | Yes |
| Hugging Face Tokenizers or SentencePiece | Tokenisers | Apache-2.0 | Yes, one of them |
| Hugging Face Datasets | Optional data loading | Apache-2.0 | Optional |
| PEFT | LoRA and QLoRA reference | Apache-2.0 | Milestone 5 |
| Accelerate | Optional device and precision handling | Apache-2.0 | Optional |
| Hugging Face Transformers | Logit cross-check in correctness tests | Apache-2.0 | Tests only |
| A YAML parser and a schema validator | Configuration and manifests | To be chosen | Yes |

## Hardware Requirements

Estimates for planning, not measurements.

| Milestone | Hardware | Model scale | Basis of estimate |
|---|---|---|---|
| 0 to 1 | Any laptop CPU, 8 GB memory | Under 1 million parameters | Unit tests on tiny configurations. |
| 2 to 4 | Multi-core CPU, 16 GB memory; optional single consumer GPU | Up to about 10 million parameters | Training memory for float32 with AdamW is about 16 bytes per parameter (weights, gradients, two optimiser moments) plus activations: about 160 MB for 10 million parameters before activations. |
| 5 | Single GPU recommended | Tens of millions of parameters | Multilingual and continued pretraining need more tokens; QLoRA needs GPU quantisation kernels. |

Run times will be measured in Milestones 1 and 2 and recorded here.

## Compute Budget Rules

- Initial phases run on CPU, with small models, small representative datasets, local execution and free, open-source dependencies.
- GPU acceleration is optional until Milestone 5.
- Before any experiment that needs a GPU or paid cloud resources, write down: required hardware, estimated memory, expected runtime, estimated cloud cost, scientific justification and lower-cost alternatives. Record it in the experiment record and get approval.
- Never start paid cloud resources or paid API workloads without explicit approval.
- Cache and reuse tokenised datasets and checkpoints.
- Do not claim an advanced experiment can be completed without a GPU when it cannot.

## Reusable Existing Work

No code exists to reuse. Recovered from the first documentation set and kept: the checkpoint contract, lineage fields, deduplication and leakage checks, the training lifecycle checklist and the research questions. External components to reuse are listed in decision 0003.

## Research Gaps

- Closer documentation review of LitGPT, torchtune and Transformers to confirm or reject the differentiation claim in `docs/COMPETITIVE_ANALYSIS.md`.
- A small-scale evaluation task suite for Indian languages.
- A CPU-feasible near-duplicate detection method and threshold.
- The minimum budget at which architecture variants show differences larger than seed variance.
- Items in the pending verification list of `docs/RELATED_WORK.md`.

## Repository Metadata (Prepared, Not Applied)

GitHub description and topics have not been updated from this documentation work.

- **Description:** A reproducible language model training and experimentation framework focused on Transformer architectures, pretraining, multilingual adaptation, fine-tuning, training efficiency, and controlled model development experiments.
- **Topics:** `language-models`, `transformer`, `pytorch`, `pretraining`, `fine-tuning`, `lora`, `multilingual`, `small-language-models`, `reproducibility`, `machine-learning-research`, `experiment-tracking`.

## Validation Performed in This Update

- Repository audit: six Markdown files, no code, tests, licence, tags or other branches.
- Paper references checked against arXiv records; repository licences and status notes checked against the GitHub API and README files, on 20 December 2026.
- No code was run, because none exists.
