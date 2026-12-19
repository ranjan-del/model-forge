# Limitations

*What Model Forge cannot do or claim, now and by design.*

## Current Limitations

| Limitation | Consequence |
|---|---|
| No code exists. | Nothing can be installed, run or tested. Every capability is at most Designed. |
| No dataset selected. | No experiment can be planned in detail until Milestone 0 is complete. |
| No experiment has been run. | Every hypothesis in `docs/RESEARCH.md` is untested. |
| No licence chosen. | Others have no permission to reuse the work (decision 0002). |
| Competitive analysis is based partly on project descriptions. | Several entries are marked evidence pending and may change. |

## Limitations by Design

| Limitation | Reason |
|---|---|
| Small models only, CPU-first. | Affordable, reproducible experiments come before scale. Findings may not transfer to larger models. |
| No foundation-model training. | Compute and data for competitive models are out of reach and out of scope. |
| No serving, inference endpoint or monitoring. | Ends at exported checkpoints (decision 0001). Inference measurement belongs to Inference Lab. |
| No custom CUDA kernels in early milestones. | Only introduced if profiling shows a measured need. |
| No bundled training corpora. | Licensing and redistribution limits; manifests and retrieval scripts are shared instead. |
| QLoRA and mixed precision depend on GPU support. | Those experiments are deferred until a GPU budget is approved. |

## Interpretation Limits

- Small-model results are not evidence of broad language capability.
- Differences smaller than seed variance are inconclusive.
- Perplexity is not comparable across tokenisers; bits per byte is required.
- Per-language bits per byte is not comparable across languages as a quality level.
- Task probes on small evaluation sets carry wide uncertainty and must report sample size.
