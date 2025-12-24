# Loan Approval Prediction using Machine Learning

## 📌 Project Overview
This project builds a **machine learning classification system** to predict whether a loan application will be **approved or rejected** based on applicant financial and personal details.


This is formulated as a **binary classification problem**.

---

## 🗂 Dataset
- **Source:** Kaggle – Loan Approval Prediction Dataset  
- **Target variable:** `loan_status`  
  - `1` → Rejected  
  - `0` → Approved 

### Features include:
- Number of dependents  
- Education level  
- Self employment status  
- Annual income  
- Loan amount  
- Loan term  
- CIBIL score  
- Asset values (bank, residential, commercial, luxury)

---

## 🧠 Machine Learning Pipeline

### 1. Data Exploration
- Dataset inspection
- Data types and missing values analysis

### 2. Data Preprocessing
- Missing value handling  
  - Categorical → mode  
  - Numerical → median  
- Encoding categorical features using **Label Encoding**
- Feature scaling using **StandardScaler**

### 3. Model Training
The following models were trained and compared:
- Logistic Regression (baseline)
- Random Forest Classifier

### 4. Model Evaluation
Models were evaluated using:
- Accuracy
- Confusion Matrix
- Precision, Recall, F1-score

### 5. Explainability
- Feature importance extracted from Random Forest
- Helps understand **which factors influence loan approval**

## 🛠 Tech Stack
- Python
- Google Colab
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

---

## 📊 Results
- Random Forest performed better than Logistic Regression
- Credit score, income, and asset values were among the most influential features
- The model generalizes well on unseen test data

