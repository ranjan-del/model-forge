# Claude Instructions for Model Forge

Read [`AGENTS.md`](AGENTS.md) first, then [`docs/PROJECT_STATUS.md`](docs/PROJECT_STATUS.md). `AGENTS.md` is the full and authoritative instruction set; this file only repeats the rules that matter most.

## Key Rules

- Model Forge is a controlled, reproducible language model experimentation laboratory. It ends at a versioned, exported checkpoint with lineage. It does not serve models (decision 0001).
- The repository is at Milestone 0 with no code. Never describe a designed capability as implemented.
- Never invent results, citations or numbers. Unverified items go in a pending verification list.
- Every experiment follows `docs/EXPERIMENTAL_PROTOCOL.md`: record all controls, state what is held constant, use multiple seeds, report uncertainty. Use bits per byte across tokenisers.
- CPU-first. No GPU or paid cloud work without a written budget and approval.
- Do not skip the baseline and reproducibility milestones.
- After each meaningful task, update `docs/PROJECT_STATUS.md`, decision records, experiment records and `CHANGELOG.md`.
- UK English, no contractions, no em or en dashes, dates as 20 December 2026. Do not name owning organisations or individual people in repository files.
