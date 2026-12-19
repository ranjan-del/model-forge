# Experiments

*Records of every Model Forge experiment, including failed and inconclusive ones.*

**No experiments have been run.** The first planned experiments are listed below; each gets its own record when it is designed.

## Rules

- One folder per experiment: `docs/experiments/MF-EXP-NNNN-short-name/`.
- Each folder holds `README.md` (the record below) and `manifest.yaml` (machine-readable copy of the controls).
- Write the record before running. Later changes are dated amendments.
- Failed and inconclusive experiments are kept and never deleted.
- Raw results that are small are committed; large artefacts are referenced by location and checksum.
- Follow `docs/EXPERIMENTAL_PROTOCOL.md`.

## Planned Experiments

| Id | Question | Milestone | Status |
|---|---|---|---|
| MF-EXP-0001 | How large is seed variance of validation BPB for the baseline configuration? | 2 | Proposed |
| MF-EXP-0002 | Does resumed training reproduce uninterrupted training exactly on CPU? | 2 | Proposed |
| MF-EXP-0003 | How much does near-duplicate removal change validation BPB? | 3 | Proposed |
| MF-EXP-0004 | LayerNorm versus RMSNorm at matched parameters and training tokens. | 4 | Proposed |
| MF-EXP-0005 | MHA versus GQA versus MQA at matched parameters and training tokens. | 4 | Proposed |
| MF-EXP-0006 | Depth versus width at matched non-embedding parameters. | 4 | Proposed |

## Experiment Record Template

```markdown
# MF-EXP-NNNN Title

| Field | Value |
|---|---|
| Status | Proposed / Running / Complete / Failed / Inconclusive |
| Created | DD Month YYYY |
| Milestone | N |

## Research Question
## Hypothesis
## Baseline
## Independent Variables
## Controlled Variables
State what is held constant: parameters, compute, training tokens, or other.
## Dataset
Manifest id and hashes.
## Hardware
## Configuration
Path to configuration files and git commit.
## Metrics
## Success Criteria
## Failure Criteria
## Execution Instructions
Exact commands.
## Raw Results
Location of raw logs and checksums.
## Statistical Analysis
Seeds, mean, spread, test used.
## Conclusion
## Limitations
## Follow-Up Experiments
## Amendments
Dated changes after the record was first written.
```

## Manifest Template

```yaml
experiment_id: MF-EXP-NNNN
schema_version: 0.1.0
git_commit: <full hash>
dataset_manifest: <id and hash>
tokenizer: {ref: <ref>, hash: <sha256>}
model_config: configs/<file>.yaml
parameter_count: {total: 0, non_embedding: 0}
training_tokens: 0
seeds: [0, 1, 2]
held_constant: [parameters, training_tokens]
independent_variables: [model.norm]
hardware: {cpu: <model>, cores: 0, ram_gb: 0, accelerator: none}
software: {python: <version>, torch: <version>, lockfile: <path>}
optimizer: {name: adamw, lr: 0.0, schedule: <name>, warmup_steps: 0}
evaluation_protocol: <id>
```
