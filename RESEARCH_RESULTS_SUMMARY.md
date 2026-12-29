# Consolidated Research Results — EXP01–EXP11

**Project:** AI-Powered Community-Based Road Safety and Route Intelligence System  
**Evaluation scope:** Task-specific model evaluation and controlled computational integration  
**Record date:** 2026-12-29

This summary consolidates recorded experimental results from the manuscript Results and Discussion section and the EXP11 notebook outputs. It distinguishes independent component test protocols from selected-image inference, simulated verification and synthetic-network routing. No experiments were newly executed to produce this summary.

## 1. Task-specific deep learning results (EXP01–EXP08)

### Classification performance

| EXP | Model / task | Test images | Accuracy (%) | Macro F1 (%) |
|---|---|---:|---:|---:|
| EXP01 | Custom CNN — road condition | 930 | 82.15 | 82.57 |
| EXP02 | MobileNetV3-Large — road condition | 930 | 91.94 | 93.45 |
| EXP06 | EfficientNet-B0 — waterlogging | 233 | 89.27 | 89.27 |

EXP01 and EXP02 shared the same prepared test split. EXP02's displayed accuracy improved by 9.79 percentage points and macro F1 by 10.88 points over EXP01; training differences mean the improvement cannot be attributed solely to architecture. EXP06 recorded ROC-AUC 0.974. The flooded-class recall was 83.06%, emphasizing the risk of missed flooded conditions.

### Object detection performance

| EXP | Detection task | Test images | Precision (%) | Recall (%) | mAP50 (%) | mAP50–95 (%) |
|---|---|---:|---:|---:|---:|---:|
| EXP03 | Potholes | 141 | 74.57 | 51.59 | 60.55 | 24.81 |
| EXP04 | Bangladesh road-scene objects | 250 | 77.04 | 62.89 | 68.25 | 49.78 |
| EXP05 | Construction-related objects | 1,104 | 60.39 | 39.69 | 39.10 | 23.43 |
| EXP07 | Accident baseline | 57 | 15.85 | 48.39 | 12.77 | 5.77 |
| EXP08 | Curated accident scenes | 592 | 95.15 | 93.52 | 95.74 | 75.86 |

All five detector experiments used task-specific YOLOv8n models. EXP07's standard detector metrics are distinct from its custom threshold-dependent F1 of 19.44% at confidence 0.25. EXP08's recorded mAP exceeds EXP07's, but the test datasets and training protocols differ; this does not demonstrate a controlled improvement on an identical test population. Only two EXP08 test images were negative, limiting false-alert assessment on ordinary traffic.

The selected integration checkpoints were EXP02, EXP03, EXP04, EXP05, EXP06 and EXP08. EXP01 and EXP07 were retained as baselines. Metrics on different datasets are not a common cross-model ranking.

## 2. Dynamic hazard assessment (EXP09)

EXP09 examined rule-based temporal evidence assessment and aggregation through controlled scenarios, not observed crash outcomes. The archived methodology used evidence half-lives and retained unresolved severity and obstruction proxies conservatively.

| Assessment | Recorded outcome |
|---|---:|
| Archived dynamic records | 22 |
| Archived aggregation records | 192 |
| Median of snapshot median Spearman correlations (alternative composite weights) | 0.9630 |
| Largest sampled composite score range | 68.73 index points |

The correlation and score range describe sensitivity to sampled alternative composite weights, not independent predictive accuracy or an empirically calibrated risk estimate.

## 3. Risk-aware routing (EXP10)

The synthetic network consisted of 10 nodes and 19 undirected, bidirectional edges. Three methods were compared: M01 shortest distance, M02 fastest estimated time, and M03 risk-aware route recommendation. Each method was evaluated on 96 matched archived cases (288 total routes).

Compared with M01, M03 reduced the mean known hazard burden by 14.03%. Compared with M02, M03 reduced uncertain distance by 16.45% while increasing estimated travel time by 1.08%. These are the original EXP10 controlled results, distinct from the later EXP11 values. They do not measure actual travel times or real-world injury/crash reduction.

## 4. EXP11: model inference and observation integration

| Evaluation | Recorded outcome |
|---|---:|
| Selected checkpoints verified | 6/6 |
| Unique selected source images | 30 |
| Completed model–image inference pairs | 180/180 |
| Primary / cross-task operations | 30 / 150 |
| Prediction visualizations | 30 |
| Standardized observations | 180 |
| Object observations (bounding boxes) | 95 |
| Candidate observations, unverified | 47 |
| Primary / cross-task candidates | 18 / 29 |
| Automatically confirmed hazards | 0 |
| Verified real-world locations | 0 |

