# Evaluating-IBD-Flares-Predictors

# IBD flare prediction – group-lasso models (R)

R notebook developing five group-lasso logistic regression models to predict flare vs no flare in IBD (Crohn's disease and ulcerative colitis). Model 3 (baseline + psychosocial + lifestyle) is the model documented for external use.

## Models
| Model | Predictors |
|---|---|
| 1 | Baseline clinical (12) + ustekinumab |
| 2 | Model 1 + psychosocial (stress, depression, anxiety, fatigue) |
| 3 | Model 2 + lifestyle (current smoker, life events, very active exercise) |
| 4 | Psychosocial only |
| 5 | Lifestyle only |

## Method
- Group-lasso logistic regression (`gglasso`, logit loss); λ from a 30-value sequence, chosen by 5-fold cross-validation (`lambda.min`).
- 70/30 train/test split (seed 123): 251 training, 108 test. Rows with missing values are dropped by `model.matrix` (complete case, 359 of 429).
- Test metrics: AUC, sensitivity, specificity, PPV, NPV at the Youden-optimal threshold (`pROC`).
- **Outcome coding:** flare = −1, no flare = +1. The model output 1 / (1 + exp(−linear predictor)) is **P(no flare)**; P(flare) = 1 − that.

## Input data (not included)
The notebook reads three Excel files (paths set for Kaggle, `/kaggle/input/database/`; edit to run locally):
1. `data.xlsx` – baseline, psychosocial and outcome variables
2. `PRIQ_Masterfile_Medication_MUMCZDL_0812proj.xlsx` – medication
3. `Physical Exercise.xlsx` – physical exercise score

No patient data are shared. 

## Run
Run top to bottom. Packages: `tidyverse`, `readxl`, `labelled`, `knitr`, `gglasso`, `pROC`, `gridExtra`, `reshape2`.

## Permitted use
Shared for transparency and technical review of the model specification. Reuse or redistribution requires written permission from the corresponding author/institution

