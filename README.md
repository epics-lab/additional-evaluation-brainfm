[![MICCAI 2026](https://img.shields.io/badge/MICCAI_2026-MedAGI_Workshop-0b3d91?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://papers.miccai.org/miccai-2026-sat/paper/MedAGI_025.pdf)
[![bioRxiv](https://img.shields.io/badge/bioRxiv-Preprint-b31b1b?style=for-the-badge)](https://www.biorxiv.org/content/10.64898/2026.05.15.725427v4)

> **Note:** This repository contains the supplementary analysis code for the MedAGI workshop paper at MICCAI 2026, *A Comparative Evaluation of Structural MRI Foundation Models for Age, Sex, and Body-Mass Index Predictions*: the PPMI evaluation, the cross-model feature correlations (Fig. 2) and the preprocessing sensitivity analysis (Fig. 3). It is kept as a record of that study. The core benchmark is maintained and continuously updated at **[BrainFMBench](https://github.com/epics-lab/BrainFMBench)**.

## additional-evaluation-brainfm

Supplementary evaluation of structural MRI foundation models against FreeSurfer-derived features across three public neuroimaging datasets.

---

## Overview

Foundation models for brain MRI promise general-purpose representations that transfer across tasks, but how well do they hold up against classical pipelines like FreeSurfer? The paper benchmarks four publicly available structural MRI foundation models against FreeSurfer-derived features on three datasets, evaluating sex classification, brain age prediction and BMI prediction.

All preprocessing, feature extraction and downstream evaluation are scripted and run on a SLURM HPC cluster using containerized pipelines.

---

## Models Evaluated

| Model | Architecture | Pretraining | Embedding | Preprocessing in This Study |
|---|---|---|---|---|
| **AnatCL** (Global Descriptor) | ResNet-18 | Weakly contrastive | 512 | CAT12 (VBM) |
| **AnatCL** (Local Descriptor) | ResNet-18 | Weakly contrastive | 512 | CAT12 (VBM) |
| **BrainIAC** | ViT-B/16 | Self-supervised, SimCLR | 768 | TurboPrep *(main)* + BrainIAC pipeline *(sensitivity)* |
| **SwinBrain** | Swin UNETR | Self-supervised, cross-contrast context recovery | 384 | TurboPrep *(main)* + BrainIAC pipeline *(sensitivity)* |
| **3D-Neuro-SimCLR** | ResNet-18 | Self-supervised, SimCLR | 512 | TurboPrep |
| **FreeSurfer** *(baseline)* | — | — | 136 / 800 / 140 | Pre-computed FreeSurfer features |

FreeSurfer features combine cortical thickness and surface area: aparc (Desikan-Killiany) and Schaefer 400-parcel atlases for HBN and NKI (v6.0.1 via RBC), and aparc for PPMI (v7.3.2).

---

## Datasets

| Dataset | N | Sex (M/F) | Mean Age | BMI available | Notes |
|---|---|---|---|---|---|
| **HBN** | 1,000 | 519M / 481F | 11.33 ± 3.77 yrs | 963 subjects | Children and adolescents, multi-site |
| **NKI** | 958 | 357M / 601F | 41.99 ± 20.22 yrs | 956 subjects | Lifespan community sample |
| **PPMI** | 894 | 555M / 339F | 62.48 ± 9.99 yrs | — | Older adults, Parkinson's cohort |

3D-Neuro-SimCLR and BrainIAC are excluded from PPMI because both were pretrained on it.

---

## Tasks

- **Sex classification** (HBN, NKI, PPMI)
- **Brain age prediction** (HBN, NKI, PPMI)
- **BMI prediction** (HBN, NKI)

---

## Preprocessing Pipelines

### CAT12 VBM (for AnatCL)

CAT12 runs voxel-based morphometry, producing modulated, warped grey matter maps (`mwp1*.nii`) in MNI space at 1.5 mm isotropic. Jobs are parallelized per subject via SLURM arrays using Boutiques + Apptainer.

Output shape after interpolation: **(121 × 128 × 121)**

### TurboPrep (for BrainIAC, SwinBrain, 3D-Neuro-SimCLR)

TurboPrep performs N4 bias correction, skull stripping, MNI registration and intensity normalization at 1 mm isotropic. Each subject runs in an Apptainer container.

```bash
apptainer run turboprep.sif T1w.nii.gz output_dir/ mni_template.nii -m t1 -r r
```

Output used: `normalized.nii.gz`. Each model applies its own resizing and z-score normalization at load time:

| Model | Input Shape |
|---|---|
| BrainIAC | 96 × 96 × 96 |
| SwinBrain | 128 × 128 × 64 (T1w repeated across 3 channels) |
| 3D-Neuro-SimCLR | 150 × 192 × 192 (center-cropped) |

---

## Containers

### CAT12 — `rlbachen/cat12-segment-smooth`

[![Docker Pulls](https://img.shields.io/docker/pulls/rlbachen/cat12-segment-smooth)](https://hub.docker.com/r/rlbachen/cat12-segment-smooth)
![Docker Image Size](https://img.shields.io/docker/image-size/rlbachen/cat12-segment-smooth/latest)
![Docker Tag](https://img.shields.io/docker/v/rlbachen/cat12-segment-smooth)

The CAT12 preprocessing pipeline uses a custom Docker/Apptainer image built on top of [`jhuguetn/cat12`](https://hub.docker.com/r/jhuguetn/cat12), with one addition: a **built-in smoothing step (`[6 6 6]` mm FWHM)** applied after segmentation, so smoothing is reproducible and needs no separate call.

| | |
|---|---|
| **Image** | `rlbachen/cat12-segment-smooth:latest` |
| **Base image** | `jhuguetn/cat12` |
| **Added** | Gaussian smoothing kernel `[6 6 6]` mm FWHM |
| **Size** | 14.4 GB |
| **Source** | [github.com/rlbachen/cat12-segment-smooth](https://github.com/rlbachen/cat12-segment-smooth) |
| **Docker Hub** | [hub.docker.com/r/rlbachen/cat12-segment-smooth](https://hub.docker.com/r/rlbachen/cat12-segment-smooth) |

Build source in this repository:

- **`cat12.dockerfile`** extends the base CAT12 image with the custom entrypoint.
- **`entrypoint.sh`** runs CAT12 segmentation, locates the output `mwp1` file, then applies `[6 6 6]` mm FWHM smoothing.

**Pull and convert to Apptainer `.sif`:**

```bash
apptainer pull cat12_prepro.sif docker://rlbachen/cat12-segment-smooth:latest
```

The `.sif` file is referenced in the Boutiques descriptor and passed to all SLURM jobs via `--imagepath`.

---

## Evaluation Framework

### Feature Extraction

Features are extracted in inference mode with no fine-tuning. Each model produces a fixed-size embedding per subject:

- **AnatCL**: average of the 5 fold checkpoints, as recommended by the authors
- **BrainIAC**: CLS token from the ViT output
- **SwinBrain**: global average pooling over the `encoder10` output
- **3D-Neuro-SimCLR**: ResNet-18 backbone output, projector removed

### Downstream Probe

A **Random Forest** is used as the probe for all tasks, with conservative settings and no task-specific tuning, so differences reflect the representations rather than the probe:

- 200 trees, `max_depth=6`, `min_samples_split=5`
- Classification: `max_features=sqrt(d)`, balanced class weights
- Regression: `max_features=d`, no class weighting
- Features z-scored with training-set statistics only

**Evaluation protocol:**
- 90/10 train-test split, stratified for classification
- 5-fold cross-validation on the training portion, repeated over 5 random seeds
- Learning curves over training fraction α ∈ {1%, 5%, 10%, 15%, 25%, 40%, 60%, 80%, 100%}; the paper reports α = 100%
- Metrics: balanced accuracy for sex, MAE for age and BMI

### Statistical Testing

Bonferroni-corrected permutation tests (9,999 resamples) compare each model against the FreeSurfer baselines on fold-level scores. Only models beating FreeSurfer at full training size are tested.

---

## Correlation Analysis (Fig. 2)

Cross-model feature correlation matrices show how each model's representation relates to the others and to FreeSurfer. Features are z-scored, hierarchically clustered within each model (Ward's method) and shown as a full pairwise Pearson correlation heatmap. FreeSurfer features are color-coded by type: surface area or cortical thickness.

---

## Preprocessing Sensitivity Analysis (Fig. 3)

To check that TurboPrep did not favour 3D-Neuro-SimCLR, BrainIAC and SwinBrain were also evaluated under alternative pipelines on the same subjects:

| Preprocessing | Label | Description |
|---|---|---|
| TurboPrep | `_TP` | Main pipeline used for all TurboPrep models |
| BrainIAC pipeline, T1 template | `_T1` | BrainIAC training pipeline: N4, resampling, rigid MNI registration, HD-BET |
| BrainIAC pipeline, reference template | `_T2` | Same pipeline with the reference template from the BrainIAC repository |

---

## Reproducibility Notes

- All SLURM jobs use `--nodes=1` to avoid distributed non-determinism
- `OMP_NUM_THREADS`, `MKL_NUM_THREADS`, `OPENBLAS_NUM_THREADS` set to 1
- `torch.set_num_threads(1)` for CPU inference
- Preprocessing containers are pinned by `.sif` file, not pulled at runtime

### Dependencies (key packages)

```
torch
monai
nibabel
scikit-learn
scipy
pandas
matplotlib
anatcl
boutiques
```

---

## Citation

If you use this code, please cite the preprint for now:

```bibtex
@article{encin2026comparative,
  title     = {A Comparative Evaluation of Structural MRI Foundation Models for Age, Sex, and Body-Mass Index Predictions},
  author    = {Encin, Arel and Gilmore, Asa and Rokem, Ariel and Dickie, Erin and Glatard, Tristan},
  journal   = {bioRxiv},
  pages     = {2026.05.15.725427},
  year      = {2026},
  publisher = {Cold Spring Harbor Laboratory},
  doi       = {10.64898/2026.05.15.725427}
}
```

The paper was presented at the MedAGI workshop at MICCAI 2026 ([paper page](https://papers.miccai.org/miccai-2026-sat/MedAGI_025.html)). Once the proceedings are published, please cite the MICCAI version instead.

---

## License

See `LICENSE` for details. Dataset access is governed by the respective data use agreements (HBN, NKI, PPMI).
