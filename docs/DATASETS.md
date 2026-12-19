# Datasets

*How Model Forge selects, records and audits training and evaluation data.*

**No dataset has been selected or downloaded.** Choosing the first corpus is a Milestone 0 exit criterion.

## Selection Criteria

A dataset may be used only when:

1. Its licence permits model training, and its redistribution terms are known.
2. Its source, version and acquisition date can be recorded.
3. It can be retrieved reproducibly by a script, or is small enough to fixture.
4. Its size fits the compute budget for the milestone (CPU-first).
5. For multilingual work, per-language composition can be measured.

## Candidates Under Consideration

None of these has been reviewed. Licences and terms must be verified from the dataset card before any use.

| Candidate | Why considered | Language | Licence | Status |
|---|---|---|---|---|
| TinyStories (see `docs/RELATED_WORK.md`) | Designed for very small models to produce coherent text; suits CPU baseline runs. | English | Pending verification | Proposed |
| A Wikipedia dump subset per language | Available in English and many Indian languages, versioned by dump date. | Multilingual | Pending verification | Proposed |
| Indian-language web or news corpora | Needed for multilingual experiments in Milestone 5. | Indian languages | Pending verification | Proposed |
| Synthetic test fixtures generated in the repository | Deterministic unit and integration tests. | Any | Repository licence (decision 0002) | Proposed |

## Dataset Manifest

Every dataset used in an experiment has a manifest committed to the repository. The data itself is not committed.

| Field | Content |
|---|---|
| `manifest_id` | Unique identifier. |
| `schema_version` | Manifest schema version. |
| `source` | Name and URL of the original source. |
| `version` | Source version, dump date or revision. |
| `licence` | Licence identifier and a link to its terms. |
| `redistribution` | Whether the text may be redistributed; if not, only the retrieval script is shared. |
| `acquired_on` | Acquisition date. |
| `retrieval` | Script path and command to reproduce the download. |
| `preprocessing` | Ordered list of steps with parameters. |
| `deduplication` | Exact and near-duplicate method, thresholds and removed counts. |
| `composition` | Bytes, documents and tokens per language and domain. |
| `splits` | Split method, seed, and SHA-256 hash of each split. |
| `leakage_audit` | Train and validation overlap results and method. |

## Leakage and Deduplication Checks

- Exact duplicates: hash normalised documents; remove repeats before splitting.
- Near duplicates: a CPU-feasible method (for example MinHash over character or word n-grams); method and threshold recorded. The choice of method is an open research gap.
- Train and validation overlap: after splitting, measure exact and near-duplicate overlap between splits and long shared substrings. Report the overlap rate in the manifest.
- Evaluation sets for task probes are checked against the training corpus the same way.

## Privacy and Safety

- Do not use data containing personal information unless its licence and purpose allow it, and document how it was handled.
- Treat downloaded datasets as untrusted input: validate formats, never execute code shipped with a dataset, and run retrieval scripts only after review.

## Related Projects

Indic Tokenizer Lab, a separate project, may supply tokenisers and tokenisation measurements for Indian languages. Model Forge records any such tokeniser by reference and hash, as with any other tokeniser.
