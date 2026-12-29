# Research Limitations and Future Work

**Project:** AI-Powered Community-Based Road Safety and Route Intelligence System  
**Scope:** EXP01–EXP11, controlled computational research.

This document describes the boundaries of the experimental evidence and the remaining work before the proposed framework can be relied upon in real-world road navigation. It is complementary to the manuscript, not a report of additional experiments.

## 1. Dataset quality, coverage and generalization

The component models were evaluated on their respective prepared datasets. These datasets differ in geographical coverage, class distribution, image collection conditions, annotation quality and evaluation protocols. Several datasets are relevant to Bangladesh, but the complete collection does not represent all road types, seasons, lighting conditions, traffic patterns or infrastructure conditions in the country.

- EXP04 training and validation counts were reconstructed from archived records; original image-level split membership could not be independently verified.
- EXP05 used a prepared ROADWork subset from a different road environment. The detected construction-related objects do not establish whether a road is obstructed or passable.
- EXP07 has unresolved upstream dataset provenance and a small test set of 57 images.
- EXP08 used a separate curated test population of 592 images, of which only two were negative. Its high recorded detection metrics therefore do not establish reliable false-alarm performance in ordinary traffic. The EXP07 and EXP08 results cannot establish improvement on an identical test population.
- Dataset-level licensing does not necessarily establish redistribution rights for every constituent image or model artifact. Outstanding provenance and access issues are documented in the dataset register.

Future evaluation should include independent, geographically separated datasets, stronger negative-image coverage, consistent annotation review, and comparisons under shared evaluation protocols.

## 2. AI hazard identification and observation standardization

The six selected models address distinct visual tasks. Their predictions are supporting observations, not independently confirmed physical incidents.

A detected vehicle does not establish an accident or congestion. Construction-related detections do not establish road closure, and a waterlogging prediction does not measure water depth or determine passability. Confidence scores should not be interpreted as calibrated probabilities of an incident being present at a particular location and time.

The detector models also vary materially in recall and localization performance. For example, EXP03 recorded recall of 51.59%, and EXP05 recorded recall of 39.69% on their respective test sets. Missing detections and false alarms remain relevant limitations.

EXP11 processed 30 selected source images with six models, producing 180 completed functional inference operations. At least one image had appeared in a previous training split. Of the operations, 150 were cross-task operations. Accordingly:

- Successful execution is not equivalent to correct prediction.
- The selected images are not an independent held-out test population.
- The 47 candidate observations are not 47 verified or distinct physical hazards.
- No real-world incident locations were independently verified during this integration test.

Textual report analysis was considered in the proposed architecture but was not independently implemented and evaluated as an NLP performance experiment within the reported scope. No text classification accuracy or multimodal fusion improvement is claimed.

Future work should evaluate task-specific confidence calibration, out-of-distribution detection, diverse natural road scenes, independent incident labels and text-image consistency analysis.

## 3. Community verification and evidence reliability

EXP11 evaluated 14 controlled incident scenarios using simulated community votes and predefined expected outcomes. All 14 verification outcomes matched the expected decisions. However, this is a functional check of the implemented rules, not a measured verification accuracy for real community reports.

The controlled fixtures do not establish resistance to coordinated false reporting, malicious accounts, incorrect geolocation, biased reporting, sparse participation or reviewer inconsistency.

The AI evidence ablation diagnostic left all 14 verification outcomes unchanged. Under the tested rules and fixtures, removing the AI observation links did not demonstrate an incremental improvement attributable to AI evidence. This does not establish that AI observations have no practical value; it means their incremental benefit was not demonstrated by this particular experiment.

A verified incident status is not a substitute for field inspection or authorized traffic management. Rejection of an individual claim does not establish the absence of hazards, and a verified blockage does not automatically establish an authorized road closure.

Future research should involve appropriately consented participants, independent reference judgments, richer evidence conflicts, reporter reliability assessment and controlled comparisons of community-only and AI-assisted verification.

## 4. Dynamic hazard assessment

EXP09 and EXP11 use computational rules to represent physical severity, obstruction, traffic disruption, evidence freshness, lifecycle and uncertainty. These quantities are hazard proxies rather than empirically calibrated crash or injury probabilities.

The freshness half-lives and other rule parameters were evaluated computationally but were not estimated from observed incident durations in Bangladesh. Old evidence does not necessarily mean that a physical hazard has diminished.

Conservative retention of unresolved severity and obstruction can preserve stale hazard information. Conversely, premature removal can underrepresent persistent hazards. Maximum-based segment aggregation avoids directly summing potentially overlapping indicators but may underrepresent the combined effect of independent hazards on the same segment.

Closure constraints depend on the availability of authorized closure and reopening evidence. The controlled closure remained enforced during ageing and was released after simulated verified reopening; this does not establish that real closure records will always be available or timely.

Future work should calibrate freshness and obstruction parameters against longitudinal field observations and evaluate alternative aggregation rules with validated incident histories.

