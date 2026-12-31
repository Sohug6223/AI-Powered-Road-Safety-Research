# AI-Powered Community-Based Road Safety and Route Intelligence System

Research repository for an integrated road hazard observation, community verification, dynamic assessment and risk-aware routing framework, with particular consideration for road transportation in Bangladesh.

**Research scope:** Controlled computational evaluation.  
**Research experiments:** EXP01–EXP11 (12 exported Kaggle notebooks, including both parts of EXP08).  
**Repository status:** Research documentation and notebook exports are publicly available in this repository.  
**Publication status:** Published on 31 December 2026 in the International Journal of Advanced Research in Science, Communication and Technology (IJARSCT), Volume 6, Issue 8, pp. 862–883.  
**DOI:** [10.48175/IJARSCT-42188](https://doi.org/10.48175/IJARSCT-42188)  
**Published paper:** [View article](https://www.ijarsct.co.in/Paper42188.html)

## Research overview

Road users may encounter damaged surfaces, potholes, waterlogging, construction-related obstructions, congestion, accidents and road blockages. Information about these conditions can be incomplete, outdated or uncertain. This research investigates how image-based observations, community evidence and temporal incident assessment can support route recommendations that consider known hazards and uncertainty alongside travel time.

The main contribution is the computational integration of multiple task-specific visual observations, community-based evidence assessment, dynamic incident assessment and uncertainty-aware route selection. Image predictions are not treated as automatically verified hazards.

## System workflow

```mermaid
flowchart TD
    A[Road images] --> B[AI-based hazard identification]
    B --> C[Standardized unverified observations]
    D[Community report inputs] --> E[Community-based incident verification]
    C --> E
    E --> F[Dynamic hazard and evidence assessment]
    F --> G[Risk-aware route recommendation]
    H[Road network and travel request] --> G
    G --> I[Route recommendation or no feasible route]
```

The integrated experiments used real dataset images, simulated community votes and a controlled road network. The broader reporting interface may accommodate textual descriptions; independent NLP performance was not evaluated in this study.

## Research experiments

| ID | Task | Model / method | Role |
|---|---|---|---|
| EXP01 | Road condition classification | Custom CNN | Baseline |
| EXP02 | Road condition classification | MobileNetV3-Large | Selected model |
| EXP03 | Pothole detection | YOLOv8n | Selected model |
| EXP04 | Bangladesh road scene object detection | YOLOv8n | Selected model |
| EXP05 | Construction-related object detection | YOLOv8n | Selected model |
| EXP06 | Waterlogging classification | EfficientNet-B0 | Selected model |
| EXP07 | Road accident detection | YOLOv8n | Baseline |
| EXP08 | Curated road accident detection | YOLOv8n | Selected model; two notebook parts |
| EXP09 | Dynamic road hazard assessment | Rule-based temporal and uncertainty assessment | Assessment methodology |
| EXP10 | Risk-aware route recommendation | Dijkstra-based route optimization | Routing methodology |
| EXP11 | End-to-end integration and validation | Six selected models and integrated computational framework | Controlled integration |

The trained checkpoints selected for EXP11 were EXP02, EXP03, EXP04, EXP05, EXP06 and EXP08. No additional model training was performed in EXP11.

**Notebook source:** [notebooks/](notebooks/) contains the 12 original Kaggle notebook exports for EXP01–EXP11, including both parts of EXP08.

**Notebook index:** [Master Experiment Registry](EXPERIMENT_REGISTRY.md) contains the original Kaggle notebook links, including the two EXP08 draft editors.

The exported notebooks preserve research code and recorded experiment documentation. Their presence does not by itself establish that all external datasets, execution outputs or dependencies are available for independent reproduction.

## Recorded model test results

### Image classification

| Experiment | Test images | Accuracy (%) | Macro F1 (%) |
|---|---:|---:|---:|
| EXP01 | 930 | 82.15 | 82.57 |
| EXP02 | 930 | 91.94 | 93.45 |
| EXP06 | 233 | 89.27 | 89.27 |

### Object detection

| Experiment | Test images | Precision (%) | Recall (%) | mAP50 (%) | mAP50–95 (%) |
|---|---:|---:|---:|---:|---:|
| EXP03 | 141 | 74.57 | 51.59 | 60.55 | 24.81 |
| EXP04 | 250 | 77.04 | 62.89 | 68.25 | 49.78 |
| EXP05 | 1,104 | 60.39 | 39.69 | 39.10 | 23.43 |
| EXP07 | 57 | 15.85 | 48.39 | 12.77 | 5.77 |
| EXP08 | 592 | 95.15 | 93.52 | 95.74 | 75.86 |

These are recorded task-specific test results from the respective experiment protocols, not a common accuracy ranking. EXP07 and EXP08 use different datasets and training protocols; the results do not establish a controlled improvement on the same test population. EXP08 has only two negative test images, limiting conclusions about false alerts in ordinary traffic.

## EXP11: controlled integration results

| Evaluation | Recorded outcome |
|---|---:|
| Checkpoints verified | 6/6 |
| Selected dataset images | 30 |
| Functional inference calls completed | 180/180 |
| Standardized observations | 180 |
| Object observations | 95 |
| Unverified candidate observations | 47 |
| Controlled verification scenarios matched | 14/14 |
| Archived dynamic / aggregation reproductions | 22/22; 192/192 |
| Archived routing reproductions | 288/288 |
| Integrated route optimality checks | 96/96 |
| Archived sensitivity reproductions | 2,208/2,208 |
| Integrated sensitivity route optimality checks | 736/736 |
| Known closure violations in integrated routing | 0 |
| Timed AI inference calls / six-model cycles | 180 / 30 |
| Timed routing queries | 960 |
| Six-model median / P95 latency | 79.62 / 493.50 ms |

The integration images were used for functional inference testing, not a new independent accuracy evaluation. Community verification was tested with simulated reports and votes, not live users.

### Routing comparison

The integrated synthetic network used 10 nodes, 19 bidirectional edges, four snapshots and eight origin–destination pairs. The proposed risk-aware method (M03) was compared with shortest-distance (M01) and fastest estimated-time (M02) routing over 32 paired cases per comparison.

- Compared with M01, M03 reduced mean known hazard burden by 11.61%, while estimated distance increased by 0.32% and uncertain distance increased by 0.41%.
- Compared with M02, M03 reduced uncertain distance by 4.67%, while estimated travel time increased by 0.71%.
- All evaluated routes respected known authorized closures. A deliberate hidden-closure challenge demonstrated that unobserved hazards can still be encountered.

These are objective-dependent proxy measures on a controlled graph, not measured crash risk, actual travel time or field-level safety benefits.

## Reproducibility and evidence

The experiments were conducted in Kaggle using Python, PyTorch, Torchvision, Ultralytics, and NetworkX, among other packages. EXP11 used a Tesla T4 and the recorded integration environment included Ultralytics 8.4.220. Original per-experiment configurations should be used when reproducing archived training and evaluation.

The EXP11 logs report a final evidence archive containing 181 verified files, plus a separate finalization supplement. Original experimental evidence, trained checkpoints, archived configurations, and checksums are preserved in separate research backups. The repository includes exported notebooks and consolidated research documentation; it does not claim to contain all archived artifacts.

See the [reproducibility guide](REPRODUCIBILITY_GUIDE.md), [environment configuration](ENVIRONMENT_CONFIGURATION.md) and [research results summary](RESEARCH_RESULTS_SUMMARY.md) for further details.

The original EXP08 Kaggle notebooks remain private drafts because committing their notebook source encountered Kaggle's kernel source-size limit. Both notebooks have been exported and included in the repository. This issue does not itself establish an error in the recorded experimental results. The exports are not represented as successfully committed Kaggle versions.

## Known limitations

- Visual observations may contain missed detections, incorrect classifications and domain-dependent responses.
- Model outputs cannot by themselves confirm real-time hazard presence, location, road passability or closure authorization.
- The 14 community verification scenarios were simulated. Removing AI observation links left all 14 decisions unchanged under the tested policy; incremental AI benefit is not established.
- Evidence ageing does not imply physical hazard resolution; unknown roads are not assumed safe.
- Routing parameters are not empirically calibrated. Unknown road conditions and unobserved closures may affect recommendations.
- Latency was measured in a limited benchmark, not a deployed application under live traffic or concurrent users.
- Real-world road safety improvement, actual travel times and field deployment effectiveness remain unvalidated.

## Repository contents

| Resource | Status |
|---|---|
| [Experiment notebooks](notebooks/) | Included — 12 notebooks covering EXP01–EXP11 |
| [Experiment registry](EXPERIMENT_REGISTRY.md) | Included |
| [Dataset provenance and license notes](DATASET_PROVENANCE.md) | Included; unresolved provenance and permission checks identified |
| [Reproducibility guide](REPRODUCIBILITY_GUIDE.md) | Included |
| [Environment configuration](ENVIRONMENT_CONFIGURATION.md) | Included |
| [Research results summary](RESEARCH_RESULTS_SUMMARY.md) | Included |
| [Research limitations](LIMITATIONS.md) | Included |
| [Citation metadata](CITATION.cff) | Author list and ORCID; published article citation provided below |
| Original evidence archives, datasets and trained checkpoints | Maintained separately; not included as a complete artifact release |

The repository provides public access to the exported notebooks and research documentation. Original datasets, trained checkpoints and complete experimental evidence archives are maintained separately and remain subject to applicable access and redistribution conditions.

## Data and code availability

The exported computational notebooks for EXP01–EXP11 and consolidated research documentation are available in this public repository. The original Kaggle notebooks, prepared datasets, model checkpoints and supporting experimental archives are maintained separately. Access to these additional materials is subject to the applicable permissions and availability.

Dataset source information, recorded experimental splits and unresolved licensing conditions are documented in [DATASET_PROVENANCE.md](DATASET_PROVENANCE.md). Public access and exact saved notebook versions, notebook export contents, dataset dependencies and artifact permissions must be verified before claiming full public reproducibility. Dataset repository licenses do not necessarily establish redistribution rights for every constituent image. Only materials with appropriate permission will be released.

## Citation

**Article title:** *AI-Powered Community-Based Road Safety and Route Intelligence System*.

**Authors:** Md. Sohug Mia, Afridy Zaman, Fahim Imtiaz Bhuiyan, Kishor Kumar Shil, and Kazi Rubaiyat Shahriar Rahman.

**Corresponding author ORCID:** [0009-0004-4972-084X](https://orcid.org/0009-0004-4972-084X).

**Journal:** International Journal of Advanced Research in Science, Communication and Technology (IJARSCT).

**Status:** Published on 31 December 2026.

**Volume:** 6

**Issue:** 8

**Pages:** 862–883

**DOI:** [10.48175/IJARSCT-42188](https://doi.org/10.48175/IJARSCT-42188).

**Publication link:** [IJARSCT article page](https://www.ijarsct.co.in/Paper42188.html).

Use the [citation metadata file](CITATION.cff) to cite this repository. To cite the published article, use the publication details and article DOI above.

## License

No repository-wide redistribution license is assigned at this stage. Third-party datasets and software retain their respective licenses and terms. Public release is subject to provenance, permissions and author approval.
