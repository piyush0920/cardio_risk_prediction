# Cardiovascular Risk Prediction

A binary-classification project exploring whether demographic, lifestyle, and clinical measurements can help distinguish records labelled with and without cardiovascular disease. The workflow covers data cleaning, exploratory analysis, feature engineering, threshold selection, and comparison of linear SVM and Decision Tree models.

> **Important:** This is an educational machine-learning project based on a historical dataset. It is not a medical device, diagnostic tool, or substitute for professional clinical assessment.

## Project objective

Build and compare classification models for the target variable `cardio`:

- `0` — no cardiovascular disease recorded in the dataset.
- `1` — cardiovascular disease recorded in the dataset.

The analysis pays attention to both overall classification performance and the precision/recall trade-off, since false negatives and false positives have different implications in a health-related classification task.

## Dataset

The repository contains `health_data.csv`, a dataset with approximately 70,000 original records.

| Feature | Description |
|---|---|
| `age` | Age, initially recorded in days |
| `height` | Height, initially recorded in centimetres |
| `weight` | Weight |
| `ap_hi` | Systolic blood pressure |
| `ap_lo` | Diastolic blood pressure |
| `gender` | Gender category |
| `cholesterol` | Cholesterol category |
| `gluc` | Glucose category |
| `smoke` | Smoking indicator |
| `alco` | Alcohol-consumption indicator |
| `active` | Physical-activity indicator |
| `cardio` | Binary target |

The notebook removes the `Unnamed: 0` and `id` identifier columns before modelling.

**Dataset attribution:** The repository currently does not identify the original dataset publisher or licence. Confirm and add the source citation and permitted-use terms before redistributing the data outside this repository.

## Workflow

### 1. Data cleaning

- Remove the index and unique identifier columns.
- Filter systolic and diastolic blood pressure values to the range greater than 30 and less than 300, as implemented in the notebook.
- Convert age from days to years using 365.25 days per year.
- Convert height from centimetres to metres.
- Convert categorical fields and the target to categorical data types.

### 2. Exploratory data analysis

The notebook uses univariate, bivariate, and correlation analysis to examine:

- Numerical distributions for age, height, weight, and blood pressure.
- Category frequencies for gender, cholesterol, glucose, smoking, alcohol consumption, physical activity, and the target.
- Class balance of the target variable.
- Correlations among numerical features.
- Differences in feature distributions across the target classes.

The notebook's exploratory discussion identifies age, cholesterol, blood pressure, and physical activity as useful dimensions for further investigation. These are observed dataset associations, not evidence of causality.

### 3. Feature engineering and preprocessing

- Create BMI using `weight / height²`, with height expressed in metres.
- Remove height and weight after BMI creation to reduce redundancy from features used to construct BMI.
- Combine cholesterol and glucose categories into lower/higher indicator groups, as implemented in the notebook.
- One-hot encode the categorical predictors.
- Apply MinMax scaling to age, systolic pressure, diastolic pressure, and BMI. The scaler is fitted on the training data and then applied to the test data.

### 4. Train/test split

The notebook uses a 70:30 random split with `random_state=1`.

| Partition | Records |
|---|---:|
| Training | 48,142 |
| Test | 20,633 |
| Total after cleaning | 68,775 |

### 5. Models and threshold selection

The notebook compares three candidates:

1. **Linear Support Vector Classifier (SVC):** uses probability estimates and a 0.44 decision threshold in the final comparison.
2. **Baseline Decision Tree:** evaluated with a 0.50 threshold.
3. **Tuned Decision Tree:** uses five-fold GridSearchCV with ROC-AUC scoring and a 0.50 threshold.

The tuned Decision Tree search selected:

```python
{
    "max_depth": 7,
    "max_features": None,
    "min_samples_leaf": 8,
    "min_samples_split": 2
}
```

## Test-set results

The following figures are taken from the final model comparison table saved in the notebook.

| Model | Threshold | Accuracy | Precision | Recall |
|---|---:|---:|---:|---:|
| Linear SVM | 0.44 | 72.53% | 71.81% | **72.92%** |
| Decision Tree — baseline | 0.50 | 62.81% | 62.05% | 63.27% |
| Decision Tree — tuned | 0.50 | **72.70%** | **73.60%** | 69.58% |

### Interpretation

- The tuned Decision Tree has the highest test accuracy and precision among the three final candidates.
- The Linear SVM has the highest test recall, identifying a larger share of positive-class examples at its selected threshold.
- The baseline Decision Tree shows a substantial train/test performance gap, suggesting overfitting before tuning.
- The tuned tree narrows that gap and performs similarly to the SVM on overall accuracy, but with a different precision/recall balance.

The preferred model depends on the relative cost of false negatives and false positives. These results should not be used to set a clinical threshold: the split is a single random hold-out, and further external validation and calibration would be required for any real-world health application.

## Technology stack

| Area | Tools |
|---|---|
| Programming | Python |
| Data analysis | pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine learning | scikit-learn |
| Models | Linear SVC, Decision Tree |
| Evaluation | Accuracy, precision, recall, confusion matrix, ROC analysis |
| Notebook | Jupyter |

## Repository structure

```text
.
├── CardioRisk_Prediction.ipynb
├── health_data.csv
└── README.md
```

## How to run

Clone the repository:

```bash
git clone https://github.com/piyush0920/cardio_risk_prediction.git
cd cardio_risk_prediction
```

Install the notebook dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Launch the notebook:

```bash
jupyter notebook CardioRisk_Prediction.ipynb
```

Keep `health_data.csv` in the repository root so the notebook's relative data path resolves correctly. Run the notebook cells in order.

## Limitations and responsible use

- The work uses one random 70:30 train/test split; results may vary with a different split.
- The notebook does not demonstrate external validation on a separate population or prospective data.
- The decision thresholds were selected within this project workflow and are not clinically validated.
- Model performance is moderate and should not be interpreted as individual medical risk.
- The source and licence for `health_data.csv` should be added to the repository documentation.

## Author

**Piyush Sharma**  
[GitHub](https://github.com/piyush0920) · [Portfolio](https://piyush0920.github.io/) · [LinkedIn](https://linkedin.com/in/piyush-sharma-6591171ba)
