# 🏥 Healthcare Readmission Prediction
> Predicting 30-day hospital readmissions for diabetes patients using machine learning

![Python](https://img.shields.io/badge/Python-3.x-blue) 
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange) 
![pandas](https://img.shields.io/badge/pandas-Data-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📌 Project Overview

This end-to-end healthcare analytics project analyzes **101,766 hospital admission records** from the [UCI Diabetes 130-US Hospitals dataset (1999–2008)](https://archive.ics.uci.edu/ml/datasets/diabetes+130-us+hospitals+for+years+1999-2008) to predict whether a diabetes patient will be readmitted within **30 days** of discharge.

Early identification of high-risk patients enables hospitals to prioritize interventions, reduce costs, and improve patient outcomes.

---

## 🎯 Key Results

| Metric | Score |
|--------|-------|
| Best Model | Random Forest |
| Test Accuracy | 75.54% |
| Recall | 38.09% |
| ROC AUC | 0.6529 |
| Projected Net Savings | $4.64M |

- **11.16%** overall 30-day readmission rate across 101,766 records
- **`number_inpatient`** identified as the #1 predictor of readmission
- **4 risk tiers** created: Low (4.9%) → Very High (41.5% readmission rate)

---

## 🗂️ Project Structure

```
healthcare-readmission-prediction/
│
├── diabetic_data.csv                  # Raw dataset (download separately)
├── diabetic_data_cleaned.csv          # Preprocessed dataset
├── Capstone3_Healthcare_Analytics.ipynb  # Main analysis notebook
├── EXECUTIVE_SUMMARY.txt              # Full results summary
├── README.md                          # This file
│
└── visualizations/
    ├── 01_target_distribution.png
    ├── 02_numeric_distributions.png
    ├── 03_categorical_distributions.png
    ├── 04_numeric_vs_readmission.png
    ├── 05_categorical_vs_readmission.png
    ├── 06_correlation_matrix.png
    ├── 07_model_comparison.png
    ├── 08_confusion_matrices.png
    ├── 09_feature_importance.png
    ├── 10_probability_distribution.png
    ├── 11_risk_stratification.png
    └── 12_FINAL_DASHBOARD.png
```

---

## 🔄 Pipeline

```
Raw Data (101,766 rows)
    ↓
Data Quality Assessment     ← missing values, ? placeholders, duplicates
    ↓
Data Cleaning               ← drop bad columns, fillna, binary target
    ↓
Feature Engineering         ← ICD-9 grouping, age → numeric, label encoding
    ↓
Exploratory Data Analysis   ← univariate, bivariate, correlation matrix
    ↓
Model Training              ← Logistic Regression vs Random Forest
    ↓
Evaluation                  ← confusion matrix, precision/recall/F1, ROC AUC
    ↓
Risk Stratification         ← Low / Medium / High / Very High risk tiers
```

---

## 📊 Key Findings

### Top Risk Factors
1. **Prior inpatient admissions** — strongest single predictor
2. **Emergency department visits** — higher visits correlate with readmission
3. **Diagnosis category** — Circulatory and Respiratory conditions show elevated risk
4. **Age** — Patients aged 70+ have significantly higher readmission rates

### Confusion Matrix (Random Forest on test set)
```
                  Predicted: 0    Predicted: 1
Actual: 0    →   14,510 (TN)      3,573 (FP)
Actual: 1    →    1,406 (FN)        865 (TP)
```

### Patient Risk Stratification
| Risk Tier | Patients | Readmission Rate |
|-----------|----------|-----------------|
| Low Risk | 3,070 | 4.9% |
| Medium Risk | 12,846 | 9.8% |
| High Risk | 4,173 | 18.1% |
| Very High Risk | 265 | 41.5% |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| `pandas` | Data loading, cleaning, manipulation |
| `numpy` | Numerical operations |
| `scikit-learn` | ML models, encoding, train-test split, metrics |
| `matplotlib` | Visualizations |
| `seaborn` | Heatmaps and statistical plots |

---

## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/healthcare-readmission-prediction.git
cd healthcare-readmission-prediction
```

### 2. Install dependencies
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### 3. Download the dataset
- Visit: [UCI Repository](https://archive.ics.uci.edu/ml/datasets/diabetes+130-us+hospitals+for+years+1999-2008)
- Download `dataset_diabetes.zip` → extract → place `diabetic_data.csv` in the project folder

### 4. Run the notebook
```bash
jupyter notebook Capstone3_Healthcare_Analytics.ipynb
```

---

## 📋 Dataset Details

- **Source:** UCI Machine Learning Repository
- **Records:** 101,766 hospital admissions
- **Period:** 1999–2008, 130 US hospitals
- **Features:** 50 columns (demographics, diagnoses, medications, procedures)
- **Target:** `readmitted` → converted to binary (`<30 days` = 1, else = 0)

---

## ⚠️ Limitations

- Data is from 1999–2008; clinical practices have evolved since then
- `weight` column dropped due to 97% missing values
- Socioeconomic factors not included in the model
- External validation required before any clinical deployment

---

## 📄 License

This project uses publicly available data from the UCI ML Repository for educational purposes.

---

## 🙋 Author

**[Your Name]**  
[LinkedIn](https://linkedin.com/in/your-profile) | [GitHub](https://github.com/your-username)

*Built as part of a healthcare data analytics learning project.*
