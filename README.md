# 📄 README — Candidate Hiring Prediction Project

## 🔎 Overview

This project focuses on **predicting whether a candidate will be hired (Label = 1) or not hired (Label = 0)**, using a combination of demographic, professional, and engineered features. The analysis is based on static HR data — no dynamic or behavioral data was used — to enable efficient, scalable, and interpretable predictions.

---

## 📂 Recommended Reading Order

### 1️⃣ **Project Instructions**

Start by reading the files in the **Project Instructions** folder 

* `Final Project - Introduction to Machine Learning 2024.pdf`
* `Final Project - Feature Information.pdf`

These documents provide the official problem description, dataset details, and initial feature explanations.

---

### 2️⃣ **Jupyter Notebook (`notebook_44.ipynb`)**

Next, open the Jupyter notebook. It contains:

* Full data preprocessing pipeline (handling missing values, feature engineering, and outlier analysis).
* Exploratory visualizations and statistical summaries.
* Model training, hyperparameter tuning, and evaluation (including cross-validation and performance metrics).
* Final prediction pipeline and test set inference.

---

### 3️⃣ **Project Report (`Report_44.pdf`)**

Read the written report **side by side** with the notebook.
The report complements the code by providing:

* Explains the motivations and design choices behind each preprocessing and modeling step.
* Highlights insights discovered during EDA and feature analysis.
* Provides additional theoretical justification and reflections on the final model performance.

---

### ✅ **Gradeing File (`grade.xlsx`) - Final Grade: 96 **

The final grade reflects strong performance across all aspects of the project, including implementation, analysis, and reporting.

---

## ✅ Key Highlights

* **Robust preprocessing:** Custom strategies for imputation and outlier handling, including KNN and clustering-based techniques.
* **Dimensionality reduction:** PCA and feature selection approaches were evaluated and compared to mitigate high-dimensionality issues.
* **Comprehensive modeling:** Evaluated Logistic Regression, KNN, Random Forest, AdaBoost, and XGBoost (bonus), with grid search hyperparameter optimization.
* **Evaluation rigor:** Used K-Fold cross-validation and AUC analysis to ensure generalization and stability.
* **Interpretability:** Feature importance and correlation analyses included to explain model behavior.

