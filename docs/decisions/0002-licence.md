# 0002 Licence

| Field | Value |
|---|---|
| Status | Pending owner decision |
| Date | 20 December 2026 |
| Recommendation | Apache License 2.0 |

## Context

The repository has no `LICENSE` file. Without a licence, others have no permission to use, copy or modify the work, which blocks outside contribution and reuse. The repository currently holds documentation only, so choosing a licence now does not relicense any existing code.

Model Forge is expected to reuse or interoperate with several Python projects. Their licences, as reported by the GitHub API on 20 December 2026, are:

| Project | Licence |
|---|---|
| Hugging Face Transformers, PEFT, Accelerate, Datasets, Tokenizers | Apache-2.0 |
| LitGPT | Apache-2.0 |
| SentencePiece | Apache-2.0 |
| torchtune | BSD-3-Clause |
| nanoGPT, minGPT | MIT |
| PyTorch | BSD-style (GitHub reports `NOASSERTION`; the `LICENSE` file is BSD-style) |
| Megatron-LM | Custom BSD-style notice (GitHub reports `NOASSERTION`) |

## Options

| Option | Advantages | Disadvantages |
|---|---|---|
| Apache License 2.0 | Permissive; explicit patent grant; matches most of the Python model ecosystem; compatible with MIT and BSD dependencies. | Requires a `NOTICE` file when one is used, and change statements in modified files. |
| MIT | Very short and permissive; matches nanoGPT and minGPT. | No explicit patent grant. |
| BSD-3-Clause | Permissive; matches PyTorch and torchtune. | No explicit patent grant. |

## Recommendation

Adopt the **Apache License 2.0** for source code and documentation. Its explicit patent grant suits a project that implements published model techniques, and it aligns with the libraries Model Forge is most likely to reuse.

## Separate Concerns

- **Datasets and model weights are not covered** by the code licence. Each dataset keeps its own licence, recorded in its manifest (see `docs/DATASETS.md`). Exported checkpoints inherit restrictions from their training data and must state them in the model card.
- Code copied from MIT or BSD projects keeps its original copyright and licence notice.

## Decision

Pending. Until the owner decides, the README states that no licence has been chosen and contributors should not assume any usage rights.
