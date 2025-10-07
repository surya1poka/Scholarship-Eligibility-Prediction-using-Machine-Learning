# 🎓 Scholarship Eligibility Prediction

A machine learning project to predict whether a student qualifies for a scholarship based on demographic, academic, and socio-economic data.

## 📌 Project Overview

This project aims to:
- Automate the scholarship eligibility decision process
- Identify the most influential features affecting scholarship selection
- Provide insights into education-related policy making

## 🧠 Machine Learning Pipeline

- **Data Preprocessing**
  - Categorical encoding (OneHotEncoder / LabelEncoder)
  - Handling missing values
  - Feature selection

- **Models Used & Accuracies**
  | Model                 | Accuracy   |
  |-----------------------|------------|
  | Logistic Regression   | 84.6%      |
  | Decision Tree         | 86.4%      |
  | Support Vector Machine| 83.0%      |
  | Random Forest         | 88.7% ✅    |

- **Evaluation Metrics**
  - Accuracy
  - Confusion Matrix
  - Precision, Recall, F1-Score

## 📂 Dataset Features

| Feature Name       | Description                          |
|--------------------|--------------------------------------|
| Name               | Student's name                       |
| Education          | Qualification level                  |
| Gender             | Male / Female                        |
| Community          | Reserved / Unreserved category       |
| Religion           | Religion of student                  |
| Exservice-men      | Family of ex-servicemen (Yes/No)     |
| Disability         | Disability status (Yes/No)           |
| Sports             | Sports quota (Yes/No)                |
| Annual-Percentage  | Academic score (0-100)               |
| Income             | Annual income (numeric)              |
| India              | Indian nationality (Yes/No)          |
| Outcome            | Scholarship eligibility (1 = Yes, 0 = No) |

## 📊 Results

- Best performing model: **Random Forest**
- Highest accuracy achieved: **88.7%**
- Feature Importance:
  - Annual Percentage
  - Income
  - Disability
  - Community

## 🛠 Technologies Used

- Python
- NumPy, Pandas
- Scikit-learn
- Matplotlib, Seaborn
- Jupyter Notebook



