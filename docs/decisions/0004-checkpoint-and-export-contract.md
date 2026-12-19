# 0004 Versioned Checkpoint and Export Contract

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 20 December 2026 |
| Related | 0001 (scope) |

## Context

Model Forge distinguishes two kinds of saved state:

- A **training checkpoint** that must resume training exactly.
- An **exported checkpoint** that another tool, such as Inference Lab, can load and evaluate without Model Forge's training code.

The earlier documentation already required resumable checkpoints to hold more than weights. Decision 0001 makes the exported checkpoint the project's only outward interface.

## Decision

1. Both formats carry a `schema_version` field using semantic versioning. A breaking field change increments the major version.
2. The training checkpoint holds: model weights, optimiser state, scheduler state, mixed-precision scaler (when used), global step, data position, all random number generator states, model configuration, tokeniser reference and hash, dataset manifest hash, experiment identifier and code commit.
3. The exported checkpoint holds: weights in a non-executable tensor format, model configuration, tokeniser files and hash, optional generation configuration (separately hashed), a lineage record, a model card and a manifest listing the SHA-256 hash of every file.
4. Export validation reloads the exported files, verifies every hash and compares logits against the source training checkpoint on a fixed input within a stated tolerance. Mismatches are classified as `error` (refuse export) or `warning` (export with a recorded warning).
5. Pickle-based formats are not used for exported weights, because loading them can execute code.

## Open Questions

- Which tensor format to adopt. `safetensors` is the leading candidate; its licence and format specification are pending verification.
- Whether to also export a GGUF or ONNX variant for Inference Lab, or leave conversion to Inference Lab.
- The numerical tolerance for logit comparison on CPU and on GPU.
