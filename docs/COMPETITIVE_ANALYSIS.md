# Competitive Analysis

*Existing training frameworks compared with Model Forge, and where Model Forge can add value.*

Repository metadata (licence, creation date, maintenance notes) was checked through the GitHub API and each project's README on **20 December 2026**. Capability descriptions come from each project's own description and README. Claims marked "evidence pending" have not yet been checked against documentation or code and must not be repeated as fact.

The matrix is split into two tables for readability; rows align by solution.

## Matrix Part 1: What Each Solution Does

| Existing solution | Problem addressed | Supported capabilities | Technical architecture | Evaluation methodology |
|---|---|---|---|---|
| nanoGPT (https://github.com/karpathy/nanoGPT) | Simple, fast training and fine-tuning of medium-sized GPTs. | GPT-2-style training, fine-tuning, optional GPT-2 weight loading. | About 300-line `train.py` and 300-line `model.py` in PyTorch (per README). | Reproduces GPT-2 (124M) loss on OpenWebText (per README). |
| nanochat (https://github.com/karpathy/nanochat) | Low-cost end-to-end chat model training. | Described as "the best ChatGPT that $100 can buy" (GitHub description). | Evidence pending. | Evidence pending. |
| minGPT (https://github.com/karpathy/minGPT) | Small, clean, educational GPT implementation. | Model, BPE encoder, trainer, demo projects. | Three-file PyTorch library (per README). | Demonstration projects. |
| Hugging Face Transformers (https://github.com/huggingface/transformers) | Model definitions for many architectures. | Many model families, pretrained weight loading, training utilities. | One class per model family with shared base classes. | External; no built-in controlled-comparison protocol (evidence pending). |
| LitGPT (https://github.com/Lightning-AI/litgpt) | Pretraining, fine-tuning and deployment recipes. | "20+ high-performance LLMs with recipes to pretrain, finetune and deploy at scale" (GitHub description). | Recipe and configuration driven. | Evidence pending. |
| torchtune (https://github.com/meta-pytorch/torchtune) | PyTorch-native post-training. | SFT, distillation, DPO, PPO, GRPO, quantisation-aware training, LoRA and QLoRA (per README). | YAML-configured recipes over PyTorch model implementations. | Evaluation recipes (per README). |
| PEFT (https://github.com/huggingface/peft) | Parameter-efficient fine-tuning. | LoRA and other adapter methods. | Wraps Transformers models. | Not a benchmark framework. |
| Accelerate (https://github.com/huggingface/accelerate) | Running PyTorch training across devices. | Device placement, distributed launch, mixed precision. | Thin layer over PyTorch. | Not applicable. |
| Megatron-LM (https://github.com/NVIDIA/Megatron-LM) | Distributed pre-training and post-training at scale. | Tensor, pipeline and data parallelism. | Large-scale GPU framework. | Evidence pending. |
| Pythia (https://github.com/EleutherAI/pythia) | Studying models across training and scale. | 16 models with 154 checkpoints each, reproducible dataloaders (per paper abstract). | Fixed model suite with released checkpoints. | Case studies on memorisation, term frequency and bias. |

## Matrix Part 2: Gaps, Overlap and Reuse

| Existing solution | Known limitations | Evidence for limitations | Overlap with Model Forge | Differentiation opportunity | Reusable components | Licence |
|---|---|---|---|---|---|---|
| nanoGPT | Deprecated. | README note dated November 2025 states it is "very old and deprecated". | Small GPT training loop. | Configuration-selected variants, lineage, enforced controls. | Reference for loop structure and correctness cross-checks. | MIT |
| nanochat | Scope is a full chat pipeline, not controlled comparison. | Evidence pending. | Small-budget training. | Controlled single-variable experiments. | To be assessed. | MIT |
| minGPT | Semi-archived. | README note dated January 2023. | Educational baseline. | Experiment protocol and reproducibility checks. | Reference for readable model code. | MIT |
| Hugging Face Transformers | Variants are separate model classes, so single-variable comparison needs custom code (evidence pending). | Evidence pending. | Model definitions. | One configurable model with declared-variable comparison. | Tokenisers, logits cross-check for correctness tests. | Apache-2.0 |
| LitGPT | Oriented towards supported model families and scale (evidence pending). | Evidence pending. | Pretraining and fine-tuning recipes. | Small CPU-first controlled experiments, multilingual focus. | Configuration patterns; to be assessed. | Apache-2.0 |
| torchtune | No longer actively maintained. | README states development wound down in 2025. | Fine-tuning recipes, LoRA, QLoRA. | Joint pretraining and fine-tuning comparison under one protocol. | Recipe design ideas only, given maintenance status. | BSD-3-Clause |
| PEFT | Fine-tuning only. | Scope per GitHub description. | LoRA, QLoRA. | Comparison of adaptation methods under fixed budgets. | LoRA and QLoRA implementations (decision 0003). | Apache-2.0 |
| Accelerate | Infrastructure only. | Scope per GitHub description. | Mixed precision, device handling. | Not a competitor. | Optional device and precision handling. | Apache-2.0 |
| Megatron-LM | Built for large multi-GPU clusters. | Scope per GitHub description. | Training engine. | Affordable hardware, small models. | Unlikely at Model Forge's scale. | Custom BSD-style notice; review before reuse |
| Pythia | Fixed suite; not a tool for running new controlled variants; GPU scale. | Paper abstract. | Reproducible training, checkpoints across training. | Lets users define new single-variable comparisons on small budgets, including multilingual data. | Methodology for data-order control. | Apache-2.0 |

## Summary of Differentiation

No solution reviewed so far presents, as its central feature, **declared independent and controlled variables that the tool enforces when comparing runs**, combined with CPU-first small multilingual experiments and lineage carried into exported checkpoints. This is a working conclusion from project descriptions and README files; a closer review of LitGPT, torchtune and Transformers documentation is required before it can be stated as established (see `docs/PROJECT_STATUS.md`, research gaps).
