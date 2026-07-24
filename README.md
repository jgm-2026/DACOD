# DACOD: Difficulty-Aware Camouflaged Object Detection

Official repository for **DACOD: A Difficulty-Aware Camouflaged Object Detection Framework**.

> **Repository status:** Initial public release. Source code, configuration files, trained weights, and complete reproduction instructions are being organized for release.

## Overview

DACOD is a camouflaged object detection framework that performs:

1. RGB image processing and semantic feature extraction;
2. coarse camouflaged-object prediction;
3. multi-cue difficulty estimation;
4. difficulty-guided specialist refinement; and
5. cue-adaptive fusion for final segmentation.

The framework is designed to improve segmentation under difficult camouflage conditions, including weak boundaries, foreground–background similarity, texture confusion, low contrast, occlusion, and complex scenes.

## Repository Structure

```text
DACOD/
├── configs/          # Experiment and model configuration files
├── data/             # Dataset instructions and split files only
├── docs/             # Supplementary documentation
├── figures/          # Architecture and qualitative-result figures
├── models/           # Model definitions
├── notebooks/        # Colab/Jupyter notebooks
├── scripts/          # Training, evaluation, and inference scripts
├── src/              # Reusable source modules
├── weights/          # Weight download instructions; do not commit large weights directly
├── CITATION.cff
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation

```bash
git clone https://github.com/jgm-2026/DACOD.git
cd DACOD

python -m venv .venv
```

Activate the environment:

**Windows**

```bash
.venv\Scripts\activate
```

**Linux/macOS**

```bash
source .venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

## Datasets

DACOD is evaluated using publicly available camouflaged object detection datasets. Dataset images and annotations are **not redistributed in this repository**. Download each dataset from its official source and arrange it according to [`data/README.md`](data/README.md).

Expected dataset folders:

```text
datasets/
├── CAMO/
├── COD10K/
├── CHAMELEON/
└── NC4K/
```

Update these names and paths to match the final training and evaluation code.

## Training

The final command will be documented after the training scripts and configuration files are uploaded.

```bash
python scripts/train.py --config configs/dacod.yaml
```

## Evaluation

```bash
python scripts/evaluate.py \
    --config configs/dacod.yaml \
    --checkpoint /path/to/dacod_checkpoint.pth
```

## Inference

```bash
python scripts/infer.py \
    --input /path/to/image_or_folder \
    --checkpoint /path/to/dacod_checkpoint.pth \
    --output outputs/
```

## Pretrained Models

Pretrained checkpoints will be provided through a GitHub Release or an external archival repository. See [`weights/README.md`](weights/README.md).

## Main Results

Add the final verified results from the submitted manuscript here. Do not manually retype values without checking them against the final paper and evaluation logs.

| Dataset | S-measure | Weighted F-measure | MAE | E-measure |
|---|---:|---:|---:|---:|
| CHAMELEON |  0.912 | 0.897 | 0.021 |  0.977 |
| CAMO-Test |  0.894 |  0.907 |  0.038 |  0.969 |
| COD10K-Test |  0.902 | 0.875 |  0.018 |  0.982 |
| NC4K | 0.912 |  0.914 |  0.025 |  0.976 |

## Paper

The manuscript and citation information will be updated after publication or when a public preprint is available.

```bibtex
@article{marcelo2026dacod,
  title   = {DACOD: A Difficulty-Aware Camouflaged Object Detection Framework},
  author = {Marcelo, Jinky and Cordel, Macario and Ilao, Joel},
  journal = {Under review},
  year    = {2026}
}
```

Replace the provisional citation after publication.

## Reproducibility Checklist

- [ ] Final model code
- [ ] Training script
- [ ] Evaluation script
- [ ] Inference script
- [ ] Dataset preparation instructions
- [ ] Dataset split files
- [ ] Configuration files
- [ ] Package versions
- [ ] Pretrained checkpoint
- [ ] Final metric logs
- [ ] Qualitative examples
- [ ] Published-paper citation

## License

A software license has not yet been selected. Add a license only after confirming that it is compatible with all reused code, pretrained backbones, datasets, and third-party components.

## Contact

For questions about this repository, open a GitHub issue.
