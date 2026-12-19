# 0003 Transparent PyTorch Reference Baseline With Selective Reuse

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 20 December 2026 |

## Context

Model Forge must compare architecture and training variants under controlled conditions. That requires every component on the comparison path to be visible, configurable and testable. Mature libraries (Hugging Face Transformers, LitGPT, torchtune) implement many model families, but each variant is usually a separate model class, which makes single-variable comparison harder to audit. Compact references (nanoGPT, minGPT) are readable but are now deprecated or semi-archived according to their own README files (checked 20 December 2026).

## Decision

1. Implement the baseline decoder-only Transformer in plain PyTorch inside this repository, with each variable (normalisation, attention head grouping, positional representation, feed-forward activation and width, depth, width, context length) selected by configuration rather than by separate classes.
2. Validate mathematical correctness (shapes, causal masking, gradient checks, parameter count) before adding any variant.
3. Reuse existing libraries where they improve reliability and are not the subject of an experiment:
   - Tokenisers: Hugging Face Tokenizers or SentencePiece, or artefacts from Indic Tokenizer Lab.
   - Parameter-efficient fine-tuning: PEFT, compared against an in-repository LoRA reference for correctness.
   - Data loading: Hugging Face Datasets only where its caching does not hide preprocessing steps from the dataset manifest.
4. Do not copy model code from other repositories without recording its origin and licence.

## Consequences

- More code to maintain than a wrapper, but each controlled variable is a single configuration field with a unit test.
- Results are comparable only within Model Forge's implementation. Cross-checks against a reference implementation (for example, loading an equivalent configuration in Transformers and comparing logits) are planned for Milestone 1.
