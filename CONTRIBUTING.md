# Contributing to Model Forge

*How to propose changes, run experiments and keep results trustworthy.*

Model Forge is at Milestone 0 and has no code yet. No licence has been chosen ([decision 0002](docs/decisions/0002-licence.md)), so external code contributions cannot be accepted until one is. Discussion, review of the design and reference checks are welcome.

## Before You Start

1. Read [`AGENTS.md`](AGENTS.md) and [`docs/PROJECT_STATUS.md`](docs/PROJECT_STATUS.md).
2. Check [`docs/ROADMAP.md`](docs/ROADMAP.md): work belongs to the current milestone unless agreed otherwise.
3. For a design change, open an issue or add a decision record in `docs/decisions/` first.

## Code Contributions

- Keep experiments reproducible and configurations checked in.
- Add tests for every change. Model code needs tests for tensor shapes, causal masking, gradient correctness, parameter count, checkpoint resume and tokeniser compatibility.
- Use typed interfaces and explicit, readable error messages.
- Record the origin and licence of any code adapted from another project.
- Keep documentation-only changes and feature changes in separate pull requests.

## Data Contributions

- Verify dataset licences and redistribution terms before adding any data reference.
- Add a dataset manifest ([`docs/DATASETS.md`](docs/DATASETS.md)); never commit the data itself or model weights.
- Record model and data revisions and hashes.

## Experiment Contributions

- Write the experiment record before running it ([`docs/experiments/README.md`](docs/experiments/README.md)).
- Follow [`docs/EXPERIMENTAL_PROTOCOL.md`](docs/EXPERIMENTAL_PROTOCOL.md): record every control, state what is held constant, use multiple seeds and report uncertainty.
- Submit failed and inconclusive results too.
- Do not present tiny-model results as evidence of broad language capability.

## Documentation

- UK English, no contractions, no em or en dashes, dates written as 20 December 2026, Title Case headings.
- Every new reference must be verified and added to [`docs/RELATED_WORK.md`](docs/RELATED_WORK.md), or listed as pending verification.
- Update `docs/PROJECT_STATUS.md` and `CHANGELOG.md` with every meaningful change.

## Security

- Never commit credentials or secrets.
- Do not add code that loads untrusted pickle files or executes code from downloaded models or datasets.
