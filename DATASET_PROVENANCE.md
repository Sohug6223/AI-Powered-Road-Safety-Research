# Dataset Provenance, Licensing and Experimental Splits

**Project:** AI-Powered Community-Based Road Safety and Route Intelligence System  
**Audit date:** 2026-12-29  
**Scope:** Dataset identification, recorded project-specific image counts, upstream citations, repository-level license checks and unresolved reuse conditions.

This document distinguishes the original published dataset, the privately prepared research version, and the subset used in an experimental evaluation. All image datasets used for the component experiments were existing collections rather than newly collected field images by this project.

## 1. Source register

| Experiment | Dataset and source version | Persistent identifier / source | License status |
|---|---|---|---|
| EXP01–EXP02 | BDRoad-Sense, version 2 | [Mendeley Data](https://data.mendeley.com/datasets/z3nx8n396g/2); [DOI](https://doi.org/10.17632/z3nx8n396g.2) | CC BY 4.0, source record confirmed |
| EXP03 | Bangladesh Road Damage Detection Dataset, version 1 | [Mendeley Data](https://data.mendeley.com/datasets/ktnx66vtmc/1); [DOI](https://doi.org/10.17632/ktnx66vtmc.1) | CC BY 4.0, source record confirmed |
| EXP04 | Bangladesh_Road_Scene_Dataset, version 1 | [Mendeley Data](https://data.mendeley.com/datasets/w68gccv27w/1); [DOI](https://doi.org/10.17632/w68gccv27w.1) | CC BY 4.0, source record confirmed |
| EXP05 | ROADWork, prepared subset | [Official project](https://www.cs.cmu.edu/~roadwork/); [KiltHub](https://kilthub.cmu.edu/articles/dataset/ROADWork_Data/26093197); [DOI linked by official project](https://doi.org/10.1184/R1/26093197) | ODC-By 1.0 reported in prior project audit and external catalogue; primary deposit license and exact release require confirmation |
| EXP06 | AlleyFloodNet | [Kaggle](https://www.kaggle.com/datasets/seonyseony/alleyfloodnet); [Companion article](https://doi.org/10.3390/electronics14102082) | Dataset version and applicable reuse license not independently verified |
| EXP07 | Prepared accident-image subset | Archived input inventory and hash checks; exact upstream deposit/version unresolved | Reuse terms unresolved |
| EXP08 | AccidentDetection-9k, version 2 | [Mendeley Data](https://data.mendeley.com/datasets/4x5my8gbcs/2); [DOI](https://doi.org/10.17632/4x5my8gbcs.2) | CC BY 4.0, source record confirmed; constituent image rights require separate consideration |

The DOI linked by the ROADWork official project was recorded above, but direct DOI resolution was not available during this audit. ROADWork's official project website and dataset are separate licensing objects.

## 2. Recorded experimental populations

All counts below refer to the research-specific prepared datasets, not necessarily the complete original source collections. C = image classification; D = object detection.

| Experiment | Task | Classes | Train | Validation | Test | Total |
|---|---|---:|---:|---:|---:|---:|
| EXP01–EXP02 (shared split) | C | 5 | 4,322 | 902 | 930 | 6,154 |
| EXP03 | D | 1 | 984 | 281 | 141 | 1,406 |
| EXP04 | D | 13 | 1,746* | 499* | 250 | 2,495 |
| EXP05 | D | 17 | 5,200 | 1,112 | 1,104 | 7,416 |
| EXP06 | C | 2 | 672 | 169 | 233 | 1,074 |
| EXP07 | D | 1 | 78 | 20 | 57 | 155 |
| EXP08 | D | 1 | 2,761 | 592 | 592 | 3,945 |

\* EXP04 training and validation counts were reconstructed from archived preparation records. The original individual split assignments could not be independently verified. Do not interpret these reconstructed counts as independently verified image membership.

EXP01 and EXP02 used the same location-based partition. Their shared image population is counted once in the table. These counts are not independent proof that every image is unique across all datasets.

## 3. Preparation and provenance notes

- **EXP01–EXP02:** BDRoad-Sense version 2 contained 6,350 source images in the recorded inventory. Quarantining 196 images yielded 6,154 images. The five classes were Major Damage, Minor Damage, Normal Road, Manhole and Speed Breaker.
- **EXP03:** Used 1,406 pothole-detection images with bounding-box annotations.
- **EXP04:** Used 2,495 images spanning 13 road-scene object classes. The reconstructed training/validation counts require the qualification above.
- **EXP05:** Used a prepared subset of 7,416 ROADWork images with 17 construction-related object classes. The upstream road environment differs from Bangladesh; detected objects can support contextual assessment but do not establish road passability or construction status.
- **EXP06:** The recorded AlleyFloodNet inventory was reduced from 1,110 images to 1,074 through cleaning. The classification labels were flooded and non-flooded.
- **EXP07:** From a recorded 9,000-image input inventory, 334 candidate records were manually reviewed, 160 images were retained, then five additional images were excluded after duplicate and annotation-conflict review. The final population was 155 images with 164 boxes. Source-hash matches confirm lineage to the archived input collection, not the identity or rights of its upstream release.
- **EXP08:** The original inventory comprised 9,002 image records associated with AccidentDetection-9k version 2. The curated experimental population contained 3,945 images with 4,021 bounding boxes. The source repository describes web-image collection. The test set had 590 positive images and two negative images, limiting the evaluation of false alarms in ordinary traffic.

EXP07 and EXP08 are distinct prepared subsets and do not constitute a controlled comparison on the same test population or an independent external replication.

## 4. Controlled non-image datasets and EXP11 integration

EXP09 used 22 controlled hazard scenarios. EXP10 used a simulated undirected network of 10 nodes and 19 bidirectional edges; these are synthetic segment identifiers, not confirmed real-world road locations.

EXP11 selected 30 unique images from six experiment sources. The original model-specific preprocessing and checkpoints were used for all 180 model–image operations. The selected source-image allocation was EXP02: 10; EXP03, EXP04, EXP05, EXP06 and EXP08: four each. All six models processed each of the 30 images.

At least one selected image had previously appeared in a training split. The 30-image sample is therefore representative functional inference evidence, not an independent held-out accuracy benchmark. The integration also used 14 controlled verification scenarios with simulated community votes and four network snapshots. No actual community-user locations, field incident confirmations or real-world route-safety validation were collected.

## 5. License interpretation and release conditions

The four Mendeley deposit records explicitly report [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Attribution, license identification and change notices should accompany permitted reuse. A repository-level license statement alone cannot guarantee that every constituent image is free of third-party rights or other restrictions.

For ROADWork, the recorded ODC-By 1.0 designation refers to database rights. The [Open Data Commons license page](https://opendatacommons.org/licenses/by/) distinguishes the database license from licenses on the contents. The [external catalogue listing](https://azure2212.github.io/OpenConstruction/datasets/detail.html?id=ROADWork) records ODC-By. Confirmation of the primary deposit terms and image-specific permissions is still required.

The AlleyFloodNet article is publicly accessible and its data availability statement links to the Kaggle dataset. The article's license does not itself prove the dataset license. The applicable dataset license remains unresolved. No separate dataset DOI was verified.

Accordingly:

- Retain original sources and mandatory attribution in research records.
- Link to upstream datasets rather than republishing their raw images by default.
- Retain private project-specific dataset archives, image-level manifests and hash records, subject to applicable terms.
- Confirm rights for representative prediction images before including them in a public repository or publication.
- Do not expose source images, personal information, credentials, sensitive location details or restricted data.
- Check redistribution permissions for trained checkpoints and derived artifacts separately, including the relevant software/model license.
- Where provenance or reuse terms are unresolved, do not release the corresponding data or images publicly until resolved.

## 6. Source citations

The numbering below follows the current manuscript reference list.

- **[6], [18] BDRoad-Sense:** A. S. Mashrafi, M. A. S. Rabbi, P. Das, M. M. A. Jihan, and M. M. H. Hira, *BDRoad-Sense: A Benchmark Dataset for Road Surface Detection and Safety Enhancement*, Mendeley Data, version 2, 2026. DOI: [10.17632/z3nx8n396g.2](https://doi.org/10.17632/z3nx8n396g.2). Companion paper: [10.1016/j.dib.2026.112893](https://doi.org/10.1016/j.dib.2026.112893).
- **[19] Bangladesh Road Damage Detection Dataset:** T. H. Tanim, M. R. Khan, and M. M. I. Moni, Mendeley Data, version 1, 2026. DOI: [10.17632/ktnx66vtmc.1](https://doi.org/10.17632/ktnx66vtmc.1).
- **[20] Bangladesh_Road_Scene_Dataset:** W. Rahman, Mendeley Data, version 1, 2026. DOI: [10.17632/w68gccv27w.1](https://doi.org/10.17632/w68gccv27w.1).
- **[7], [21] ROADWork:** A. Ghosh et al., ROADWork, ICCV 2025. Paper DOI: [10.1109/ICCV51701.2025.00579](https://doi.org/10.1109/ICCV51701.2025.00579). Dataset: *ROADWork Data*, CMU KiltHub, 2024, [repository record](https://kilthub.cmu.edu/articles/dataset/ROADWork_Data/26093197). Full dataset depositor metadata has not been independently established.
- **[8], [22] AlleyFloodNet:** O. Lee and H. Joo, *AlleyFloodNet: A Ground-Level Image Dataset for Rapid Flood Detection in Economically and Flood-Vulnerable Areas*, Electronics, 2025. Article DOI: [10.3390/electronics14102082](https://doi.org/10.3390/electronics14102082). Dataset: [seonyseony/AlleyFloodNet](https://www.kaggle.com/datasets/seonyseony/alleyfloodnet).
- **[23] AccidentDetection-9k:** F. A. Mily, M. I. S. Mahin, and M. S. Arefin, *AccidentDetection-9k: An Annotated Road Accident Image Dataset for Object Detection*, Mendeley Data, version 2, 2026. DOI: [10.17632/4x5my8gbcs.2](https://doi.org/10.17632/4x5my8gbcs.2).

Related project source and notebook index: [EXPERIMENT_REGISTRY.md](EXPERIMENT_REGISTRY.md).

## 7. Outstanding provenance checks

- [ ] Confirm EXP04 original image-level partition membership, if recoverable.
- [ ] Confirm EXP05 ROADWork primary deposit terms, version and image permissions.
- [ ] Confirm EXP06 AlleyFloodNet dataset release and license.
- [ ] Resolve EXP07 exact upstream dataset/version and reuse terms.
- [ ] Verify individual source image and derivative-artifact rights as needed for public release.
- [ ] Verify original archived dataset manifests, image hashes and source paths against privately prepared datasets before claiming exact reproduction.

This audit records public source information and project-specific counts from archived research documentation. It is not an image-by-image verification, a new dataset inspection, or blanket permission for redistribution.