The 180 completed operations represent execution success, not 100% prediction accuracy. Both the classifiers and detector models processed images outside their primary task. At least one image was previously in a training split; the selected sample cannot support an independent accuracy estimate.

### Model-wise observation responses

| EXP | Response | Count |
|---|---|---:|
| EXP02 | Candidate road features / normal predictions | 26 / 4 |
| EXP03 | Images with / without pothole detections | 6 / 24 |
| EXP04 | Images with / without context detections | 12 / 18 |
| EXP05 | Images with / without construction detections | 12 / 18 |
| EXP06 | Flooded / non-flooded predictions | 11 / 19 |
| EXP08 | Images with / without accident detections | 4 / 26 |

The detector totals were 10, 40, 41 and 4 bounding boxes for EXP03, EXP04, EXP05 and EXP08 respectively (95 total). The candidate count is observation-level, not a count of unique physical incidents.

Two primary classifier label disagreements were recorded: EXP02 IMG_007 (Normal Road label hint vs Minor Damage prediction, confidence 0.980205) and EXP06 IMG_003 (non_flooded label hint vs flooded prediction, confidence 0.581096). These require review rather than being independently verified ground-truth errors. Twelve of the 14 primary classifier cases agreed with the recorded label hints (9/10 for EXP02 and 3/4 for EXP06).

## 5. EXP11: community verification integration

| Measure | Recorded outcome |
|---|---:|
| Controlled scenarios | 14 |
| Matched predefined outcomes | 14/14 |
| Vote submissions / counted votes | 41 / 39 |
| Duplicate votes removed | 2 |
| Verified / pending / disputed / rejected | 8 / 4 / 1 / 1 |
| Authorized closure constraints | 1 |
| Real community users | 0 |

The test fixtures used simulated votes and controlled incident attributes. Duplicate votes did not establish independent support; missing locations and unresolved conflicts prevented verification. Verified blockage without closure authorization did not automatically close a segment. A rejected claim does not establish that the road is safe.

## 6. EXP11: incident lifecycle and aggregation replay

| Reproduction / generated record | Result |
|---|---:|
| Archived EXP09 dynamic replay | 22/22 |
| Archived EXP09 aggregation replay | 192/192 |
| Source incidents / segment-associated incidents | 14 / 13 |
| Unassociated incidents preserved separately | 1 |
| Network snapshots | 4 |
| Incident assessment records | 52 |
| Segment inputs | 76 |
| Closure-constrained segment-snapshot records | 3 |
| Unreported segment-snapshot records | 28 |

### Lifecycle by snapshot

| Snapshot | Elapsed minutes | Active | Stale | Expired | Resolved | Pending* | Closure constraints |
|---|---:|---:|---:|---:|---:|---:|---:|
| T00 | 0 | 8 | 0 | 0 | 0 | 5 | 1 |
| T01 | 60 | 6 | 2 | 0 | 0 | 5 | 1 |
| T02 | 480 | 3 | 2 | 3 | 0 | 5 | 1 |
| T03 | 481 | 3 | 1 | 2 | 2 | 5 | 0 |

\* Pending is an operational dynamic-lifecycle grouping for unresolved verification outcomes, not the same as the four pending community-verification decisions. Each snapshot covers 13 located incidents. The unassociated incident is preserved separately.

A controlled closure remained enforced while its evidence aged and was removed only upon simulated verified reopening. No scalar risk score or crash probability was assigned in EXP11. Evidence freshness does not in itself reduce physical severity.

## 7. EXP11: integrated routing

| Measure | Result |
|---|---:|
| Archived EXP10 routes reproduced | 288/288 |
| Identical archived paths | 288/288 |
| Network snapshots / OD pairs / methods | 4 / 8 / 3 |
| Integrated routes / optimal routes | 96 / 96 |
| Paired comparisons | 64 |
| Consecutive snapshot transitions | 72 |
| Known-confirmed closure violations | 0 |
| Disconnected network tests | 3/3 |

### Integrated mean routing measures (32 cases per method)

| Metric | M01: shortest | M02: fastest estimated | M03: risk-aware |
|---|---:|---:|---:|
| Distance (km) | 1.9375 | 1.9438 | 1.9438 |
| Estimated time (min) | 5.0850 | 5.0285 | 5.0642 |
| Known hazard burden (proxy-km) | 0.6463 | 0.5719 | 0.5713 |
| Uncertain distance (km) | 1.5250 | 1.6063 | 1.5313 |
| Unreported distance (km) | 0.7500 | 0.9563 | 0.8875 |
| Generalized reference cost (min-equivalent) | 9.4275 | 9.3847 | 9.2692 |
| Confirmed closure violations | 0 | 0 | 0 |

