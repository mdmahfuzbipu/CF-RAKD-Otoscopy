# Cross-fitted reliability weighting for knowledge distillation in otoscopic image classification

**Md. Mahfuz Hossain and A.B.M. Kabir Hossain**  
Department of Information and Communication Engineering, Bangladesh Army University of Engineering and Technology (BAUET), Qadirabad, Natore-6431, Bangladesh

[Open the research notebook](./figshare-kpj-sckd-models.ipynb)

## Research question

How much influence should a teacher have on each training image? In cross-fitted reliability-aware knowledge distillation (CF-RAKD), a ResNet101 trained on the full training partition supplies the class targets. Five auxiliary teachers score confidence and stability on image groups excluded from their own training. This separates the source of the targets from the source of the weights. SC-KD denotes the combined stability and confidence strategy.

## Scope of this release

This release combines the original Kaggle export with its archived execution history. It contains 32 code cells and 32 Markdown headings through K15. Cells 08, 09 and 10 were commented out in the export. Their executable versions were restored from the archive after checking that the uncommented Python syntax trees matched. The Figshare experiments follow their recorded execution order, with EfficientNet-B0 before MobileNetV3-Small.

Saved outputs, execution counters and Kaggle session metadata were removed. The session-specific K16 packaging cell was omitted because it reads notebook history and expects the original publication archive checksum. All 32 code cells passed Python syntax checks. A full clean-session rerun has not been verified.

The notebook includes the original Figshare experiments and the KPJ seed analysis. The later Figshare replication at seeds 123 and 2026 ran in a separate session and is outside this release. Historical RQ numbers in cell comments reflect the original experiment plan. The manuscript consolidates them into four questions.

## Data and setup

Obtain the images separately under the terms of the source repositories.

| Dataset | Images before deduplication | Train / validation / test | Source |
| --- | ---: | --- | --- |
| Ear Imagery Database, four classes | 880 | 563 / 124 / 124 | [Figshare](https://doi.org/10.6084/m9.figshare.11886630) and [original article](https://doi.org/10.1371/journal.pone.0229226) |
| OtitisMediaKPJ, six classes | 793 | 550 / 114 / 112 | [Kaggle](https://www.kaggle.com/datasets/zakaurrehmanmmu/otitismediakpj-otoscopic-dataset-for-otitis-media/data) and [dataset record](https://doi.org/10.6084/m9.figshare.33127385.v1) |

1. Import the notebook into Kaggle and enable a GPU. The archived run used a Tesla T4, Python 3.13.16, PyTorch 2.11.0+cu130 and CUDA 13.0. Allow access to pretrained torchvision weights.
2. Attach both datasets. The original Kaggle mount was specific to the authors. Search all cells for `/kaggle/input/datasets/mahfuzhossain/` and adjust the paths to your mount. The expected layout is shown below. Preserve the source class folder names.
3. Use a fresh working directory. Run the cells in order in the same kernel. Keep the EfficientNet-B0 cells enabled even if your primary interest is MobileNetV3-Small. Check the inventory and split counts before training. If a verification fails, check paths, versions and image identities before continuing.

```text
otoscopic-v3/raw/
├── Figshare_Ear_Imagery/
│   ├── Testing/
│   └── Training-validation/
└── KPJ/
    └── [six original class directories, including otitis media effusion]
```

## Notebook guide

| Cells | Purpose |
| --- | --- |
| 01–07 | Figshare image audit, grouping, splits, teacher and reliability estimates |
| 08–10 and 08M–10M | EfficientNet-B0 and MobileNetV3-Small experiments |
| CF01–CF04 | Figshare cross-fitting, student comparisons and figures |
| K01–K06 | KPJ audit, splits, teacher and cross-fitted estimates |
| K07–K10 | KPJ students, testing, paired comparisons and mean-matched controls |
| K11–K13 | KPJ seed sensitivity, synthetic degradation and inference cost |
| K14–K15 | Figshare paired analysis and consolidated publication exports |

The notebook writes artifacts under `/kaggle/working/`, principally in `Figshare_Reliability_KD/` and `KPJ_Reliability_KD/`. Save the generated manifests, checkpoints and tables before ending the session. This repository contains only code and documentation.

## Interpretation

Each dataset has its own fixed test partition. Similarity groups are proxies, not verified patient identifiers. Five-fold cross-fitting estimates training weights only. The study did not perform external validation. Cross-fitting increased weight dispersion, while student performance varied across methods and seeds. The models are for research use and have not been validated for clinical decisions.
