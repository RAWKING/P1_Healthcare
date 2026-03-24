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


## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| `pandas` | Data loading, cleaning, manipulation |
| `numpy` | Numerical operations |
| `scikit-learn` | ML models, encoding, train-test split, metrics |
| `matplotlib` | Visualizations |
| `seaborn` | Heatmaps and statistical plots |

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

*Built as part of a healthcare data analytics learning project.*
