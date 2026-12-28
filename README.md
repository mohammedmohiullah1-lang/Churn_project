# 📊 Customer Churn Prediction – End-to-End Machine Learning Project

## 📌 Project Overview

Customer Churn Prediction is an end-to-end Machine Learning project that predicts whether a telecom customer is likely to leave the company.

The goal is to identify customers at high risk of churn so businesses can take proactive steps to improve customer retention and reduce revenue loss.

This project covers the complete ML lifecycle, from data preprocessing and exploratory data analysis to model training, evaluation, and deployment using Streamlit.

## 🎯 Objectives

- Analyze customer behavior and churn patterns.
- Perform data cleaning and preprocessing.
- Build a leakage-free Machine Learning pipeline.
- Compare multiple classification algorithms.
- Optimize model performance using hyperparameter tuning.
- Evaluate predictions using appropriate classification metrics.
- Deploy the trained model as an interactive web application.

## 📂 Dataset

**IBM Telco Customer Churn Dataset**

- 7,043 customer records.
- 21 columns containing customer information.
- Target variable: `Churn` (Yes/No).

The dataset includes customer demographics, tenure, contract details, services, payment methods, and billing information.

## 🛠️ Technologies Used

- Python
- Pandas & NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Streamlit
- Google Colab

## 🤖 Machine Learning Models

The following classification algorithms are compared:

1. Logistic Regression
2. Random Forest Classifier
3. Gradient Boosting Classifier

**Model Optimization:**
- 5-Fold Stratified Cross-Validation
- GridSearchCV for hyperparameter tuning
- F1-score-based decision threshold selection

Logistic Regression is selected for tuning based on the notebook's model comparison workflow.

## 🔍 Project Workflow

1. Data Loading and Understanding
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Train-Test Split
5. Feature Engineering and Encoding
6. Machine Learning Model Comparison
7. Hyperparameter Tuning
8. Decision Threshold Optimization
9. Model Evaluation
10. Model Interpretation
11. Model Saving using Joblib
12. Streamlit Web App Development
13. Deployment using Streamlit Community Cloud

## 📈 Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Confusion Matrix

Special attention is given to Recall and F1-score because identifying customers who are likely to leave is important for business retention strategies.

## 🚀 Run the Project Locally

**1. Clone the repository**

```bash
git clone https://github.com/your-username/your-repository.git
```

**2. Navigate to the project folder**

```bash
cd your-repository
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the Streamlit application**

```bash
streamlit run app.py
```

Open the local URL provided by Streamlit in your browser.

**Note:** Run the Jupyter Notebook first to generate the trained model file (`churn_model.joblib`), `app.py`, and `requirements.txt`.

## 🌐 Deployment

The application can be deployed using **Streamlit Community Cloud** by connecting the GitHub repository.

## 💡 Key Learning Outcomes

- Understanding the complete Machine Learning lifecycle.
- Handling missing values and categorical features.
- Preventing data leakage using Scikit-learn Pipelines.
- Comparing and optimizing classification models.
- Understanding classification evaluation metrics.
- Deploying Machine Learning models as interactive web applications.

## 👨‍💻 Author

**Your Name**

Feel free to explore, fork, and contribute to this project!

---

⭐ If you find this project useful, consider giving this repository a star!
