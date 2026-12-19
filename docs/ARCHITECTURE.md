# Architecture

*How Model Forge is organised: pipeline, modules, data contracts and boundaries.*

> **Status:** every component on this page is **Designed** or **Proposed**. No code exists yet. See `docs/PROJECT_STATUS.md`.

## Pipeline

```mermaid
flowchart LR
    A[Dataset sources] --> B[Dataset preparation<br/>clean, deduplicate, split, leakage audit]
    B --> C[Dataset manifest<br/>versioned and hashed]
    C --> D[Tokeniser integration<br/>select, train or import]
    D --> E[Configurable model]
    E --> F[Training engine<br/>optimiser, scheduler, telemetry]
    F --> G[Checkpoint manager<br/>full training state]
    G --> H[Evaluation runner]
    H --> I[Experiment comparison]
    I --> J[Research report]
    G --> K[Model export<br/>weights, config, tokeniser, lineage]
    K -.file handoff.-> L[(Inference Lab<br/>separate project)]
    X[Experiment configuration] --> B
    X --> D
    X --> E
    X --> F
    X --> H
```

The pipeline ends at the exported checkpoint. Serving, inference profiling and monitoring are out of scope (decision 0001).

## Modules

| Module | Responsibility | Status |
|---|---|---|
| `data/` | Load sources, normalise text, deduplicate exact and near duplicates, split, audit train and validation overlap. | Designed |
| `manifests/` | Versioned dataset and experiment manifest schemas, hashing and validation. | Designed |
| `tokenisation/` | Adapters for existing tokenisers and Indic Tokenizer Lab artefacts; round-trip tests; sequence length statistics. | Designed |
| `models/` | Decoder-only Transformer with configuration-selected variants; configuration validation; analytic parameter count. | Designed |
| `training/` | Training loop, optimiser, scheduler, gradient accumulation, clipping, mixed precision, telemetry. | Designed |
| `checkpointing/` | Save and resume full training state; resume equivalence tests. | Designed |
| `evaluation/` | Validation loss, perplexity, bits per byte, task probes, language-sliced metrics. | Designed |
| `finetuning/` | Full fine-tuning, LoRA, QLoRA where supported, supervised instruction tuning. | Proposed |
| `export/` | Exported checkpoint, export manifest, model card, export validation. | Designed |
| `comparison/` | Compare runs that differ in declared variables only; aggregate seeds; report uncertainty. | Designed |
| `reports/` | Generate research reports from experiment records. | Proposed |

Python is the default language. Other languages are introduced only when a measured requirement justifies them.

## Configuration Model

Every run is defined by one experiment configuration file (YAML or JSON) that references:

- A dataset manifest (by hash).
- A tokeniser (by reference and hash).
- A model configuration.
- A training configuration.
- An evaluation protocol.
- The declared **independent variables** and **controlled variables** for the comparison it belongs to.

The comparison module refuses to compare two runs whose recorded configurations differ in any field not declared as an independent variable. This check is the core of the project's differentiator.

## Baseline Model

A small decoder-only Transformer in PyTorch (decision 0003):

| Component | Baseline | Variants planned as configuration options |
|---|---|---|
| Token embeddings | Learned | Tied or untied output projection |
| Positional representation | Learned absolute | Sinusoidal, rotary (RoPE) |
| Attention | Causal multi-head attention | Grouped-query (GQA), multi-query (MQA) |
| Normalisation | LayerNorm, pre-norm | RMSNorm |
| Feed-forward | Two-layer MLP with GELU | Gated variants (for example SwiGLU), width ratio |
| Residual connections | Standard | None planned |
| Output | Language modelling head, next-token cross-entropy | None planned |
| Generation | Autoregressive sampling utility | Greedy, temperature, top-k |

Start with CPU-compatible configurations. Larger GPU configurations require a written compute budget (`docs/PROJECT_STATUS.md`).

## Checkpoint Contract

A resumable training checkpoint includes:

- Model weights.
- Optimiser state.
- Scheduler state.
- Mixed-precision scaler, when used.
- Global step, and epoch and data position where meaningful.
- Random number generator states (Python, NumPy, PyTorch CPU and each accelerator).
- Model configuration.
- Tokeniser reference and hash.
- Dataset manifest hash.
- Experiment identifier and code commit.
- `schema_version`.

Recovery tests compare uninterrupted training with interrupted-and-resumed training. On deterministic CPU settings the loss trajectories should match exactly; elsewhere they must match within a tolerance recorded in the test.

## Export Contract

An exported checkpoint is a directory that Inference Lab, or any other tool, can load without Model Forge's training code (decision 0004):

| File | Content |
|---|---|
| `weights` | Model weights in a non-executable tensor format (format pending decision 0004). |
| `config.json` | Model configuration. |
| `tokenizer/` | Tokeniser files. |
| `generation_config.json` | Optional default sampling settings, hashed separately from weights. |
| `lineage.json` | Experiment identifier, dataset manifest hash, tokeniser hash, code commit, training tokens, seed, hardware, parent checkpoint for fine-tuned or continued models. |
| `MODEL_CARD.md` | Intended use, training data, evaluation summary, limitations, data licence restrictions. |
| `export_manifest.json` | `schema_version` and SHA-256 hash of every file above. |

Export validation (moved here from the earlier serving design):

- Recompute and verify every hash in `export_manifest.json`.
- Check that the tokeniser hash and model configuration hash match the lineage record.
- Reload the export and compare logits with the source training checkpoint on a fixed input.
- Classify problems as `error` (export refused) or `warning` (export allowed, warning recorded in the manifest).

## Data Contracts

| Record | Key fields |
|---|---|
| Dataset manifest | Source, version, licence, acquisition date, preprocessing steps, deduplication method and counts, language and domain composition, split method, per-split hashes. |
| Experiment manifest | All experimental controls in `docs/EXPERIMENTAL_PROTOCOL.md`. |
| Run result | Raw metric logs, telemetry, evaluation outputs, checkpoint identifiers. |

## Resource Strategy

- Begin with CPU and small-GPU-compatible configurations and tiny datasets.
- Make sequence length, batch size, gradient accumulation, precision and checkpoint frequency configurable.
- Record peak memory and tokens per second for every run.
- Do not optimise before profiling.

## Boundaries

| Concern | Owner |
|---|---|
| Tokeniser design and tokeniser quality measurement | Indic Tokenizer Lab (separate project); Model Forge consumes its artefacts. |
| Inference runtime performance, serving and quantised inference profiling | Inference Lab (separate project); consumes Model Forge exports. |
| Training, architecture and adaptation experiments | Model Forge. |

Each project runs independently. Integrations are file-based and optional.