| M03 relative change | Against M01 | Against M02 |
|---|---:|---:|
| Distance | +0.32% | approximately 0% |
| Estimated travel time | -0.41% | +0.71% |
| Known hazard burden | -11.61% | -0.11% |
| Uncertain distance | +0.41% | -4.67% |
| Unreported distance | +18.33% | -7.19% |
| Generalized reference cost | -1.68% | -1.23% |
| Different route paths | 5/32 | 7/32 |

Percentages are from the unrounded recorded means. Lower generalized reference cost follows from minimization of the corresponding objective, not measured safety superiority. In particular, the risk-aware objective can trade off known hazard burden against uncertainty, and missing reporting coverage can influence route selection.

## 8. EXP11: robustness, sensitivity and lineage

| Evaluation | Result |
|---|---:|
| Source files verified in Cell 10 | 9 |
| Scenario lineage / segment-to-edge lineage | 14/14; 76/76 |
| Archived sensitivity cases reproduced | 2,208/2,208 |
| Parameter configurations | 23 |
| Integrated sensitivity routes / optimal routes | 736 / 736 |
| Sensitivity closure violations | 0 |
| AI ablation unchanged verification decisions | 14/14 |
| Hidden closure encounters (intentional challenge) | 1 |
| Observed closure encounters | 0 |
| Invalid input tests passed | 4/4 |
| Fully blocked network | No feasible route |

The largest route change count for the tested parameter configurations was 11 of 32 reference cases. The sensitivity study evaluates fixed alternatives; it is not parameter tuning or empirical calibration. Removing AI evidence links did not change any verification decision under the tested rules, so a causal AI contribution to verification improvement was not established.

## 9. EXP11: computational performance

The benchmark was run on a Tesla T4 with six representative images, repeated five times for the model inference benchmark. It completed 180 timed model calls and 30 sequential six-model cycles. This is separate from the earlier 180 functional inference operations over 30 selected images.

| Model / unified cycle | Timed calls | Mean (ms) | Median (ms) | P95 (ms) |
|---|---:|---:|---:|---:|
| EXP02 | 30 | 26.4756 | 12.7830 | 102.2486 |
| EXP03 | 30 | 21.7932 | 11.7740 | 70.7246 |
| EXP04 | 30 | 22.1493 | 12.3309 | 73.5938 |
| EXP05 | 30 | 21.0861 | 11.9385 | 66.9818 |
| EXP06 | 30 | 28.5550 | 14.9323 | 106.1473 |
| EXP08 | 30 | 21.2967 | 11.9061 | 71.3028 |
| Unified six-model cycle | 30 | 141.4484 | 79.6235 | 493.5029 |

The recorded peak process-allocated GPU memory was 181.7456 MiB (baseline 160.7764 MiB; peak reserved 214 MiB), not total GPU utilization.

### Routing latency (small simulated network)

| Method | Timed queries | Mean (ms) | Median (ms) | P95 (ms) |
|---|---:|---:|---:|---:|
| M01 | 320 | 0.048306 | 0.046342 | 0.063856 |
| M02 | 320 | 0.045168 | 0.045363 | 0.061921 |
| M03 | 320 | 0.045936 | 0.046686 | 0.063203 |

All 960 timed routing queries matched their recorded objective values. Timing is not full application latency and does not demonstrate production performance.

## 10. Evidence consolidation and overall interpretation

| EXP11 cell | Consistency checks passed |
|---|---:|
| 06 | 22/22 |
| 07 | 26/26 |
| 08 | 32/32 |
| 09 | 32/32 |
| 10 | 21/21 |
| 11 | 24/24 |
| Total (Cells 06–11) | 157/157 |

Cell 12 reported 181 archived evidence files verified, 18/18 pre-archive checks and 4/4 archive integrity checks. A subsequent finalization supplement preserved four additional evidence files. The original archive was preserved.

The recorded experiments demonstrate functional execution, internal consistency, reproduction of archived computations, and controlled behavior under the stated objectives. They do not establish field-level road safety, calibrated crash probability, independently measured real-world performance or an incremental causal contribution of AI evidence to community verification.

## Related documentation

- [Experiment registry](EXPERIMENT_REGISTRY.md)
- [Dataset provenance](DATASET_PROVENANCE.md)
- [Reproducibility guide](REPRODUCIBILITY_GUIDE.md)

Exact source notebooks, saved versions and private artifacts must be matched to the archived reports during independent verification. No new model training or evaluation was performed for this documentation update.
