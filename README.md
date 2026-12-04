# EECS 6320 — Skin Classification Fairness Project

York University | Fairness and Bias in Artificial Intelligence

## Project Overview

This project investigates fairness in AI-based skin-condition classification using the cleaned Fitzpatrick17k-C dataset.

We aim to establish a baseline classifier, evaluate its performance across Fitzpatrick skin-type groups, and investigate whether fairness interventions improve subgroup performance.

### Planned Methods
- Baseline: ResNet-18
- Debiasing method 1: Group DRO
- Debiasing method 2: FairTune

## Current Project Status

The 114-class ResNet-18 baseline has been trained and evaluated.

| Metric | Baseline Result |
|---|---|
| Dataset records | 11,394 |
| Training images | 7,975 |
| Validation images | 1,139 |
| Testing images | 2,280 |
| Prediction classes | 114 |
| Test accuracy | 33.51% |
| Test macro-F1 | 0.2769 |
| Training epochs | 5 |
| Selected checkpoint | Epoch 4 |

### Important: Pending Lecturer Decision

Two classification approaches have been explored:

1. **114 classes:** Individual skin-condition diagnoses.
2. **3 classes:** Benign, malignant and non-neoplastic conditions.

The group must confirm which task to use before comparing the baseline with Group DRO and FairTune.

Results from different classification tasks are not directly comparable.

## Repository Structure

- `notebooks/` — Baseline and debiasing notebooks.
- `docs/` — Baseline report and reproducibility guide.
- `README.md` — Project overview and instructions.
- `.gitignore` — Excludes large data, model files and local secrets.

## Dataset

The project uses cleaned Fitzpatrick17k-C data.

Dataset files and trained checkpoints are stored in the group's authorized shared Google Drive folder, not in GitHub.
[Shared Google Drive](https://drive.google.com/drive/folders/1OesLLCKN0pk2ud0UNqRINMFTxkVkd6VR?usp=share_link)

Expected folders in Google Drive:

- `data/` — Cleaned metadata, image archive and mapping.
- `models/` — Saved trained models.
- `results/` — Predictions, metrics and figures.

## Baseline Configuration

- Model: ImageNet-pretrained ResNet-18
- Output layer: 114 classes
- Input size: 224 x 224 RGB
- Normalization: ImageNet mean and standard deviation
- Optimizer: Adam
- Learning rate: 0.0001
- Loss function: CrossEntropyLoss
- Batch size: 16
- Epochs: 5
- Checkpoint selection: Minimum validation loss

## Fairness Evaluation

Skin-type groups:

- Light: Fitzpatrick I-II
- Medium: Fitzpatrick III-IV
- Dark: Fitzpatrick V-VI
- Unknown: Excluded from known-group comparisons

Metrics include:

- Overall accuracy
- Overall macro-F1
- Subgroup accuracy and macro-F1
- Diagnosis-specific true positive rate (TPR)

The baseline includes an exploratory TPR analysis for 11 diagnoses with at least five test cases in each known skin-type group.

Fitzpatrick skin type is not equivalent to race.

## Reproducing the Baseline

1. Open the baseline notebook in `notebooks/`.
2. Access the dataset through the authorized shared Google Drive.
3. Follow the notebook's data-loading and preprocessing steps.
4. Restore the saved baseline checkpoint for evaluation.
5. Use the same dataset partitions and class-ID mapping.
6. Compare the resulting metrics against the baseline report.

The full experimental protocol is available in the team reproducibility guide inside `docs/`.

## Collaboration Workflow

- Keep `main` for reviewed and agreed-upon changes.
- Create a separate branch for each new task.
- Submit changes through pull requests.
- Review changes before merging.
- Never commit datasets, model checkpoints, passwords or API keys.

## Project Limitations

The current baseline shows substantial overfitting. Skin-type groups also have unequal sample sizes and diagnosis coverage.

Observed performance disparities should not be interpreted as definitive evidence of causal discrimination.

## Next Steps

- Confirm the 3-class versus 114-class decision.
- Agree on common model initialization and evaluation settings.
- Implement Group DRO and FairTune.
- Evaluate both interventions on the same test images.
- Compare predictive accuracy, fairness and trade-offs.

