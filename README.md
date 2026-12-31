# Prediction Analysis — Multiple Linear Regression in Python

A concise **Python data analysis and predictive modeling** notebook estimating residential property prices from a 300-row Excel dataset using **Pandas** and **Scikit-Learn**.

---

## Workflow Overview

1. **Data Ingestion (`pandas.read_excel`):** Loads `data_harga_rumah_300.xlsx` (300 property records featuring floor area and bedroom count).
2. **Train / Test Split:** Splits features and target price into 80% training and 20% evaluation sets (`train_test_split(..., test_size=0.2, random_state=42)`).
3. **Model Training:** Fits a `scikit-learn` `LinearRegression` model and inspects learned intercept & feature coefficients.
4. **Evaluation:** Measures predictive accuracy using **R² Score (`r2_score`)** and **Mean Absolute Error (`mean_absolute_error`)**.

---

## Repository Contents

```text
.
├── Regression_Prediksi_Harga_Rumah_Baru.ipynb   # End-to-end Jupyter Notebook pipeline
├── data_harga_rumah_300.xlsx                    # 300-row housing price dataset
└── README.md
```

---

## Tech Stack

- **Language:** Python 3
- **Libraries:** Pandas, Scikit-Learn, `openpyxl`, Jupyter Notebook

---

## Running Locally

```bash
git clone https://github.com/maulanahabibie012/Prediction-Analysis.git
cd Prediction-Analysis
pip install pandas scikit-learn openpyxl jupyter
jupyter notebook Regression_Prediksi_Harga_Rumah_Baru.ipynb
```

---

*Built by [Maulana Habibie](https://portofolio-maulana-habibie.vercel.app) — QA Automation & API Test Engineer.*