## 5. Risk-aware route recommendation

EXP10 and EXP11 used a simulated network consisting of 10 nodes and 19 undirected, bidirectional edges. The network is not a field-validated Bangladesh road network. The experiments do not model every relevant operational factor, including complex one-way restrictions, turn constraints, continuously changing traffic or city-scale reporting coverage.

The risk-aware objective combines estimated travel time, known hazard burden and uncertainty subject to confirmed-closure constraints. Its generalized cost is not a measured probability of injury, and a mathematically optimal route is only optimal under the specified graph, evidence and objective.

An unknown road is not treated as demonstrably safe. However, uncertainty penalties may disadvantage segments with sparse reporting even if no physical hazard is known. This may affect areas with limited community participation.

The recorded EXP11 routing results showed lower mean known hazard burden for M03 than the two baselines, but other metrics did not uniformly improve. For example, mean uncertain distance increased by 0.41% against M01 and decreased by 4.67% against M02. These are controlled trade-offs, not observed road safety benefits.

The hidden-closure challenge demonstrated that an unobserved closure can remain in a selected path until the relevant authorized evidence becomes available. Zero violations of known-confirmed closure constraints must not be interpreted as zero exposure to all real-world road hazards.

The 23 sensitivity configurations represent tested parameter alternatives rather than empirical optimization or calibration. Their optimality results do not establish that the reference weights are best for real users.

Future work should evaluate real road networks, independently observed traffic and closure information, diverse origin–destination requests, larger graphs, alternative route objectives and user-specific risk preferences.

## 6. Computational performance and deployment

EXP11 used an archived Kaggle environment with Tesla T4 hardware. Inference and routing latency were measured under limited computational benchmark conditions. For example, the sequential six-model cycle had a recorded median of 79.62 ms and P95 of 493.50 ms across 30 cycles.

These timings do not include all production costs, such as image upload, database access, network communication, mobile-device constraints, concurrent requests, geospatial processing and service failures. Small-graph routing performance cannot be extrapolated directly to a large-scale live traffic system.

The research framework is not a field-validated operational navigation service. The implementation of a separate web application does not itself establish successful integration or deployment of every research component.

Future work should include system-wide latency measurements, load testing, larger network benchmarks, fault recovery, monitoring and validation of the application-to-model interface.

## 7. Reproducibility and artifact access

Archival integrity checks and replay tests provide evidence of computational consistency. However, file integrity does not establish model validity, dataset rights or independent reproduction of the full training process.

Some Kaggle notebooks and prepared artifacts are private or draft-only. In particular, EXP08 was developed across two notebooks, and a notebook version commit encountered a kernel source-size limit. Private notebook links are access pointers rather than publicly reproducible releases.

Historical training dependencies and exact configurations must be obtained from the corresponding archives. The recorded EXP11 software environment should not be assumed to represent every earlier training run. Any differences or missing records must be explicitly documented.

Future work should preserve versioned notebook exports, original configuration and split manifests, verified checksums, and appropriately licensed research artifacts. Release only files whose confidentiality and redistribution conditions have been checked.

## 8. Field validation, ethics and responsible use

The study did not measure real-world crash reduction, injury reduction, travel-time savings, actual community adoption or changes in driving behavior. A prospective field study is required before such benefits can be claimed.

A future deployment should address user consent, location privacy, identifiable people and vehicle details in submitted images, secure moderation, false or malicious reporting, accessibility and appropriate communication of uncertainty.

Route guidance should communicate the limitations of the available hazard information; it must not guarantee safety or override official road restrictions.

## 9. Summary of evidence boundaries

| Supported by the recorded experiments | Not established by the recorded experiments |
| --- | --- |
| Task-specific model performance on the recorded test datasets | Universal model accuracy across real-world road environments |
| Functional execution of six selected models | Independent accuracy of the 30-image integration sample |
| Agreement with predefined controlled verification outcomes | Real-community verification accuracy or incremental benefit from AI evidence |
| Computational incident lifecycle and aggregation consistency | Empirically calibrated physical hazard or crash probability |
| Routing optimality under specified objectives and known closures | Guaranteed safe routes or real-world crash reduction |
| Latency within the recorded limited computational benchmarks | Production-scale performance or field deployment effectiveness |
| Integrity and replay consistency of archived evidence | Complete independent retraining or unrestricted public artifact availability |

The research therefore demonstrates the computational feasibility of linking multiple visual hazard observations, community evidence assessment, temporal uncertainty and hazard-aware routing. Its principal contribution is the structured integration and controlled evaluation of these components, rather than proof of real-world road safety improvement.

## Related documentation

- [Experiment registry](EXPERIMENT_REGISTRY.md)
- [Dataset provenance](DATASET_PROVENANCE.md)
- [Reproducibility guide](REPRODUCIBILITY_GUIDE.md)
- [Research results summary](RESEARCH_RESULTS_SUMMARY.md)
- [Computational environment](ENVIRONMENT_CONFIGURATION.md)
