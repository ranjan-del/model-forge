# Metrics

*What Model Forge measures, how each metric is computed, and when it may be compared.*

No metric has been computed yet. This page defines the metrics so that the first implementation is consistent.

## Metric Definitions

| Metric | Definition | Comparable across tokenisers |
|---|---|---|
| Training loss | Mean next-token cross-entropy (natural log) over training tokens in a logging window. | No |
| Validation loss | Mean next-token cross-entropy over the full validation split. | No |
| Perplexity | `exp(validation loss)`, per token. | No |
| Bits per byte (BPB) | Total negative log-likelihood of the evaluation text in bits, divided by its UTF-8 byte count. | Yes, on identical evaluation text |
| Tokens per byte | Tokens produced by the tokeniser divided by UTF-8 bytes, per language slice. | Descriptive, used to explain BPB differences |
| Throughput | Training tokens processed per second, after warm-up, excluding evaluation and checkpoint time. | Only on identical hardware and software |
| Convergence | Steps and tokens needed to reach a stated validation loss or BPB threshold. | Within one tokeniser for loss; across tokenisers for BPB |
| Parameter efficiency | Validation BPB at a fixed parameter count, or parameters needed to reach a fixed BPB. | Yes, with BPB |
| Peak memory | Maximum resident memory of the training process; maximum allocated accelerator memory. | Only on identical hardware |
| Training time | Wall-clock training time with setup time reported separately. | Only on identical hardware |
| Downstream task accuracy | Accuracy on a named task probe with a stated number of examples. | Yes, if task and prompts are identical |
| Language-specific performance | BPB and task accuracy reported per language slice. | Yes, with BPB |
| Generalisation | Gap between training and validation BPB; performance on out-of-domain slices. | Yes, with BPB |
| Fine-tuning efficiency | Task quality per trainable parameter, per training token and per unit of training time. | Within one task |

## Bits per Byte

Per-token perplexity depends on how the tokeniser segments text. A tokeniser that produces fewer, longer tokens gives a different per-token loss for the same model quality. Bits per byte normalises by the length of the text itself.

For an evaluation text of `B` UTF-8 bytes, tokenised into `N` tokens with mean per-token cross-entropy `L` (in nats):

```text
BPB = (N * L) / (B * ln 2)
```

Rules:

- Compute `B` on the exact text that was tokenised, after the same normalisation, and before adding special tokens.
- Exclude special tokens (beginning and end of sequence, padding) from `N * L`, or state clearly that they are included.
- Use the same evaluation text for every arm.
- Report BPB per language. Indian-language scripts use more UTF-8 bytes per character than Latin script, so BPB levels differ between languages and must not be compared across languages as quality levels.

## Reporting

- Report every metric with its evaluation dataset, sample size and number of seeds.
- Report uncertainty (standard deviation or confidence interval across seeds).
- Store raw per-step logs, not only final values.
