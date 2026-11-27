<div align="center">

# fMRI-Connectome-MDD

**Resting-state fMRI functional connectivity and exploratory MDD classification, end to end in Google Colab.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Nilearn](https://img.shields.io/badge/Nilearn-2F6DB5)
![Dataset](https://img.shields.io/badge/Dataset-OpenNeuro_ds002748-1F7A5C)

[![Notebook 1 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/negareri/fMRI-Connectome-MDD/blob/main/notebooks/ds002748_Notebook1.ipynb)
[![Notebook 2 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/negareri/fMRI-Connectome-MDD/blob/main/notebooks/ds002748_Notebook2.ipynb)
[![Notebook 3 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/negareri/fMRI-Connectome-MDD/blob/main/notebooks/ds002748_Notebook3.ipynb)
[![Notebook 4 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/negareri/fMRI-Connectome-MDD/blob/main/notebooks/ds002748_Notebook4.ipynb)

</div>

---

The project uses fMRIPrep derivatives of the OpenNeuro **[ds002748](https://openneuro.org/datasets/ds002748)** dataset to extract AAL3 ROI time series, estimate static functional connectivity, derive connectome features, and compare classical machine-learning pipelines for major depressive disorder (MDD).

<p align="center">
  <img src="assets/pipeline-overview.svg" alt="Four-stage pipeline: prepare OpenNeuro derivatives, extract AAL3 signals, calculate connectomes, and compare ML pipelines" width="100%">
</p>

## Highlights

- **Four notebooks, one pipeline:** from raw OpenNeuro derivatives to a comparison of 24 classification configurations.
- **Two connectivity types:** Pearson and partial correlation, each reduced to 13,695 edge features per participant.
- **Three feature representations plus the original features:** ANOVA, LASSO and PCA, evaluated with SVM, KNN and random forest.
- **Balanced accuracy as the primary metric**, because MDD is the majority class (51 of 72 participants).

## Dataset and labels

| Item | Value |
| --- | --- |
| Source dataset | OpenNeuro [ds002748](https://openneuro.org/datasets/ds002748) |
| Imaging inputs | fMRIPrep preprocessed resting-state BOLD images and confound time series |
| Participants | 72 total |
| Groups | 51 MDD; 21 healthy controls (HC) |
| Label coding | `0 = control`, `1 = depr` |
| Parcellation | AAL3; 166 active ROIs |
| Connectivity features | 13,695 unique ROI-pair edges per participant (`166 × 165 / 2`) |

The first notebook downloads the required derivative files directly from the public OpenNeuro S3 bucket. No manual dataset download is needed in Colab.

## Notebooks

Run the notebooks in order. Each one installs its own runtime dependencies and either generates or downloads the inputs it needs.

| Step | Notebook | Purpose | Open in Colab |
| :---: | :--- | :--- | :---: |
| 1 | `ds002748_Notebook1.ipynb` | Download derivatives and extract AAL3 ROI time series | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/negareri/fMRI-Connectome-MDD/blob/main/notebooks/ds002748_Notebook1.ipynb) |
| 2 | `ds002748_Notebook2.ipynb` | Estimate Pearson and partial connectivity | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/negareri/fMRI-Connectome-MDD/blob/main/notebooks/ds002748_Notebook2.ipynb) |
| 3 | `ds002748_Notebook3.ipynb` | Inspect labels; explore ANOVA, LASSO and PCA | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/negareri/fMRI-Connectome-MDD/blob/main/notebooks/ds002748_Notebook3.ipynb) |
| 4 | `ds002748_Notebook4.ipynb` | Tune and compare classification pipelines | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/negareri/fMRI-Connectome-MDD/blob/main/notebooks/ds002748_Notebook4.ipynb) |

> **Tip:** Notebooks 2 to 4 can fetch the archived/intermediate repository outputs required for their respective stages, so you can start from any step.

## Workflow

```text
OpenNeuro ds002748 fMRIPrep derivatives
             │
             ▼
[1] Confound regression + filtering + AAL3 time-series extraction
             │  72 subject-level time-series arrays + ROI metadata
             ▼
[2] Pearson / partial functional connectivity
             │  166 × 166 matrices → 13,695-edge feature vectors
             ▼
[3] Exploratory feature analysis
             │  ANOVA | LASSO | PCA
             ▼
[4] Classification comparison
    2 connectivity types × 4 feature representations × 3 classifiers
    = 24 evaluated configurations
```

## Methods at a glance

### 1. ROI time-series extraction

- **Atlas:** AAL3, resampled to the functional image space with nearest-neighbor interpolation.
- **Nuisance regressors:** translations (`trans_x/y/z`), rotations (`rot_x/y/z`), CSF and white matter from fMRIPrep confounds.
- **Temporal processing:** linear detrending, sample z-score standardization and a 0.01 to 0.10 Hz band-pass filter.
- **TR:** 2.5 seconds, supplied to `NiftiLabelsMasker`.

### 2. Functional connectivity

For every participant, Notebook 2 estimates the **Pearson correlation** and the **partial correlation** (Nilearn's connectivity estimator) between all ROI time-series pairs. Only the upper triangle (excluding the diagonal) is kept, giving 13,695 features per connectivity type and participant.

The matrix is the complete pairwise representation for one participant: each cell is the correlation between two AAL3 regions. For interpretability, Notebook 3 maps selected edges back onto a circular connectome, where each colored segment is an ROI and each chord is a selected connection.

<table align="center">
  <tr>
    <td width="50%" align="center"><img src="outputs/notebook2/figs/pearson_matrix_example.png" alt="Pearson functional-connectivity matrix for participant sub-01" width="100%"></td>
    <td width="50%" align="center"><img src="outputs/notebook3/figs/lasso_pearson_circle.png" alt="Circular connectome showing LASSO-selected Pearson functional connections" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><strong>All pairwise Pearson correlations</strong><br><sub>One 166 × 166 matrix per participant</sub></td>
    <td align="center"><strong>Selected connectome edges</strong><br><sub>Notebook 3 exploratory LASSO visualization</sub></td>
  </tr>
</table>

### 3. Feature representations

| Representation | Description |
| --- | --- |
| Original | All 13,695 edge features |
| ANOVA | Univariate `SelectKBest(f_classif)` selection |
| LASSO | L1-regularized logistic-regression selection via `SelectFromModel` |
| PCA | Principal components retaining a tuned fraction of variance |

Feature transformations are included inside the model pipelines used in Notebook 4.

### 4. Classification and metrics

| | Setting |
| --- | --- |
| Classifiers | Support vector machine (SVM), KNN, random forest |
| Validation | Shuffled 10-fold `StratifiedKFold`, `random_state=42` |
| Tuning | `GridSearchCV`, optimized for **balanced accuracy** |
| Reported metrics | Accuracy, balanced accuracy, sensitivity (MDD recall), specificity (HC recall), F1-score |

Balanced accuracy is the primary comparison metric because MDD is the majority class (51/72); raw accuracy can be inflated by majority-class predictions.

## Results

The repository includes precomputed feature matrices and a summary of the 24 configurations in [`outputs/notebook4/README.md`](outputs/notebook4/README.md).

<p align="center">
  <img src="assets/model-results.svg" alt="Top exploratory model configurations and a caution that the results are not clinical performance estimates" width="100%">
</p>

## Outputs

| Stage | Main artifacts |
| :---: | --- |
| Notebook 1 | `AAL3_timeseries_all_subjects.zip`: per-subject `*_timeseries.npy` files plus `extraction_metadata.json` ROI-column mapping |
| Notebook 2 | Pearson/partial FC matrix archives; feature-vector archives; `X_pearson.npy` and `X_partial.npy` (`72 × 13,695`) |
| Notebook 3 | `participants_with_labels.csv`, feature-selection visualizations and PCA summaries |
| Notebook 4 | Performance tables and Pearson/partial model-comparison heatmaps |

See the README in each [`outputs/`](outputs) subdirectory for stage-specific output descriptions and figures.

## Repository layout

```text
.
├── notebooks/
│   ├── ds002748_Notebook1.ipynb   # Download, QC, denoising, ROI time series
│   ├── ds002748_Notebook2.ipynb   # Functional connectivity and vectors
│   ├── ds002748_Notebook3.ipynb   # Labels, ANOVA, LASSO, PCA exploration
│   └── ds002748_Notebook4.ipynb   # ML pipelines and comparison
├── outputs/
│   ├── notebook1/                 # Time-series archive and ROI metadata
│   ├── notebook2/                 # FC archives and X_pearson/X_partial arrays
│   ├── notebook3/                 # Participant labels and feature-analysis notes
│   └── notebook4/                 # Model-comparison notes
├── assets/                        # SVG figures used in this README
└── README.md
```

## Run locally

```bash
git clone https://github.com/negareri/fMRI-Connectome-MDD.git
cd fMRI-Connectome-MDD
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install jupyter numpy pandas matplotlib seaborn scikit-learn nilearn awscli
jupyter notebook
```

The notebooks use Colab-oriented paths such as `/content` and shell commands such as `aws s3` and `wget`. For a local run, update those paths and make sure `awscli`, `wget` and a compatible Python scientific stack are available. Download volume and runtime depend on the environment.

## Interpretation and limitations

This repository is an educational/research workflow, not a deployable biomarker study.

- **Small, imbalanced sample:** 72 participants (51 MDD / 21 HC) and 13,695 edges create a high-dimensional, low-sample-size problem.
- **No independent external test set:** the reported values are exploratory internal-validation results, not evidence of generalization.
- **Model-selection optimism:** hyperparameters are selected with cross-validation on the same dataset later used for the reported cross-validated predictions. A confirmatory analysis should use nested cross-validation and, ideally, a held-out external cohort.
- **Clinical heterogeneity and confounding:** diagnosis alone does not capture medication status, symptom severity, demographics, motion, site effects or other potential confounders.
- **Feature findings are not biomarkers:** selected edges and coefficients are hypothesis-generating and need independent replication, appropriate statistical controls and clinical validation.

## Citation and data attribution

If you use or adapt this work, please cite the repository and cite/acknowledge the source dataset according to the [OpenNeuro ds002748 dataset page](https://openneuro.org/datasets/ds002748).

Please also retain the attribution and terms associated with fMRIPrep, Nilearn, the AAL3 atlas, and all other resources used by the workflow.
