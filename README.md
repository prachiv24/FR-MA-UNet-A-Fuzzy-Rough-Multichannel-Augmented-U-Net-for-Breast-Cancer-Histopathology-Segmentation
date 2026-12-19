# FR-MA-UNet: A Fuzzy–Rough Multichannel Augmented U-Net for Breast Cancer Histopathology Segmentation

Code and results for the paper **"FR-MA-UNet: A Fuzzy–Rough Multichannel Augmented U-Net for Breast Cancer Histopathology Segmentation"**
(Debjanee Murdia, Prachi Verma, Pragati Verma; supervisor: Rohit Kumar, Netaji Subhas University of Technology, New Delhi).

## Overview

FR-MA-UNet is a U-Net with an ImageNet-pretrained ResNet34 encoder. Its input stacks the RGB patch with fuzzy feature maps computed from the image alone. A fuzzy–rough dependency degree drives a greedy forward selection (QuickReduct style) that keeps the most discriminative maps.

The study segments five tissue classes on the BCSS dataset: background, tumor, stroma, lymphocytic infiltrate and necrosis. It compares four inputs under patient-level 5-fold cross-validation:

1. RGB
2. RGB + all nine fuzzy maps
3. RGB + a random subset of six fuzzy maps
4. RGB + the fuzzy–rough selected subset

**Main finding:** fuzzy feature channels raise the mean foreground Dice from 0.705 (RGB) to 0.750–0.767, mainly through better necrosis segmentation. The fuzzy–rough subset does not outperform random or full selection, and no difference is statistically significant with five folds. The evidence supports fuzzy feature channels, not the superiority of fuzzy–rough selection.

## Repository contents

| File | Description |
|---|---|
| `code.ipynb` | Full notebook: data preparation, fuzzy maps, fuzzy–rough selection, training and evaluation |
| `config.json` | Hyperparameters and settings used for all reported runs |
| `runs.json` | Raw results of all runs (4 variants × 5 folds) |
| `per_fold_metrics.csv` | Metrics for each fold and input variant |
| `summary_mean_std.csv` | Mean ± std over folds for each input variant |
| `per_class_proposed.csv` | Per-class metrics of the proposed model (RGB+FR) |
| `fr_selection.json` | Fuzzy–rough selected features in each fold |
| `fig_ablation.png` | Mean foreground Dice per input and per-class Dice |
| `fig_confusion.png` | Row-normalized confusion matrix of RGB+FR |
| `fig_curves.png` | Training and validation loss curves |
| `fig_gamma.png` | Fuzzy–rough dependency degree of features |
| `fig_qualitative.png` | Qualitative segmentation examples |

## Method summary

- **Data:** BCSS patches (derived from TCGA), resized from 512×512 to 256×256. Up to 8 patches with the largest annotated area are kept per patient, giving 1,194 patches.
- **Splits:** patient-level 5-fold cross-validation (seed 42). 15% of the remaining patients in each fold form a validation set for early stopping.
- **Fuzzy maps (9):** red, green, blue, hematoxylin, eosin, saturation, edge strength, local entropy and local standard deviation, scaled per patch with an S-function.
- **Selection:** greedy forward search on γ_B(D) over a class-balanced sample of 2,000 training pixels, up to 6 features.
- **Network:** U-Net, ResNet34 (ImageNet), cross-entropy + Dice loss, Adam (lr 1e-4, cosine schedule), batch size 8, up to 25 epochs, early stopping with patience 6.

All settings are in `config.json`.

## How to run

1. Open `code.ipynb` in Kaggle or Google Colab (a GPU is recommended).
2. Install the dependencies (the notebook installs missing packages automatically):
   `torch`, `segmentation-models-pytorch`, `numpy`, `pandas`, `scipy`, `scikit-image`, `pillow`, `matplotlib`, `tqdm`, `kagglehub`
3. Run all cells. The notebook downloads the BCSS patch dataset using `kagglehub`, runs all four input variants in all five folds, and regenerates the tables and figures. Results are written to the `results` folder.

## Limitations

- Patches were selected by annotated area, so the evaluation patches are densely annotated and the background class is not representative.
- Five folds with one seed per fold are not enough for statistical significance.
- One dataset only, without external validation.

FR-MA-UNet is a research prototype and is not validated for clinical use.

## Data and license

BCSS is public (CC0 1.0) and derived from TCGA. No new patient data were collected.

Dataset reference: M. Amgad et al., "Structured crowdsourcing enables convolutional segmentation of histology images," *Bioinformatics*, vol. 35, no. 18, pp. 3461–3467, 2019.

## Citation

```bibtex
@misc{murdia2026frmaunet,
  title  = {FR-MA-UNet: A Fuzzy--Rough Multichannel Augmented U-Net for Breast Cancer Histopathology Segmentation},
  author = {Murdia, Debjanee and Verma, Prachi and Verma, Pragati},
  year   = {2026}
}
```
