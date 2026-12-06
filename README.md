# 🏠 Real Estate Data Wrangling, Imputation & Dimensionality Reduction (Melbourne Housing Market)

End-to-end exploratory analysis and data curation pipeline applied to real-world property sales data, developed during the **Postgraduate Diploma in Data Science, Machine Learning, and Applications (FAMAF - National University of Córdoba)**.

## 🎯 Business & Analytical Objective
Real-world real estate datasets suffer from heavy missingness, structural outliers, and high-cardinality categorical attributes. The goal of this project is to transform raw housing market records from Melbourne, Australia into a clean, statistically consistent, and ML-ready feature matrix without losing domain interpretability.

## 📊 Dataset Overview
* **Source:** Melbourne Housing Snapshot (`melb_data.csv` — Kaggle / Domain.com.au property sales).
* **Scope:** Property transactions across Melbourne suburbs including structural features (`Rooms`, `Bedroom2`, `Bathroom`, `Car`, `Landsize`, `BuildingArea`, `YearBuilt`), geospatial coordinates (`Lattitude`, `Longtitude`, `Distance`, `Regionname`, `CouncilArea`), and sale price (`Price`).

## 🔍 Data Curation & Preprocessing Pipeline
1. **Exploratory Data Analysis & Outlier Filtering:**
   * Audited price distributions across regions and property types (`h` house, `u` unit, `t` townhouse).
   * Detected and handled extreme structural anomalies (e.g., zero-area lots, unrealistic building sizes, and skewed price tails).
2. **Missing-Value Diagnostics & Imputation:**
   * Evaluated missingness mechanisms (`MCAR` / `MAR`) across key predictors (`BuildingArea`, `YearBuilt`, `Car`, `CouncilArea`).
   * Applied domain-aware and statistical imputation strategies (group-based median/mode imputation and multivariate iterative imputation) while preserving underlying distributions.
3. **Feature Encoding & Scaling:**
   * Transformed high-cardinality location features and property categories using One-Hot / Frequency encoding and standardized continuous predictors (`StandardScaler` / `RobustScaler`).
4. **Dimensionality Reduction (`PCA`):**
   * Applied Principal Component Analysis to capture maximum variance across correlated structural and geospatial variables and evaluate compact representations for downstream pricing models.

## 🛠️ Tech Stack
* **Language:** Python
* **Data Manipulation & Preprocessing:** Pandas, NumPy, Scikit-learn (`SimpleImputer`, `IterativeImputer`, `OneHotEncoder`, `StandardScaler`, `PCA`)
* **Visualization:** Matplotlib, Seaborn, Missingno

## 🚀 Repository Structure
* `notebooks/` — Clean, reproducible Jupyter Notebooks (`01_EDA_and_Outliers.ipynb`, `02_Imputation_Encoding_PCA.ipynb`).
* `images/` — Key visual diagnostics (missingness matrix, regional price distributions, PCA explained variance).
* `requirements.txt` — Python environment dependencies.
