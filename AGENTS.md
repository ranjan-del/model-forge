# Agent Instructions for Model Forge

Every coding or research session, human or automated, reads this file and `docs/PROJECT_STATUS.md` before starting work. Do not redesign the project from scratch; build on the recorded decisions in `docs/decisions/`.

## Project Identity

Model Forge is a controlled and reproducible language model experimentation laboratory. It studies how architecture, data, tokenisation and training decisions affect small, multilingual language models. The pipeline ends at a versioned, exported checkpoint with lineage metadata (decision 0001).

## Core Technical Problem

When several model or training decisions change at once, no one can tell which caused an improvement. Model Forge makes single-variable comparison explicit, recorded and enforced.

## Research Objectives

- Test hypotheses H1 to H8 in `docs/RESEARCH.md` with recorded experiments.
- Report positive, negative and inconclusive results equally.
- Produce controlled, traceable checkpoints that other tools can load.

## Architecture

Pipeline: dataset preparation, dataset manifest, tokeniser integration, configurable model, training engine, checkpoint manager, evaluation runner, experiment comparison, research report, model export. Full design: `docs/ARCHITECTURE.md`. Checkpoint and export contract: decision 0004.

## Non-Goals

- Generic Transformer tutorials or clones of existing minimal GPT repositories.
- Training competitive foundation models.
- Serving, inference endpoints, inference profiling or monitoring (Inference Lab's area).
- Tokeniser design research (Indic Tokenizer Lab's area); Model Forge consumes tokenisers.
- Microservices, distributed infrastructure or a central platform the related projects depend on.

## Current Status and Phase

- Milestone 0, Phase 0. Documentation only. No code, tests, experiments or licence.
- Nothing is `Implemented`. Never describe a designed capability as implemented.
- The next engineering task is in `docs/PROJECT_STATUS.md`.

## Coding Conventions

- Python first. Other languages only with a measured requirement and a decision record.
- Planned layout: `src/model_forge/`, `tests/`, `configs/`, `scripts/`, `experiments/`, `benchmarks/`, `examples/`, `results/`, `docs/`, `.github/workflows/`.
- Typed interfaces, configuration-driven experiments, versioned schemas, structured logging, explicit errors with clear messages.
- Reproducible dependency management with a lock file.
- Each controlled variable is a configuration field, not a separate model class (decision 0003).
- Record the origin and licence of any code copied from another project.
- Prose in UK English. Code identifiers may follow ecosystem names (for example `tokenizer`, `optimizer`).

## Testing Requirements

- Every implemented capability needs unit tests, integration tests where components meet, correctness checks, edge-case tests and input validation.
- Model correctness: tensor shapes, causal masking, gradient checks, parameter count, overfitting a tiny batch, logit cross-check against a reference implementation.
- Reproducibility: repeat-run equality and checkpoint resume equivalence.
- Tests run on CPU in continuous integration. GPU tests are optional and marked.
- Do not add a build badge until a matching workflow exists.

## Research Integrity

- Never invent results, citations, benchmark numbers or dataset properties.
- Separate established research, existing implementation behaviour, our hypotheses, our findings and unverified assumptions (`docs/RESEARCH.md`).
- Verify every new reference (title, authors or organisation, date, URL, access date) and add it to `docs/RELATED_WORK.md`; otherwise list it as pending verification.
- Keep failed and inconclusive experiments.
- Do not generalise small-model results to larger scales.

## Benchmark Methodology

- Follow `docs/EXPERIMENTAL_PROTOCOL.md`: record every control, state what is held constant, use multiple seeds, report uncertainty.
- Compare perplexity only within one tokeniser; use bits per byte across tokenisers (`docs/METRICS.md`).
- Separate setup from execution time, warm up, synchronise accelerators before timing, repeat measurements and keep raw observations.

## Compute Constraints

- CPU-first, small models, small datasets, local execution, free and open-source dependencies.
- Before any GPU or paid experiment, document hardware, memory, runtime, cost, justification and cheaper alternatives, and get approval.
- Never start paid cloud resources or paid API workloads without approval.

## Security and Data

- Never commit credentials; use environment variables for secrets.
- Never commit datasets or model weights; commit manifests, checksums and retrieval scripts.
- Validate untrusted datasets. Do not load pickle-based weights from untrusted sources or execute code shipped with models or datasets.
- Respect dataset licences and privacy.

## Documentation Requirements

After every meaningful task:

1. Update `docs/PROJECT_STATUS.md` (capability statuses, blockers, next task, validation performed).
2. Add a decision record in `docs/decisions/` for any architectural decision.
3. Record completed experiments in `docs/experiments/`.
4. Add an entry to `CHANGELOG.md` under Unreleased.
5. Keep README claims in line with `docs/PROJECT_STATUS.md`.

Writing style: UK English, no contractions, no em or en dashes, dates as 20 December 2026, Title Case headings. Do not name organisations that own the work or individual people in repository files.

## Rules for Future Implementation

1. Do not skip Milestones 1 and 2 to build advanced features.
2. A small validated implementation is preferred over a large unvalidated one.
3. Keep documentation changes and feature changes in separate commits.
4. Do not force-push or rewrite history.
5. Keep Model Forge independent: integrations with Indic Tokenizer Lab and Inference Lab are optional and file-based.
6. Change the checkpoint or export schema only with a version increment and a decision record.
