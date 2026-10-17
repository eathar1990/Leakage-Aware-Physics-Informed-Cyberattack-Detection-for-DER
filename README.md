[README (2).md](https://github.com/user-attachments/files/33598827/README.2.md)
# Leakage-Aware Physics-Informed Cyberattack Detection for Distributed Energy Resources

Research reproduction notebook for evaluating lightweight, physics-informed machine learning for cyberattack detection in **distributed energy resources (DERs)**, with an emphasis on how evaluation splits affect reported performance.

## Overview

The project studies the **ELECTRON SUC1** physical scenarios **S1–S3**, involving man-in-the-middle (MITM) assisted false-data injection (FDI) attacks on wind-power measurements, battery energy storage system (BESS) measurements, and BESS set-points. It compares contiguous temporal-block holdouts with repeated random row splits to investigate sensitivity to temporal distribution shift and potential data leakage.

**Scope:** Binary classification using *derived proxy attack labels*, not independently verified attack ground truth. The network-only S4 scenario is excluded.

## Dataset

Source: [ELECTRON SUC1/S1–S4 dataset (Zenodo)](https://doi.org/10.5281/zenodo.12773981).

| Scenario | Target | Samples | Proxy attack samples |
| --- | --- | ---: | ---: |
| S1 | Wind active-power measurements | 242 | 69 |
| S2 | BESS active-power measurements | 206 | 82 |
| S3 | BESS reference/set-point | 205 | 81 |
| **Total** | | **653** | **232** |

The remaining 421 samples have normal proxy labels. The notebook attempts to retrieve the required CSV and MAT files from Zenodo automatically.

## Methodology

The **25-feature representation** comprises:

- **10 shared numeric measurements** describing the operating state.
- **5 signed physical residuals** capturing reported-versus-actual and reference-signal inconsistencies.
- **10 first-order differences**, one per raw measurement, capturing adjacent-sample changes.

Four supervised configurations are evaluated:

1. Random Forest (RF; 300 trees, balanced class weights).
2. Histogram Gradient Boosting (HGB).
3. Logistic Regression (LogReg; standard scaling and balanced class weights).
4. Equal-weight soft-voting ensemble of RF, HGB, and LogReg.

For **temporal evaluation**, each scenario is partitioned into four contiguous row blocks; corresponding blocks across S1–S3 form each held-out test fold. The notebook also compares ten stratified random 80/20 train/test splits.

## Results reported in the paper

| Model | Mean temporal F1 | Mean random-split F1 |
| --- | ---: | ---: |
| Random Forest | 0.767 | 0.987 |
| Histogram Gradient Boosting | 0.796 | 0.988 |
| Logistic Regression | 0.622 | 0.662 |
| Soft-voting ensemble | **0.802** | 0.984 |

Performance varies substantially across temporal folds. In the fourth fold, F1 falls to **0.372** for RF and **0.381** for HGB and the ensemble. These results highlight evaluation sensitivity; the differences **cannot be attributed exclusively to leakage**.

## Getting started

### Requirements

- Python 3 with Jupyter Notebook or JupyterLab
- `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`

Install dependencies:

```bash
python -m pip install notebook numpy pandas matplotlib scipy scikit-learn
```

### Run the notebook

1. Clone this repository or download its files.
2. Open `DER.ipynb` in Jupyter.
3. In the configuration cell, keep `DOWNLOAD = True` to download the dataset, or set it to `False` if the dataset files are already in `data/`.
4. Run the notebook cells in order.

```bash
jupyter notebook DER.ipynb
```

The notebook uses `data/` for dataset files and `results/` for generated metric tables and plots. Outputs include fold-level metrics, aggregate results, random-split comparisons, and ROC figures. Network access is required for automatic dataset download.

## Reproducibility and limitations

- Proxy labels may be derived from signal mismatches; those signal relationships also appear among model inputs, creating **label–feature coupling**.
- Some label thresholds, lag choices, feature checks, and first differences are computed **before** splitting. Consequently, the pipeline is not fully leakage-free.
- Temporal blocks are contiguous row segments, **not independently validated physical operating cycles**. Leave-one-block-out evaluation is not forward-only forecasting.
- The dataset is small and limited to one environment and three physical scenarios; results do not establish deployment performance or superiority over other methods.
- A stronger validation would use independent attack annotations, training-only preprocessing, boundary-safe features, and forward-chaining evaluation.

## Repository contents

```text
.
├── DER.ipynb        # Data preparation, feature engineering, models, evaluation and plots
├── README.md        # Project documentation
├── data/            # Downloaded dataset files (created when running)
└── results/         # Generated tables and figures (created when running)
```

## References

- Hadjidemetriou et al., *Dataset SUC1/S1–S4: Cyberattack scenarios on DER energy management and control*, Zenodo (2024). https://doi.org/10.5281/zenodo.12773981
- Hadjidemetriou et al., *Sandboxing use case 1 (SUC1): Cyber attack affecting DER Energy Management and Control*, Zenodo (2024). https://doi.org/10.5281/zenodo.12923889

## Research context

This repository accompanies the manuscript **“Leakage-Aware Physics-Informed Cyberattack Detection for Distributed Energy Resources.”** The reported results above are from the manuscript; run the notebook to reproduce and inspect the results in your environment.
