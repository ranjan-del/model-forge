# 0001 Scope: Controlled Experimentation Laboratory Ending at an Exported Checkpoint

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 20 December 2026 |
| Decided by | Repository owner |
| Supersedes | The "lifecycle workbench" scope in the first documentation set (6 November 2026) |

## Context

The first documentation set described Model Forge as a reproducible lifecycle workbench that ran from data preparation through training and evaluation to a **local serving adapter** and monitoring:

```text
Data -> tokeniser -> model config -> training -> validation -> checkpoint
     -> evaluation -> artefact registry -> serving -> monitoring
```

The project specification instead defines Model Forge as a controlled and reproducible language model experimentation laboratory: change one model or training variable, reproduce the run, and analyse the consequence. Runtime performance and inference optimisation belong to a separate project, Inference Lab.

The two scopes overlapped on serving. Keeping a serving stage here would duplicate Inference Lab, add an inference API to maintain, and distract from the core differentiator (experimental control).

## Decision

1. Model Forge is a controlled, reproducible language model experimentation laboratory.
2. The pipeline ends at a **versioned, exported checkpoint with lineage metadata**. Model Forge does not serve models, host an endpoint or monitor deployed models.
3. Inference Lab, a separate project, may load and profile exported checkpoints. This is a file-level interface, not a runtime dependency in either direction.
4. Material from the earlier scope that supports experimentation is kept: the checkpoint contract, lineage metadata, deduplication and leakage checks, and the training lifecycle checklist (`docs/TRAINING_LIFECYCLE.md`).

## Where the Earlier Serving Design Moved

The earlier architecture specified "artifact compatibility" checks for a serving adapter:

- Serving must validate tokeniser and model configuration hashes.
- Generation settings are versioned separately from weights.
- Missing or mismatched metadata produces warnings or hard failures according to severity.
- The earlier roadmap's serving phase also required a local generation interface, latency and memory measurement, and a published model card.

These requirements are preserved and reassigned as follows.

| Earlier requirement | New home | Notes |
|---|---|---|
| Validate tokeniser and config hashes before use | Model Forge export validation | The exporter reloads the exported files, checks every hash in the export manifest and compares logits with the source checkpoint on a fixed input. |
| Generation settings versioned separately from weights | Model Forge export manifest | Stored as a separate, optional `generation_config` file with its own hash. |
| Warnings or hard failures by severity | Model Forge export validation, and Inference Lab on load | Severity levels are defined in the export manifest schema (see `docs/ARCHITECTURE.md`). |
| Local generation interface | Model Forge, reduced to a sampling utility for qualitative checks | No server, no API. Autoregressive generation remains part of the baseline model. |
| Latency and memory measurement of the served model | Inference Lab | Model Forge records training throughput and peak training memory only. |
| Model card | Model Forge export | Each exported checkpoint carries a model card generated from lineage metadata. |
| Monitoring | Out of scope | Neither repository monitors deployed models. |

## Consequences

- The `serving/` package in the earlier proposed layout is removed. An `export/` package replaces it.
- The earlier roadmap Phase 4 (Serving) is replaced by the export and interoperability milestone in `docs/ROADMAP.md`.
- The checkpoint contract becomes the most important interface in the project and must be versioned.
- Model Forge cannot claim inference performance results. Any such numbers come from Inference Lab runs and are cited as such.
