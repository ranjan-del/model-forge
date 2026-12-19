# Related Work

*Published research that Model Forge builds on, with what each source supports and does not.*

All papers below were checked against their arXiv records on **20 December 2026** (title, author count, first submission date). Findings are taken from each paper's abstract unless stated otherwise. Author names are not reproduced here; the full author list is on each arXiv record.

## Architecture

| Title | Authors | First published | URL | Relevant finding | Limitation for our use | Relationship to Model Forge |
|---|---|---|---|---|---|---|
| Attention Is All You Need | 8 authors | 12 June 2017 | https://arxiv.org/abs/1706.03762 | Introduces the Transformer, based solely on attention. | Encoder-decoder translation model, not a decoder-only language model. | Foundation of the baseline architecture. |
| Fast Transformer Decoding: One Write-Head is All You Need | 1 author | 6 November 2019 | https://arxiv.org/abs/1911.02150 | Multi-query attention (MQA) shares keys and values across heads, reducing memory bandwidth in incremental decoding. | Benefit is mainly at inference time. | MQA variant in architecture experiments. |
| GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints | 6 authors | 22 May 2023 | https://arxiv.org/abs/2305.13245 | Grouped-query attention (GQA) uses an intermediate number of key-value heads; uptrained GQA reaches quality close to multi-head attention with speed comparable to MQA. | Studied at large scale with uptraining, not small models trained from scratch. | GQA variant; MHA versus GQA versus MQA experiment. |
| Layer Normalization | 3 authors | 21 July 2016 | https://arxiv.org/abs/1607.06450 | Normalises using statistics over a layer's summed inputs, independent of batch size. | Predates Transformers. | Baseline normalisation. |
| Root Mean Square Layer Normalization | 2 authors | 16 October 2019 | https://arxiv.org/abs/1910.07467 | RMSNorm drops re-centring and normalises by root mean square, reducing computation. | Speed claims are hardware and implementation dependent. | LayerNorm versus RMSNorm experiment. |
| RoFormer: Enhanced Transformer with Rotary Position Embedding | 6 authors | 20 April 2021 | https://arxiv.org/abs/2104.09864 | Rotary position embedding (RoPE) encodes absolute position with a rotation and gives explicit relative position dependency in attention. | Results reported on specific benchmarks and model sizes. | Positional representation experiment. |
| GLU Variants Improve Transformer | 1 author | 12 February 2020 | https://arxiv.org/abs/2002.05202 | Some gated linear unit variants in the feed-forward sublayer improve quality over ReLU or GELU. | Sequence-to-sequence setting. | Feed-forward activation experiment. |

## Scaling and Controlled Training

| Title | Authors | First published | URL | Relevant finding | Limitation for our use | Relationship to Model Forge |
|---|---|---|---|---|---|---|
| Scaling Laws for Neural Language Models | 10 authors | 23 January 2020 | https://arxiv.org/abs/2001.08361 | Loss follows power laws in model size, data and compute; width and depth have minimal effects within a wide range. | Fitted at larger scales; small-model behaviour may differ. | Motivates H4 and holding compute or tokens constant when comparing shapes. |
| Training Compute-Optimal Large Language Models | 22 authors | 29 March 2022 | https://arxiv.org/abs/2203.15556 | Over 400 models trained; for compute-optimal training, model size and training tokens should scale equally. | Large compute budgets; not reproducible on CPU. | Informs how training-token budgets are set and reported. |
| Pythia: A Suite for Analyzing Large Language Models Across Training and Scaling | 13 authors | 3 April 2023 | https://arxiv.org/abs/2304.01373 | 16 models from 70M to 12B parameters, trained on public data in the same order, with 154 checkpoints each and tools to reconstruct the dataloaders. | GPU-scale; English-centric data. | Closest precedent for controlled, reproducible training suites. Its data-order control is a model for our manifests. |
| Cramming: Training a Language Model on a Single GPU in One Day | 2 authors | 28 December 2022 | https://arxiv.org/abs/2212.14034 | Studies what a Transformer language model trained from scratch can reach on one consumer GPU in one day, re-analysing the pretraining pipeline. | Masked language modelling, not decoder-only. | Precedent for budget-constrained training research. |
| TinyStories: How Small Can Language Models Be and Still Speak Coherent English? | 2 authors | 12 May 2023 | https://arxiv.org/abs/2305.07759 | A synthetic dataset of simple short stories that lets very small models produce coherent English. | Synthetic, English only, narrow domain. | Candidate small corpus for Milestone 1 and 2 (licence pending verification). |

## Data Quality

| Title | Authors | First published | URL | Relevant finding | Limitation for our use | Relationship to Model Forge |
|---|---|---|---|---|---|---|
| Deduplicating Training Data Makes Language Models Better | 7 authors | 14 July 2021 | https://arxiv.org/abs/2107.06499 | Common datasets contain many near duplicates; deduplication reduces memorised output, needs fewer training steps for equal or better accuracy, and reduces train-test overlap affecting over 4% of some validation sets. | Large web corpora; tools designed for that scale. | Supports H6 and the deduplication and leakage checks. |
| The Pile: An 800GB Dataset of Diverse Text for Language Modeling | 12 authors | 31 December 2020 | https://arxiv.org/abs/2101.00027 | An 825 GiB English corpus from 22 subsets, used to evaluate models across components. | English only; very large. | Reference for multi-component corpus evaluation. Its use of bits per byte is pending verification. |

## Fine-Tuning

| Title | Authors | First published | URL | Relevant finding | Limitation for our use | Relationship to Model Forge |
|---|---|---|---|---|---|---|
| LoRA: Low-Rank Adaptation of Large Language Models | 8 authors | 17 June 2021 | https://arxiv.org/abs/2106.09685 | Freezes pretrained weights and injects trainable low-rank matrices, greatly reducing trainable parameters. | Evaluated on large pretrained models. | LoRA versus full fine-tuning experiment. |
| QLoRA: Efficient Finetuning of Quantized LLMs | 4 authors | 23 May 2023 | https://arxiv.org/abs/2305.14314 | Backpropagates through a frozen 4-bit quantised model into LoRA adapters, enabling a 65B model to be fine-tuned on one 48GB GPU. | Requires GPU quantisation kernels. | QLoRA experiment, GPU only, deferred until budgeted. |

## Pending Verification

| Item | What must be checked |
|---|---|
| The Pile paper's use of bits per UTF-8 byte | Section and wording in the full paper. |
| TinyStories dataset licence | Dataset card terms. |
| `safetensors` format | Licence and specification for decision 0004. |
| Small-model evaluation suites for Indian languages | Candidate benchmarks and their licences. |
