# Computational Environment and Configuration

**Project:** AI-Powered Community-Based Road Safety and Route Intelligence System  
**Scope:** Archived EXP11 integration environment and guidance for reproducing earlier experiments.

## 1. Research platform

The computational experiments were conducted using Kaggle notebooks. EXP01–EXP08 investigated task-specific deep learning models; EXP09 and EXP10 developed the dynamic hazard assessment and routing methods. EXP11 integrated six previously trained models with those computational components without additional model training.

The environment below is the environment recorded during EXP11 CELL01A. It must not be interpreted as a verified software configuration for every earlier training run.

## 2. Recorded EXP11 environment

| Component | Recorded value |
| --- | --- |
| Platform | Kaggle |
| Python | 3.13.16 |
| Python compiler | GCC 13.3.0 |
| CUDA availability | True |
| Available GPUs | 2 × NVIDIA Tesla T4 |
| Reported memory per GPU | 14.5622 GiB |
| Selected inference and benchmark device | `cuda:0` |
| Integration input package available | True |

The reported availability of two GPUs does not imply that both were used for model inference.

### Python packages

| Package | Recorded version |
| --- | --- |
| torch | 2.11.0+cu130 |
| torchvision | 0.26.0+cu130 |
| ultralytics | 8.4.220 |
| numpy | 2.1.3 |
| pandas | 2.3.3 |
| scipy | 1.16.3 |
| scikit-learn | 1.6.1 |
| networkx | 3.7 |
| pillow | 13.0.0 |
| matplotlib | 3.10.0 |

The `+cu130` suffix is reproduced from the recorded package version strings. The exact CUDA driver and separately installed toolkit versions are not established by the supplied CELL01A output. This table is an environment snapshot, not a complete dependency lockfile.

## 3. Model configuration and input dependencies

The following task-specific checkpoints were selected for integration:

| Experiment | Architecture | Checkpoint relative to integration package |
| --- | --- | --- |
| EXP02 | MobileNetV3-Large | `checkpoints/EXP02_best.pth` |
| EXP03 | YOLOv8n | `checkpoints/EXP03_best.pt` |
| EXP04 | YOLOv8n | `checkpoints/EXP04_best.pt` |
| EXP05 | YOLOv8n | `checkpoints/EXP05_best.pt` |
| EXP06 | EfficientNet-B0 | `checkpoints/EXP06_best.pth` |
| EXP08 | YOLOv8n | `checkpoints/EXP08_best.pt` |

Original EXP11 input package location:

```text
/kaggle/input/datasets/sohugmia/exp11-integration-input-v1-0
```

The integration package contains archived model configuration records, class mappings, evaluation or preprocessing configurations, a checkpoint registry and reference evidence. Task-specific preprocessing and class mappings must be preserved; the selected models do not necessarily share the same input transformation or inference threshold. Verify checkpoint hashes against the archived registry before loading trusted checkpoint files.

For historical training reproduction, consult the corresponding experiment's archived configuration and notebook. EXP11's installed package versions must not be substituted for undocumented historical training versions, random seeds, hyperparameters or dataset split assignments.

## 4. Computational benchmarking conditions

The EXP11 benchmark used the selected CUDA device for the six-model inference measurements. The archived results summary and integration records should be used with the original timing code, warm-up procedure, input ordering and synchronization settings.

| Benchmark or measurement | Recorded value |
| --- | --- |
| Model warm-up operations | 36 |
| Timed model inference operations | 180 |
| Six-model cycles | 30 |
| Routing warm-up queries | 96 |
| Timed routing queries | 960 |
| Median six-model cycle latency | 79.62 ms |
| P95 six-model cycle latency | 493.50 ms |
| Baseline process-allocated GPU memory | 160.7764 MiB |
| Peak process-allocated GPU memory | 181.7456 MiB |
| Peak reserved GPU memory | 214 MiB |

The latency values characterize the recorded computational benchmark, not the full latency of a deployed mobile or web service. GPU memory figures describe the measured process/allocator rather than total device utilization. Timing and memory measurements may vary with hardware, system load, library builds and execution conditions.

## 5. Environment evidence preservation

The following metadata were recorded in the EXP11 CELL01A output:

| Evidence | Recorded value |
| --- | --- |
| Environment report | `EXP11_CELL01A_environment_report.json` |
| SHA-256 | `f6c2708e45a1700a58659db3904d72b34aadcabe7f6cdf056deeb90f0fdb7431` |
| Training performed in CELL01A | No |
| Inference performed in CELL01A | No |

Original report directory:

```text
/kaggle/working/experiment11_results/CELL01_ENVIRONMENT_VERIFICATION/
```

The finalization supplement preserved four evidence files:

- `EXP11_CELL01A_environment_report.json`
- `EXP11_CELL01A_environment_sha256.json`
- `EXP11_CELL02_discovery_report.json`
- `EXP11_CELL03_integrity_report.json`

**Supplement archive:** `EXP11_FINALIZATION_SUPPLEMENT_v1.1.zip`

**Recorded archive SHA-256:**

```text
593b7fd8dd304469e869f153723b0dbfc89420149e62e66e3adc061db783eb9d
```

The supplied notebook logs report successful supplement integrity checks, preservation of the original backup, verification of six checkpoints, 26 direct payload files and three extracted reference trees. The hashes above are transcribed from those preserved logs; this document does not constitute a new independent integrity check of the archive bytes.

## 6. Checking a reproduction environment

Before running any experiment in a new Kaggle session, record the actual installed environment. The following optional diagnostic is read-only and does not train models or perform inference.

```python
import sys
import importlib.metadata
import torch

print("Python:", sys.version)
packages = [
    "torch", "torchvision", "ultralytics", "numpy", "pandas",
    "scipy", "scikit-learn", "networkx", "pillow", "matplotlib"
]
for package in packages:
    try:
        print(f"{package}: {importlib.metadata.version(package)}")
    except importlib.metadata.PackageNotFoundError:
        print(f"{package}: not installed")

print("PyTorch CUDA build:", torch.version.cuda)
print("CUDA available:", torch.cuda.is_available())
for i in range(torch.cuda.device_count()):
    props = torch.cuda.get_device_properties(i)
    print(f"cuda:{i}: {props.name}, {props.total_memory / 2**30:.4f} GiB")
```

Compare the resulting report with the archived configuration. If dependencies or hardware differ, document the change and assess its effect on functional outputs, evaluation metrics and latency. Do not blindly reinstall packages into a working historical notebook or treat a changed environment as an exact reproduction.

## 7. Related research documentation

- [Experiment registry](EXPERIMENT_REGISTRY.md)
- [Dataset provenance](DATASET_PROVENANCE.md)
- [Reproducibility guide](REPRODUCIBILITY_GUIDE.md)
- [Research results summary](RESEARCH_RESULTS_SUMMARY.md)

EXP11 notebook: https://www.kaggle.com/code/sohugmia/exp-11-end-to-end-integration-validation

The notebook and associated archived evidence may be access-restricted. This document summarizes recorded configuration evidence; it does not itself provide the underlying notebook, datasets or checkpoints.
