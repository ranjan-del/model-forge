# Experimental Protocol

*The rules every Model Forge experiment follows so that its result can be trusted and reproduced.*

This protocol applies from the first recorded run. An experiment that does not meet it may be kept as exploratory work but cannot support a claim in any document.

## Experimental Controls

Every experiment records:

| Control | What to record |
|---|---|
| Git commit | Full commit hash; the working tree must be clean. |
| Dataset version and hash | Dataset manifest identifier and SHA-256 hash of each split. |
| Tokeniser version | Tokeniser reference, revision and hash of its files. |
| Model configuration | The full configuration file, not a summary. |
| Parameter count | Analytic count and instantiated count; they must match. Report embedding and non-embedding parameters separately. |
| Training-token budget | Total tokens seen in training, and tokens per parameter. |
| Random seed | Every seed used (model initialisation, data order, dropout). |
| Hardware | CPU model and core count, accelerator model and memory, system memory. |
| Software versions | Python, PyTorch, CUDA where used, and a locked dependency file. |
| Optimiser configuration | Optimiser, learning rate, schedule, warm-up, weight decay, betas, gradient clipping, accumulation. |
| Training duration | Wall-clock time, with setup time separated from training time. |
| Peak memory | Peak process memory and peak accelerator memory. |
| Checkpoint identifiers | Every saved checkpoint and the one used for evaluation. |
| Evaluation protocol | Evaluation datasets, metrics, number of samples and decoding settings. |

## What Is Held Constant

Every comparison must state, before any run starts, which of these is held constant:

- Parameter count (total or non-embedding).
- Training compute (estimated floating-point operations).
- Training tokens.
- Wall-clock time on fixed hardware.
- Another named variable.

A comparison may hold more than one constant, but it must say which. Results from a parameter-matched comparison must not be described as compute-matched, and the reverse.

## Independent and Controlled Variables

- Each experiment declares its **independent variables** (the fields that differ between arms) and treats every other configuration field as **controlled**.
- The comparison tool rejects arms whose recorded configurations differ in any undeclared field.
- Change one variable at a time unless the experiment is an explicitly declared factorial design.

## Seeds and Uncertainty

- Use at least three seeds per arm where compute allows; state the number when fewer are used.
- Report the mean and the spread (standard deviation or a confidence interval, stating which).
- Run a seed-variance study on the baseline (Milestone 2) before claiming any architecture difference. A difference smaller than seed variance is reported as inconclusive.

## Evaluation Rules

- Evaluate on held-out data only; run the leakage audit first.
- Compare perplexity only between runs that share a tokeniser and evaluation text. Use bits per byte across tokenisers (`docs/METRICS.md`).
- Report per-language results for multilingual experiments, never only an average.
- Do not generalise results from small models to larger scales.

## Benchmark Measurement Rules

- Separate setup time from execution time.
- Include warm-up steps before timing throughput.
- Synchronise the accelerator before reading timers on GPU.
- Repeat timing measurements and keep the raw observations.
- Report all runs, including failed and inconclusive ones; do not select favourable runs.

## Pre-Registration

Write the experiment record (`docs/experiments/README.md` template) with research question, hypothesis, success criteria and failure criteria **before** running. Changes made after seeing results are recorded as amendments with a date and reason.

## Artefact Storage

- Do not commit datasets, model weights or large generated files to Git.
- Commit manifests, configurations, checksums, retrieval scripts, raw metric logs (when small) and reports.
- Record where large artefacts are stored and how to retrieve them.
