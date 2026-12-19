# Roadmap

*Milestones from research audit to a validated, exportable experimentation laboratory.*

Milestones run in order. The baseline and reproducibility milestones are never skipped to reach advanced experiments. Thresholds below are proposed acceptance targets, not results; they may be tightened by a decision record before the milestone starts.

## Milestone and Phase Map

| Milestone | Project phase | Status |
|---|---|---|
| 0 Research and repository audit | Phase 0: research protocol and baseline architecture | `In progress` |
| 1 Correct minimal baseline | Phase 1: correct miniature Transformer | `Not started` |
| 2 Reproducible benchmark | Phase 2: reproducible training and checkpointing | `Not started` |
| 3 Diagnostic capability | Phase 2 (continued): telemetry, data audit, evaluation runner | `Not started` |
| 4 Proposed differentiated feature | Phase 3: controlled architecture experiments with enforced controls | `Not started` |
| 5 Controlled validation against baselines | Phases 4, 5 and 6: multilingual and tokeniser, continued pretraining and fine-tuning, training efficiency | `Not started` |
| 6 Documentation, reliability and release preparation | Phase 7: model export and interoperability with Inference Lab | `Not started` |

## Milestone 0: Research and Repository Audit

- [x] Audit existing documents and reconcile scope (decision 0001).
- [x] Verify core references (`docs/RELATED_WORK.md`).
- [x] Define experimental protocol, metrics and checkpoint contract.
- [ ] Choose the first legally usable corpus and record its manifest fields.
- [ ] Define target hardware for Milestones 1 to 4.
- [ ] Draft versioned schemas for model configuration, dataset manifest and experiment manifest.
- [ ] Owner decision on licence (decision 0002).

**Acceptance criteria:** a corpus is selected with its licence verified and recorded; target hardware is written in `docs/PROJECT_STATUS.md`; the three schemas exist as documented drafts; every capability in `docs/PROJECT_STATUS.md` has a status.

## Milestone 1: Correct Minimal Baseline

- [ ] Python project with locked dependencies and continuous integration running tests on CPU.
- [ ] Decoder-only Transformer: embeddings, causal attention, feed-forward, residuals, normalisation, output head, cross-entropy loss, autoregressive generation.
- [ ] Configuration validation and analytic parameter count.
- [ ] Tests: tensor shapes, causal masking, gradient check, overfitting a tiny batch, parameter count, generation.

**Acceptance criteria:**

- Causal mask test: changing token `t+1` changes no logit at positions `0..t` (maximum absolute difference exactly 0 in float32 on CPU).
- Analytic parameter count equals the instantiated model's count for every configuration in the test matrix.
- `torch.autograd.gradcheck` passes in float64 on a tiny configuration.
- The model overfits a single fixed batch to a training loss below 0.1 nats within a stated step limit.
- Logits match a reference implementation of the same configuration within a stated tolerance.
- All tests pass in continuous integration on CPU.

## Milestone 2: Reproducible Benchmark

- [ ] Manifest-driven data loading with hashed splits.
- [ ] Training and validation loop with optimiser, scheduler, warm-up, clipping and accumulation.
- [ ] Full-state checkpoint save and resume.
- [ ] Experiment manifest written automatically for every run.
- [ ] Baseline reference run on the selected corpus; seed-variance study (MF-EXP-0001).

**Acceptance criteria:**

- Two runs with the same commit, manifest, seed and CPU produce identical loss trajectories.
- Interrupted-and-resumed training matches uninterrupted training exactly on deterministic CPU settings (MF-EXP-0002).
- Every run writes a manifest containing all controls in `docs/EXPERIMENTAL_PROTOCOL.md`; a test fails if any field is missing.
- Seed variance of validation BPB for the baseline is measured over at least three seeds and recorded.

## Milestone 3: Diagnostic Capability

- [ ] Exact and near-duplicate removal and train-validation leakage audit.
- [ ] Training telemetry: loss, gradient norm, learning rate, throughput, peak memory.
- [ ] Evaluation runner: validation loss, perplexity, bits per byte, per-language slices, task probes.

**Acceptance criteria:**

- Leakage audit detects 100% of exact duplicates and a stated share of planted near duplicates in a synthetic test corpus.
- BPB computation matches a hand-computed value on a fixture within floating-point tolerance.
- Throughput is reported after warm-up, with setup time separated.
- MF-EXP-0003 (effect of deduplication on validation BPB) is recorded, whatever its outcome.

## Milestone 4: Proposed Differentiated Feature

- [ ] Declared independent and controlled variables in experiment configuration.
- [ ] Comparison tool that rejects runs differing in undeclared fields and aggregates seeds with uncertainty.
- [ ] Architecture variants as configuration options: RMSNorm, GQA, MQA, rotary and sinusoidal positions, gated feed-forward, depth and width.
- [ ] First controlled architecture experiments (MF-EXP-0004 to MF-EXP-0006).

**Acceptance criteria:**

- The comparison tool rejects a pair of runs that differ in one undeclared field (tested).
- Each variant passes the Milestone 1 correctness tests.
- Each experiment states what was held constant, reports mean and spread over at least three seeds, and classifies differences below seed variance as inconclusive.
- A generated report exists for each experiment.

## Milestone 5: Controlled Validation Against Baselines

- [ ] Multilingual corpora and language sampling distributions.
- [ ] Existing versus adapted tokenisers, including Indic Tokenizer Lab artefacts where available.
- [ ] Continued pretraining with cross-language performance preservation checks.
- [ ] Full fine-tuning, LoRA, supervised instruction fine-tuning; QLoRA only with an approved GPU budget.
- [ ] Training efficiency: batch size, accumulation, mixed precision where supported, token budget.

**Acceptance criteria:**

- Every comparison reports per-language BPB against the Milestone 2 baseline on identical evaluation text.
- Tokeniser comparisons use BPB, never per-token perplexity.
- Continued pretraining reports performance change on the original languages, not only the new ones.
- Fine-tuning comparisons report quality, trainable parameters, training time and peak memory for each method.
- Each hypothesis H1 to H4 is marked supported, not supported or inconclusive in `docs/RESEARCH.md`, with links to experiment records.

## Milestone 6: Documentation, Reliability and Release Preparation

- [ ] Exported checkpoint format with manifest, lineage and model card (decision 0004).
- [ ] Export validation: hashes, lineage consistency, logit comparison, generation smoke test.
- [ ] Interoperability check: Inference Lab loads a Model Forge export without Model Forge code.
- [ ] Documentation, licence and first tagged release.

**Acceptance criteria:**

- Export validation rejects a tampered file (hash mismatch) and a mismatched tokeniser in tests.
- Reloaded export logits match the source checkpoint within the tolerance set in decision 0004.
- A separate tool loads an export using only the files and manifest.
- Another developer reproduces one recorded experiment from the documentation alone.
