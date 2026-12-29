# Research Reproducibility Guide

**Project:** AI-Powered Community-Based Road Safety and Route Intelligence System  
**Scope:** EXP01–EXP11 — recorded model evaluation, archived computation replay, and controlled end-to-end integration.

## 1. Reproduction scope and access requirements

This guide describes how to inspect the recorded research evidence, replay the computational methods, and optionally rerun model training. These are distinct tasks:

| Level | Purpose | Required artifacts |
|---|---|---|
| A — Evidence audit | Verify recorded archive integrity and examine reported results | Original archives, checksum files, manifests, saved reports |
| B — Model evaluation and integration replay | Repeat evaluation and computational validation without retraining | Notebook source, archived configurations, exact checkpoints, prepared test data, selected images, reference inputs and software environment |
| C — Full training reproduction | Retrain the task-specific models using their original protocols | Everything in B, plus exact training/validation splits, original training settings, seeds, software versions and appropriate compute |

The notebook and artifact inventory is maintained in [EXPERIMENT_REGISTRY.md](EXPERIMENT_REGISTRY.md). Dataset identification and access conditions are in [DATASET_PROVENANCE.md](DATASET_PROVENANCE.md).

The current notebooks and archives are maintained privately. The guide is not a claim that they are downloadable by an unauthenticated researcher. Author approval and appropriate source licenses are required before sharing any restricted material. Exact version IDs, dataset membership and all archived runtime dependencies must be verified before claiming a complete independent reproduction.

## 2. Preserve the original evidence

Before changing a notebook, configuration or dataset:

1. Keep the original Kaggle notebook source and its saved version identifier, where available.
2. Export the two EXP08 draft notebooks independently; retain the original code as well as archived output and recovery evidence. A source-size limitation prevented their commit as normal saved versions. Do not use this technical limitation as evidence of model failure.
3. Keep original checkpoint binaries, dataset manifests, class mappings, split inventories, configuration files, and recorded test metrics.
4. Retain the original EXP09 and EXP10 reference archives and the EXP11 final backup and supplement.
5. Work with copies in a new reproduction directory; do not overwrite the archived evidence.

### Recorded EXP11 backup files

| File | Purpose |
|---|---|
| `EXP11_FINAL_RESEARCH_BACKUP.zip` | Original consolidated archive containing 181 verified evidence files |
| `EXP11_FINAL_RESEARCH_BACKUP.sha256` | SHA-256 checksum file |
| `EXP11_FINAL_BACKUP_VERIFICATION.json` | Archive verification report |
| `EXP11_FINALIZATION_SUPPLEMENT_v1.1.zip` | Four additional environment/discovery/integrity evidence files |
| `EXP11_FINALIZATION_SUPPLEMENT_v1.1.sha256` | Supplement checksum file |

The EXP11 log reports the following expected digests:

```text
EXP11_FINAL_RESEARCH_BACKUP.zip
967f2d7b4de0acb82427f7b47e87f4c8c97955fa80183c12401aa339372fb935

EXP11_FINALIZATION_SUPPLEMENT_v1.1.zip
593b7fd8dd304469e869f153723b0dbfc89420149e62e66e3adc061db783eb9d
```

These values are recorded from the experiment outputs; they must be independently recomputed on the actual copies before use.

### Optional independent archive integrity check

Save the following as a separate local Python script in the directory containing both original ZIP files and run it with Python 3. It reads the archives and does not execute experiment code or extract files.

```python
from pathlib import Path
import hashlib
import zipfile

expected = {
    "EXP11_FINAL_RESEARCH_BACKUP.zip":
        "967f2d7b4de0acb82427f7b47e87f4c8c97955fa80183c12401aa339372fb935",
    "EXP11_FINALIZATION_SUPPLEMENT_v1.1.zip":
        "593b7fd8dd304469e869f153723b0dbfc89420149e62e66e3adc061db783eb9d",
}

for name, expected_digest in expected.items():
    path = Path(name)
    if not path.is_file():
        raise FileNotFoundError(path)
    digest = hashlib.sha256()
    with path.open("rb") as stream:
        for block in iter(lambda: stream.read(1024 * 1024), b""):
            digest.update(block)
    if digest.hexdigest() != expected_digest:
        raise ValueError(f"SHA-256 mismatch: {name}")
    with zipfile.ZipFile(path) as archive:
        bad_member = archive.testzip()
        if bad_member is not None:
            raise ValueError(f"ZIP CRC failure: {name}: {bad_member}")
    print(f"PASS: {name}")
```

