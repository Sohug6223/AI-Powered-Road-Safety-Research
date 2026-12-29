# Master Experiment Registry

**Project:** AI-Powered Community-Based Road Safety and Route Intelligence System  
**Registry date:** 2026-12-29  
**Kaggle account:** sohugmia  
**Scope:** 11 experiments, 12 notebook links.

## Notebook index

| ID | Research task | Model / method | Kaggle notebook | Access / preservation status |
|---|---|---|---|---|
| EXP01 | Baseline road condition classification | Custom CNN | [Notebook](https://www.kaggle.com/code/sohugmia/bdroad-sense-experiment-01-custom-cnn) | Private; saved version and outputs to be checked |
| EXP02 | Road condition classification | MobileNetV3-Large | [Notebook](https://www.kaggle.com/code/sohugmia/bdroad-sense-experiment-02-mobilenetv3) | Private; saved version and outputs to be checked |
| EXP03 | Pothole detection | YOLOv8n | [Notebook](https://www.kaggle.com/code/sohugmia/communityroadsafety-experiment03-yolov8) | Private; saved version and outputs to be checked |
| EXP04 | Bangladesh road scene detection | YOLOv8n | [Notebook](https://www.kaggle.com/code/sohugmia/experiment-04-bangladesh-road-scene-detection) | Private; saved version and outputs to be checked |
| EXP05 | Construction-related object detection | YOLOv8n | [Notebook](https://www.kaggle.com/code/sohugmia/experiment-05-road-construction-detection) | Private; saved version and outputs to be checked |
| EXP06 | AlleyFloodNet waterlogging classification | EfficientNet-B0 | [Notebook](https://www.kaggle.com/code/sohugmia/exp06-alleyfloodnet-waterlogging-classification) | Private; saved version and outputs to be checked |
| EXP07 | Baseline road accident detection | YOLOv8n | [Notebook](https://www.kaggle.com/code/sohugmia/exp-07-road-accident-detection) | Private; saved version and outputs to be checked |
| EXP08 (Part 1) | AccidentDetection-9k dataset preparation and curation | Dataset audit and preparation | [Draft editor](https://www.kaggle.com/code/sohugmia/experiment-08-road-accident-detection-9k/edit) | Private draft; retain original source and archived evidence |
| EXP08 (Part 2) | Curated accident dataset, training and evaluation | Task-specific YOLOv8n | [Draft editor](https://www.kaggle.com/code/sohugmia/experiment-08-road-accident-detection-9k-part-2/edit) | Private draft; commit failed due to notebook source-size limit |
| EXP09 | Dynamic road hazard assessment | Rule-based temporal assessment | [Notebook](https://www.kaggle.com/code/sohugmia/exp-09-dynamic-road-hazard-risk-scoring) | Private; saved version and outputs to be checked |
| EXP10 | Risk-aware route recommendation | Dijkstra-based routing | [Notebook](https://www.kaggle.com/code/sohugmia/experiment-10-risk-aware-route-recommendation) | Private; saved version and outputs to be checked |
| EXP11 | End-to-end integration and controlled validation | Six selected AI models and integrated pipeline | [Notebook](https://www.kaggle.com/code/sohugmia/exp-11-end-to-end-integration-validation) | Private; Quick Save reported by author; version and outputs to be checked |

## Preservation and scope

- EXP01 and EXP07 are baseline experiments. EXP02, EXP03, EXP04, EXP05, EXP06 and EXP08 provide the six model checkpoints used in EXP11.
- EXP09 and EXP10 provide the assessment and routing methodology. EXP11 performs controlled computational integration without further model training.
- The EXP08 notebook commit error reported by the author was: “The kernel source must be less than 1 megabytes in size.” The notebook source and experimental evidence should be preserved independently. No training rerun is required merely to resolve the saving limitation.
- EXP11 final backup and finalization supplement were produced and reported as integrity-verified in the experiment logs. Keep original archives and checksum files intact.
- The registry records links supplied by the author and notebook visibility observed in screenshots. Private content, exact saved version IDs and notebook outputs have not been independently inspected. Draft editor URLs are retained for internal inventory only; they are not public reproducibility links.
- The study establishes controlled computational integration, not real-world safety effectiveness, calibrated crash probability or an independent accuracy evaluation from EXP11.
- Do not release third-party images, restricted data, model weights, personal information, credentials or other restricted material without checking applicable rights and consent.

## Pre-publication checklist

- [ ] Export original notebooks, including both EXP08 draft parts, and retain the source files separately from any edited copies.
- [ ] Record each saved notebook version and match the notebooks to archived configurations, results and checksums.
- [ ] Confirm which code and evidence may be redistributed, including dataset dependencies and model/software licenses.
- [ ] Add the verified, stable notebook or archive links to the repository.
- [ ] Check access from a signed-out browser before describing a resource as public.
- [ ] Obtain author/supervisor approval for public release.
- [ ] Use a truthful Data and Code Availability statement in the final manuscript, aligned with the access conditions at submission.

