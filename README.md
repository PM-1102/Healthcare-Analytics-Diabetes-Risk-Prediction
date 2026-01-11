# 🏥 Healthcare Analytics: Diabetes Risk Prediction

An end-to-end healthcare data analytics and machine learning project focused on analyzing diabetes risk using patient health indicators and building a predictive model to support early risk identification.

---

## 📌 Project Overview

This project demonstrates a complete analytics workflow:
- Data cleaning and preprocessing
- Exploratory data analysis
- Interactive dashboard development
- Machine learning model building
- Model interpretability and evaluation

The goal is to identify patterns related to diabetes risk and predict patient outcomes using clinically relevant features.

---

## 🧰 Tools & Technologies

- **Python** (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)
- **Power BI** (Dashboarding & DAX)
- **SQL** (Analytical queries)
- **Google Colab / Jupyter Notebook**

---

## 📊 Dataset

- Source: PIMA Indians Diabetes Dataset (Kaggle)
- Records: Patient health data including glucose, BMI, blood pressure, age, and genetic indicators
- Target Variable: `Outcome` (0 = Non-Diabetic, 1 = Diabetic)

---

## 🧹 Data Cleaning

- Handled missing and invalid values
- Treated domain-invalid zero values
- Used median imputation for robustness
- Created derived features (Age Group, BMI Category)

Notebook: `01_data_cleaning.ipynb`

---

## 📈 Exploratory Data Analysis & Dashboard

An interactive **Power BI dashboard** was created to analyze:
- Patient distribution
- Diabetes prevalence
- Risk analysis by age, BMI, blood pressure, and glucose
- High-risk patient segmentation

Dashboard file: `power_bi/Diabetes_Healthcare_Dashboard.pbix`

---

## 🤖 Machine Learning

### Models Used
- Logistic Regression (primary, interpretable)
- Decision Tree (rule-based explainability)

### Features
- Glucose
- BMI
- Blood Pressure
- Age
- Skin Thickness
- Diabetes Pedigree Function

### Evaluation
- Accuracy
- Precision
- Recall
- Confusion Matrix

Notebook: `03_ml_modeling.ipynb`

---

## 🔍 Feature Importance

Feature importance analysis highlighted:
- Glucose and BMI as the strongest predictors
- Age and genetic risk as supporting factors

This aligns with clinical understanding and dashboard insights.

---

## 📁 Repository Structure