This check verifies archive bytes and ZIP CRC against the recorded expectation. It does not replace manifest-level payload verification, source authenticity review or computational evaluation. Review the original manifest and verification JSON for the individual member checks. Extract only trusted, reviewed archives to a separate working directory.

## 3. Environment and input preparation

The original research was conducted in Kaggle. For historical model runs, use each experiment's archived environment and training/evaluation settings. Do not substitute current defaults for unspecified values.

The EXP11 environment evidence records Python 3.13.16, PyTorch 2.11.0+cu130, Torchvision 0.26.0+cu130, Ultralytics 8.4.220, NumPy 2.1.3, Pandas 2.3.3, SciPy 1.16.3, scikit-learn 1.6.1, NetworkX 3.7, Pillow 13.0.0 and Matplotlib 3.10.0. Two Tesla T4 GPUs were available; the selected EXP11 inference/benchmark device was cuda:0. This is an archived integration environment, not a universal dependency lock for the earlier training experiments.

Use the exact recorded original input package for EXP11 where authorized:

- Kaggle dataset owner/slug: `sohugmia/exp11-integration-input-v1-0`
- Observed extracted mount: `/kaggle/input/datasets/sohugmia/exp11-integration-input-v1-0`
- Manifest: `EXP11_INPUT_MANIFEST.json`
- Expected manifest SHA-256: `7a13ff116f536fa111c4b6ad60a1bfd7577b3efb8f406d866e1870b319ddf616`
- Checkpoint registry, archived configurations and EXP09/EXP10 reference evidence.

Kaggle mount paths and installed package availability may differ by environment. Confirm inputs using the manifest rather than relying on a hard-coded mount. For trusted local weights, verify the checkpoint hashes before loading. Do not load untrusted serialized PyTorch files.

## 4. Component experiment reproduction (EXP01–EXP08)

Consult the corresponding notebook and archived configuration from the registry.

1. Obtain the exact permitted dataset release and project-specific prepared files.
2. Verify dataset inventory, class mapping, annotations and split membership against archived records.
3. Confirm image preprocessing, model architecture, checkpoint initialization, training settings and software versions. Preserve the original threshold selections.
4. For evaluation-only reproduction, use the stored checkpoint and original test split. Do not start a new training run.
5. Recompute classification accuracy and macro F1, or detector precision, recall, mAP50 and mAP50–95, as applicable to the experiment's original test protocol.
6. Compare the recomputed values with the archived metrics and record any discrepancy, including changes in dependencies or evaluation settings.
7. For full retraining, use the recorded parameters and split manifests; stochastic training and hardware differences can lead to different results. Report deviations rather than pretending that new results are exact replicas.

EXP04 training/validation split counts were reconstructed and exact individual assignments are unresolved. EXP07 upstream dataset version and reuse terms remain unresolved. EXP07 and EXP08 used different prepared test populations, so their recorded metrics are not a controlled comparison on an identical test set.

## 5. EXP09 and EXP10 computational replay

### EXP09: dynamic road hazard assessment

Use the archived incident fixtures, hazard taxonomy, half-lives, lifecycle rules and segment aggregation records. Evidence freshness uses:

```text
F(t) = 2^(-t/h)
```

where t is elapsed age and h is the applicable half-life. Evidence freshness and physical severity are distinct. Expiry does not establish physical hazard removal or release an authorized closure.

Replay the 22 archived dynamic cases and 192 aggregation records, checking lifecycle decisions, unresolved dimensions, closure persistence and recorded values rather than recalibrating the policy.

### EXP10: risk-aware routing

Use the original synthetic undirected graph, 10 nodes, 19 bidirectional edges, archived snapshots, origin–destination pairs, methods and reference parameters:

| Parameter | Reference value |
|---|---:|
| alpha | 1.0 |
| lambda | 2.0 |
| mu | 2.0 |
| unknown_traffic_fallback | 0.5 |
| uncertain_traffic_floor | 0.5 |

Replay the shortest-distance, fastest estimated-time and risk-aware objectives using their recorded definitions, confirmed closure constraints and missing-evidence rules. Match the 288 archived route records and 2,208 archived sensitivity calculations using the archived objective values, configurations and comparison rules. This is reproduction of controlled computations, not empirical parameter calibration.

## 6. End-to-end integration reproduction (EXP11)

The original notebook is linked in [EXPERIMENT_REGISTRY.md](EXPERIMENT_REGISTRY.md). Use the original notebook sequence and input package, keeping each cell's artifact outputs in a separate reproduction working directory.

