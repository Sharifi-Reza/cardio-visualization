# Cardiovascular Health Data: Cleaning and Exploration

A notebook that cleans a cardiovascular health dataset of 2,000 patient records, explores it with static and interactive charts, and checks which measurements say the most about heart disease.

The cleaned data feeds the second part of the project, [cardio-detector](https://github.com/Sharifi-Reza/cardio-detector), which trains regression and classification models on it.

## Main findings

- **Blood pressure carries the most information.** Systolic pressure has the highest mutual information with the diagnosis. The next four features are also blood pressure measures: mean arterial pressure, the blood pressure category, diastolic pressure and pulse pressure.
- **The groups differ in systolic pressure.** Patients with cardiovascular disease average 134 mmHg, against 119 mmHg for the others.
- **Cholesterol, age and BMI come next.** Smoking, alcohol and physical activity carry very little information in this dataset.
- **The classes are nearly balanced.** 48.6% of the patients have cardiovascular disease.

## The data

Each record has 18 columns:

| Group | Columns |
| --- | --- |
| Body | `age`, `gender`, `height` (cm), `weight` (kg), `bmi` |
| Blood pressure | `ap_hi` (systolic), `ap_lo` (diastolic), `bp` (category 0 to 2) |
| Blood tests | `cholesterol_1` to `cholesterol_3`, `gluc_1` to `gluc_3` (one column per level) |
| Lifestyle | `smoke`, `alco`, `active` |
| Diagnosis | `cardio` (1 = cardiovascular disease) |

## What the notebook does

1. **Cleaning.** Removes 5 duplicate rows. Blood pressure values that are physically impossible, or where the diastolic value is not below the systolic one, are marked as missing.
2. **Missing values.** Rows with a missing category are dropped, which leaves 1,945 patients. Missing measurements such as height or blood pressure are filled in from the 5 most similar patients (KNN imputation).
3. **Charts.** Disease prevalence, BMI by gender, smoking and alcohol use, systolic pressure by diagnosis, and an interactive bubble chart of age, blood pressure and BMI.
4. **New features.** Adds pulse pressure (`ap_hi - ap_lo`) and mean arterial pressure (`ap_lo + pulse pressure / 3`).
5. **Feature analysis.** Ranks the features by mutual information and projects the data to two dimensions with PCA.

## Run it

```bash
pip install notebook pandas numpy matplotlib seaborn plotly scikit-learn
jupyter notebook 1.ipynb
```

The notebook writes two files, `cardio_imputed_unscaled_hw2.csv` and `cardio_cleaned_hw1.csv`. Both are already included in cardio-detector. GitHub does not display the interactive bubble chart, so run the notebook to see it.

## Files

| File | Contents |
| --- | --- |
| `1.ipynb` | The full analysis with charts and comments |
| `cardio_pred_ds.csv` | The raw dataset |

## Limitations

- The results show associations in one dataset of 2,000 records. They do not show causes and are not medical advice.
- Mutual information scores each feature separately, and the blood pressure features overlap heavily.

## Context

Course project for Applied Data Science (2026) at Sharif University of Technology.

**Author:** Mohammadreza Sharifi · [github.com/Sharifi-Reza](https://github.com/Sharifi-Reza)
