# Customer Churn Prediction Dashboard

A Machine Learning and Power BI project that predicts customer churn and provides interactive business insights through a professional dashboard. The project helps identify customers at risk of leaving, analyze churn patterns, and support data-driven customer retention strategies.

---

## Project Overview

Customer churn is one of the biggest challenges faced by subscription-based businesses. This project uses Machine Learning models to predict whether a customer is likely to churn and visualizes key business insights using Power BI.

The dashboard enables stakeholders to:

- Identify high-risk customers
- Understand key churn drivers
- Compare machine learning model performance
- Analyze customer behavior and revenue impact
- Evaluate different probability thresholds for churn prediction

---

## Dashboard Preview

![Customer Churn Dashboard](Screenshots/dashboard.png)

---

## Dataset

**IBM Telco Customer Churn Dataset**

The dataset contains customer demographic information, subscription details, billing information, internet services, payment methods, and churn status.

---

## Technologies Used

### Machine Learning
- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- XGBoost

### Data Visualization
- Microsoft Power BI
- DAX
- Power Query

---

## Project Structure

```
Customer-Churn-Prediction/
│
├── Dashboard/
│   └── Customer_Churn_Dashboard.pbix
│
├── Data/
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   ├── model_comparison.xlsx
│   ├── prediction_random_forest.xlsx
│   ├── prediction_xgboost.xlsx
│   ├── prediction_ann.xlsx
│   └── feature_importance.xlsx
│
├── Notebook/
│   └── Customer_Churn_Prediction.ipynb
│
├── Screenshots/
│   └── dashboard.png
│
├── README.md
└── .gitignore
```

---

## Machine Learning Models

The following models were implemented and evaluated:

- Random Forest
- XGBoost
- Artificial Neural Network (ANN)

Model evaluation metrics include:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

---

## Dashboard Features

### KPI Cards

- Total Customers
- Active Customers
- Churned Customers
- Churn Rate
- Total Revenue
- Lost Revenue
- High Risk Customers

### Customer Analysis

- Churn by Contract Length
- Churn by Internet Service
- Churn by Gender
- Churn by Senior Citizen
- Customer Risk Summary

### Customer Behavior Analysis

- Phone Service vs Churn Rate
- Number of Services vs Churn Rate
- Paperless Billing vs Churn Rate

### Model Insights

- Model Performance Comparison
- Confusion Matrix
- Feature Importance
- Threshold Analysis

### Customer Risk Table

Displays customers with:

- Customer ID
- Churn Probability
- Risk Level

---

## Risk Segmentation

Customers are classified into three categories based on predicted churn probability:

| Risk Level | Probability |
|------------|------------|
| High Risk | ≥ 0.80 |
| Medium Risk | 0.50 – 0.79 |
| Low Risk | < 0.50 |

---

## Model Performance

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|------|---------:|----------:|-------:|---:|--------:|
| Random Forest | 80.1% | 66.1% | 51.6% | 58.0% | 0.84 |
| XGBoost | 79.8% | 67.6% | 45.7% | 54.5% | 0.84 |
| ANN | 79.5% | 64.1% | 51.6% | 57.2% | 0.83 |

---

## Key Insights

- Month-to-month contracts have the highest churn rate.
- Customers with shorter tenure are more likely to churn.
- Paperless billing customers exhibit higher churn.
- Contract type and monthly charges are among the most influential features.
- Threshold analysis helps balance precision and recall for business needs.

---

## Future Improvements

- Hyperparameter optimization using Optuna
- Explainability using SHAP values
- Real-time churn prediction using Streamlit
- Automated model retraining pipeline
- Power BI deployment to Power BI Service

---

## Author

**Ketan Saini**

B.Tech – Data Science

GitHub: https://github.com/your-github-username

LinkedIn: https://linkedin.com/in/your-linkedin-profile

---

## License

This project is intended for educational and portfolio purposes.