| Stage | Purpose | Recorded checks / outputs |
|---|---|---|
| 01 / 01A | Computational environment and environment evidence | Recorded environment report |
| 02–03 | Package discovery and checkpoint/reference integrity | 6 checkpoints, 26 direct payloads, 3 extracted reference packages |
| 04A–04B | Dependency setup and model loading | Six selected AI models |
| 05A | Unified inference smoke test | Functional model loading/inference evidence |
| 05B.1–05B.4 | Dataset discovery, image selection, real-image inference and visualization | 30 unique images; 180 successful operations; 30 visualizations |
| 06 | Standardized observation generation | 180 observations, 95 boxes, 47 unverified candidates |
| 07 | Controlled community verification | 14/14 expected scenario decisions; simulated votes only |
| 08 | Dynamic hazard assessment integration | 22/22 archived dynamic cases; 192/192 archived segment records; 52 incident and 76 segment snapshot records |
| 09 | Routing integration | 288/288 archived routes; 96 integrated routes; zero known-closure violations |
| 10 | Robustness, sensitivity and lineage | 2,208/2,208 archived sensitivity cases; 736 integrated sensitivity routes |
| 11 | Performance and failure analysis | 180 timed inference calls, 30 six-model cycles, 960 routing queries |
| 12 | Evidence consolidation and backup | 181 evidence files; manifest and archive integrity checks |

### Selected checkpoint identities

| Experiment | File |
|---|---|
| EXP02 | `EXP02_best.pth` |
| EXP03 | `EXP03_best.pt` |
| EXP04 | `EXP04_best.pt` |
| EXP05 | `EXP05_best.pt` |
| EXP06 | `EXP06_best.pth` |
| EXP08 | `EXP08_best.pt` |

Verify these files using the original input manifest and checkpoint registry. Use the archived model-specific class mappings, preprocessing, image manifest and inference settings; do not substitute newly chosen inputs or thresholds while claiming exact replay.

The 30-image sample is not an independent test dataset. A successful inference operation means the model executed, not necessarily that the prediction was correct.

## 7. Validate reproduced outputs

For EXP11, compare the new report files with the original archived records. The following are key acceptance targets for reproduction of the specified controlled cases:

- Six selected checkpoints match recorded identities.
- 180 model–image records are present across the same 30 images; no pair is missing or duplicated.
- Observation counts and evidence lineage match the archived records.
- All 14 community verification cases reproduce the expected decision; there were no real community users.
- 96 integrated route cases and 736 sensitivity route cases satisfy their tested objective-specific optimality and known-closure constraints.
- The hidden closure challenge exposes one encounter before the closure is known and avoids it when the closure is observed.
- In the AI-evidence ablation diagnostic, all 14 verification decisions remain unchanged under the tested rules.
- Invalid inputs are rejected as specified; a fully blocked network yields no feasible route.
- Missing evidence retains uncertainty and does not imply a road is safe.

Treat timing as a measured distribution, not a deterministic equality check. The archived EXP11 six-model cycles had median 79.62 ms and P95 493.50 ms on the stated limited benchmark. Measure latency again using equivalent warm-up, synchronization, input selection and loop settings, reporting the actual hardware and versions. Do not substitute inference latency for full application latency.

## 8. Report reproduction status and deviations

A reproduction report should record:

- notebook versions and code hashes;
- dataset releases, prepared split manifests and source hashes;
- model checkpoint hashes and runtime package versions;
- the relevant archived reference report and new output record counts;
- metric differences, comparison tolerances, failed checks and newly observed limitations;
- whether the activity was archive inspection, evaluation-only replay or retraining.

Report missing artifacts, unresolved provenance and unverified configuration explicitly. Do not present an unavailable dependency as reproduced. The repository currently documents controlled computational research, not independently reproduced deployment effectiveness or verified road safety improvement.

## 9. Repository release checklist

- [ ] Original notebook exports and exact saved versions recorded.
- [ ] Original archive integrity and individual manifest payloads verified.
- [ ] Dataset provenance, license conditions and permitted artifacts reviewed.
- [ ] Checkpoint redistribution permission and software/model terms checked.
- [ ] Sensitive or restricted material excluded from public releases.
- [ ] Authorized artifact links tested with appropriate access permissions.
- [ ] Data and code availability statement updated to accurately reflect release status.

This guide documents the original workflow and expected archived outcomes. It has not itself executed the experiments, retrieved private notebook contents, or established a new independent reproduction.
