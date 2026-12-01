<div align="center">

# IGMamba

### Inverse External with Gated Attention Driven Mamba for Biomedical Image Segmentation

**A local–global Mamba–CNN framework for accurate biomedical image segmentation**

[![Paper](https://img.shields.io/badge/Paper-Expert%20Systems%20with%20Applications-245C8B?style=flat-square)](https://doi.org/10.1016/j.eswa.2026.133837)
[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.eswa.2026.133837-2B80B9?style=flat-square)](https://doi.org/10.1016/j.eswa.2026.133837)
[![License](https://img.shields.io/badge/License-Apache%202.0-63748B?style=flat-square)](IGMamba/LICENSE)

[**Paper**](https://doi.org/10.1016/j.eswa.2026.133837) · [**Source code**](https://github.com/cpengfeng/IGMamba/tree/main/IGMamba) · [**Original repository**](https://github.com/Brainsmatics/IGMamba)

</div>

---

## Overview

**IGMamba** is an encoder–decoder framework for biomedical image segmentation, designed to combine fine-grained local structure perception with long-range contextual modeling. Its **IG-Mamba block** combines complementary local and global branches, followed by adaptive feature refinement:

- **Inverse External Attention Dilation (IEAD)** — aggregates multi-scale local features to better preserve fine structures and boundaries.
- **Vision Mamba (VM)** — captures long-range dependencies using state-space modeling.
- **Gated Attention (GA)** — adaptively refines fused local–global representations and suppresses irrelevant responses.

<p align="center">
  <img src="assets/igmamba_overview.svg" alt="Conceptual overview of IGMamba: parallel IEAD and Vision Mamba branches, feature fusion and gated attention" width="900" />
</p>

> The diagram above is a **simplified conceptual overview** of the method, not a reproduction of the paper's complete network architecture. Refer to **Fig. 1** of the [paper](https://doi.org/10.1016/j.eswa.2026.133837) for the original architecture.

## Main results

The paper evaluates IGMamba on **four biomedical image segmentation datasets**: an in-house **superior cervical ganglion (SCG)** dataset and three public datasets, **NuInsSeg**, **GlaS**, and **ISIC2017**.

<p align="center">
  <img src="assets/segmentation_results.svg" alt="IGMamba quantitative segmentation results on SCG, NuInsSeg, GlaS and ISIC2017" width="900" />
</p>

### Quantitative segmentation performance

The following results are **reported in the published paper (Tables 2–5)**. All values are percentages; **higher is better**.

| Dataset | Task | DSC (%) ↑ | mIoU (%) ↑ | Accuracy (%) ↑ |
|:--|:--|--:|--:|--:|
| **SCG** | Neuronal cell body segmentation | **92.35** | **85.79** | **98.10** |
| **NuInsSeg** | Multi-organ nucleus segmentation | **85.85** | **75.22** | **95.85** |
| **GlaS** | Colorectal gland segmentation | **90.80** | **83.15** | **90.49** |
| **ISIC2017** | Skin lesion segmentation | **91.48** | **84.30** | **96.53** |

**DSC**: Dice Similarity Coefficient; **mIoU**: the foreground IoU metric reported as mIoU in the paper; **Accuracy**: pixel-wise accuracy. Numbers above are the reported single-run comparison results, **not** averages across repeated runs.

### Comparison with representative methods

For context, the table below selects a representative comparator **within each dataset**, rather than combining results from different datasets. Differences are in **percentage points (pp)**.

| Dataset | Reference method | Reference DSC | IGMamba DSC | Δ DSC | Reference mIoU | IGMamba mIoU | Δ mIoU |
|:--|:--|--:|--:|--:|--:|--:|--:|
| SCG | VM-UNet | 90.91 | **92.35** | **+1.44 pp** | 82.84 | **85.79** | **+2.95 pp** |
| NuInsSeg | U-MambaEnc | 85.12 | **85.85** | **+0.73 pp** | 74.10 | **75.22** | **+1.12 pp** |
| GlaS | VM-UNet | 90.45 | **90.80** | **+0.35 pp** | 82.57 | **83.15** | **+0.58 pp** |
| ISIC2017 | LKMUNet | 90.12 | **91.48** | **+1.36 pp** | 83.85 | **84.30** | **+0.45 pp** |

*Source: Tables 2–5 in the published paper. These are selected comparisons, not exhaustive rankings.*

### Qualitative segmentation results

The paper also provides qualitative comparisons against other segmentation networks:

- **Fig. 4:** SCG neuronal cell bodies and NuInsSeg nucleus segmentation.
- **Fig. 5:** GlaS gland and ISIC2017 skin lesion segmentation.
- **Fig. 6:** Qualitative ablation results on the SCG dataset.

In the qualitative prediction-error visualizations, **green** indicates correctly segmented pixels, **red** indicates missed foreground pixels, and **blue** indicates false-positive pixels. Refer to the [published paper](https://doi.org/10.1016/j.eswa.2026.133837) for the original image panels; the SVG chart above is a visualization of the paper's **reported metrics**, not a substitute for these segmentation examples.

### Ablation study (SCG)

The model components were evaluated in the SCG experiments (**Table 6** of the paper).

| Configuration | DSC (%) ↑ | mIoU (%) ↑ | Accuracy (%) ↑ |
|:--|--:|--:|--:|
| Base model (VM-UNet) | 90.91 | 82.84 | 97.73 |
| Base + EA | 91.55 | 84.42 | 97.88 |
| Base + IEA | 91.72 | 84.72 | 97.94 |
| Base + IEAD | 91.81 | 84.87 | 98.00 |
| Base + GA | 91.99 | 85.17 | 98.01 |
| **Base + IEAD + GA (IGMamba)** | **92.35** | **85.79** | **98.10** |

EA = External Attention; IEA = Inverse External Attention; IEAD = Inverse External Attention Dilation; GA = Gated Attention. This table shows **selected configurations** from the complete ablation study, rather than every row of Table 6.

### Robustness and efficiency

- **Repeated runs (Table 8):** IGMamba reports **92.30 ± 0.16 DSC** and **85.71 ± 0.32 mIoU** on SCG, and **86.18 ± 0.16 DSC** and **75.71 ± 0.25 mIoU** on NuInsSeg (mean ± standard deviation across three independent runs).
- **Complexity (Table 7):** **30M parameters** and **23.0G FLOPs**, measured for an input of **512 × 512**.
- **Inference speed (Fig. 7):** **over 30 FPS** on a single **NVIDIA RTX A6000 GPU**, as reported in the paper. The speed depends on the hardware and evaluation setup.

## Datasets

| Dataset | Images used in the paper | Description | Availability |
|:--|:--|:--|:--|
| SCG | 719 train / 384 test | PI-stained neuronal cell bodies from fMOST microscopy | In-house; not bundled here |
| GlaS | 85 train / 80 test | H&E colorectal gland histology | Public; download separately |
| ISIC2017 | 1,500 train / 650 test | Dermoscopic skin lesions | Public; download separately |
| NuInsSeg | 532 train / 133 test | H&E nuclei from multiple human/mouse organs | Public; download separately |

The counts follow Section 3.1 of the paper. **No dataset or trained checkpoint is included in this repository.** To reproduce a particular experiment, prepare the corresponding data and adapt the configuration for that dataset.

## Repository structure

```text
IGMamba/                         # Repository root
├── README.md
├── assets/                      # README diagrams and plots (this update)
│   ├── igmamba_overview.svg
│   └── segmentation_results.svg
└── IGMamba/                      # Python project
    ├── configs/config_setting.py # Dataset and training configuration
    ├── datasets/dataset.py       # Image/mask dataset loader
    ├── models/igmamba/           # IGMamba model implementation
    ├── train.py                  # Training entry point
    ├── test.py                   # Standalone evaluation entry point
    ├── engine.py                 # Training/validation/evaluation loops
    ├── environment.yml          # Original conda environment
    └── LICENSE                  # Apache License 2.0
```

## Getting started

### 1. Clone and set up the environment

```bash
git clone https://github.com/cpengfeng/IGMamba.git
cd IGMamba/IGMamba
conda env create -f environment.yml
conda activate vmunet
```

**Environment note:** The provided `environment.yml` reflects the authors' original Linux/CUDA setup (including pinned legacy packages and a machine-specific `prefix`). You may need to remove the `prefix` entry and adapt PyTorch/CUDA/Mamba dependencies for your system. A CUDA-capable GPU is required by the current training code.

### 2. Prepare the data

The **current dataset loader** (`IGMamba/datasets/dataset.py`) expects `train` and **`val`** folders under the selected `data_path`:

```text
data/
└── <dataset_name>/
    ├── train/
    │   ├── images/    # input images; matching file order/names
    │   └── masks/     # binary segmentation masks
    └── val/
        ├── images/
        └── masks/
```

Input images are loaded as RGB and masks as grayscale. Ensure images and masks correspond and that each mask uses foreground/background labels consistent with the dataset loader.

> **Important:** The original README used a `test/` folder, but the checked-in loader actually reads `val/` for non-training data. For consistent reproduction, follow the code's `val/` convention or change the loader explicitly.

### 3. Configure your experiment

Edit [`IGMamba/configs/config_setting.py`](IGMamba/configs/config_setting.py):

- `datasets` and `data_path`: dataset identifier and prepared local data location.
- `train_transformer` / `test_transformer`: preprocessing/augmentation for your selected dataset.
- `gpu_id`, `batch_size`, `epochs`, and related training options.

**Reproducibility note:** Some dataset names and branches in the released configuration are not aligned (for example, a dataset name present in the transform selection may not appear in the path selection). Check both branches before changing datasets. The default configuration is set to `hou` and is **not** a ready-to-run configuration for every public dataset. Also, the released `IGMamba/models/igmamba/igmamba.py` imports `IGVSSM` but instantiates `VSSM`; change that constructor name to `IGVSSM` before running the code, or a `NameError` will occur.

### 4. Train

From the Python project directory (`IGMamba/IGMamba`):

```bash
python train.py
```

Training artifacts are saved under a timestamped `results/` directory, with model checkpoints in its `checkpoints/` subdirectory.

### 5. Evaluate

The training script contains a validation/testing phase using its saved best checkpoint. For standalone evaluation, the repository also includes:

```bash
python test.py
```

**Before running `test.py`, edit it to point to your actual checkpoint.** The current version hardcodes a machine-specific `model_path` and a checkpoint filename from the authors' environment. Running it unchanged on a new machine will not load your own trained weights.

## Citation

If you find IGMamba useful in your research, please cite:

```bibtex
@article{feng2027igmamba,
  title   = {IGMamba: Inverse external with gated attention driven mamba for biomedical image segmentation},
  author  = {Feng, Chuanpeng and Cai, Zibin and Liu, Hongqin and Li, Jieyu and Lu, Zhikang and Bi, Shukang and Li, Xiangning and Li, Anan and Xiao, Chi},
  journal = {Expert Systems with Applications},
  volume  = {333},
  pages   = {133837},
  year    = {2027},
  doi     = {10.1016/j.eswa.2026.133837}
}
```

**Publication:** [Expert Systems with Applications, Volume 333 (2027), Article 133837](https://doi.org/10.1016/j.eswa.2026.133837). DOI assigned in 2026; journal volume year 2027.

## Acknowledgments and license

This repository retains code from the original [Brainsmatics/IGMamba](https://github.com/Brainsmatics/IGMamba) project. The original project acknowledges code and ideas from [VM-UNet](https://github.com/JCruan519/VM-UNet), [External Attention](https://arxiv.org/abs/2105.02358), and [MALUNet](https://github.com/JCruan519/MALUNet).

The original source code includes an [Apache License 2.0](IGMamba/LICENSE). Please retain its license and notices when redistributing or modifying code.

---

<p align="center"><sub>Quantitative figures and values in this README were transcribed from the published article; the overview and bar chart are newly drawn explanatory graphics.</sub></p>
