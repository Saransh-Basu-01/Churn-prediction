# 📉 Customer Churn Prediction

A comprehensive Machine Learning project to predict customer churn using various classification algorithms. This project was originally developed as a **Kaggle Notebook** and focuses on understanding the key drivers behind customer attrition and building predictive models to identify at-risk customers.

---

## 🎯 Problem Statement

Customer churn — when customers stop doing business with a company — is a critical metric for any subscription-based business. Predicting churn allows companies to take proactive retention measures, saving significant revenue. This project aims to:

- Analyze customer data to identify patterns and factors contributing to churn
- Build and evaluate Machine Learning models to accurately predict which customers are likely to churn
- Provide actionable insights for business decision-making

---

## 📂 Project Structure

```
Churn-prediction/
│
├── customer-churn.ipynb   # Main Jupyter Notebook with full analysis & modeling
└── README.md              # Project documentation
```

---

## 🔍 Workflow

### 1. Exploratory Data Analysis (EDA)
- Analyzed the distribution of features (tenure, monthly charges, contract type, etc.)
- Visualized correlations and relationships between features and churn
- Identified key churn indicators through statistical analysis and plots

### 2. Data Preprocessing
- Handled missing values and data type conversions
- Encoded categorical variables using Label Encoding / One-Hot Encoding
- Performed feature scaling and normalization
- Addressed class imbalance (if applicable) using techniques like SMOTE or class weighting

### 3. Model Building & Evaluation
Built and compared multiple classification models:

| Model | Description |
|-------|-------------|
| **Logistic Regression** | Baseline linear classifier |
| **Decision Tree** | Interpretable tree-based model |
| **Random Forest** | Ensemble of decision trees for improved accuracy |
| **XGBoost** | Gradient boosting for high-performance classification |

### 4. Model Evaluation Metrics
- **Accuracy** — Overall correctness of predictions
- **Precision** — Proportion of true positives among predicted positives
- **Recall** — Ability to capture actual churn cases
- **F1-Score** — Harmonic mean of precision and recall
- **AUC-ROC Curve** — Model's ability to distinguish between classes

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Libraries:**
  - `pandas` — Data manipulation and analysis
  - `numpy` — Numerical computing
  - `matplotlib` & `seaborn` — Data visualization
  - `scikit-learn` — Machine Learning models and evaluation
  - `xgboost` — Gradient Boosting framework
- **Platform:** Kaggle Notebooks / Jupyter Notebook

---

## 🚀 Getting Started

### Prerequisites
Make sure you have Python 3.7+ installed along with the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```

### Run the Notebook
```bash
git clone https://github.com/Saransh-Basu-01/Churn-prediction.git
cd Churn-prediction
jupyter notebook customer-churn.ipynb
```

---

## 📊 Key Insights

- **Contract type** is one of the strongest predictors — month-to-month customers churn significantly more
- **Tenure** has an inverse relationship with churn — newer customers are more likely to leave
- **Monthly charges** — higher charges correlate with higher churn rates
- Customers without **tech support** or **online security** are more prone to churn

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to open an issue or submit a pull request.

---

## 📬 Contact

**Saransha Basu**
- GitHub: [@Saransh-Basu-01](https://github.com/Saransh-Basu-01)

---

## ⭐ Show Your Support

If you found this project helpful, please give it a ⭐ on GitHub!

---

> *This project was originally developed on [Kaggle](https://www.kaggle.com/) and pushed to GitHub for portfolio and collaboration purposes.*
