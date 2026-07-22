# 📊 Customer Churn Prediction using Machine Learning

A Machine Learning project that predicts whether a telecom customer is likely to **churn (leave the service)** based on customer demographics, subscription details, and billing information.

This project follows a complete end-to-end Machine Learning workflow, including data preprocessing, exploratory data analysis, handling class imbalance, model training, evaluation, and building a prediction system.

---

## 📌 Project Overview

Customer churn is one of the biggest challenges for subscription-based businesses such as telecom companies.

The objective of this project is to build a classification model that predicts whether a customer will churn, enabling businesses to identify high-risk customers and improve customer retention strategies.

---

## 🎯 Problem Statement

Given customer information such as:

- Gender
- Senior Citizen
- Partner
- Dependents
- Internet Service
- Contract Type
- Payment Method
- Monthly Charges
- Total Charges
- Tenure

predict whether the customer will:

- **Churn**
- **Not Churn**

---

# 📂 Dataset

Dataset used:

**IBM Telco Customer Churn Dataset**

Dataset contains:

- 7043 customer records
- 21 columns
- Target column:
  - Churn

---

# 🛠 Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost
- Imbalanced-Learn (SMOTE)
- Pickle
- Jupyter Notebook / Google Colab

---

# 📈 Exploratory Data Analysis (EDA)

Performed Exploratory Data Analysis to understand the dataset before training.

Visualizations used:

- Histogram
- Boxplot
- Countplot
- Correlation Heatmap

EDA helped understand:

- Numerical feature distributions
- Categorical feature distributions
- Outliers
- Correlation between numerical features
- Class imbalance

---

# ⚙️ Data Preprocessing

The preprocessing pipeline includes:

- Removing unnecessary columns (`customerID`)
- Converting data types
- Handling missing values
- Label Encoding categorical columns
- Splitting Features and Target
- Train-Test Split
- Handling class imbalance using SMOTE

---

# 🤖 Machine Learning Models

Three models were trained using their default parameters.

- Decision Tree Classifier
- Random Forest Classifier
- XGBoost Classifier

---

# 🔍 Model Selection

The three models were compared using **5-Fold Cross Validation**.

Cross-validation was used instead of relying on a single train-test accuracy to obtain a more reliable estimate of model performance.

Based on the comparison,

**Random Forest Classifier** was selected as the final model.

---

# 📊 Model Evaluation

The selected Random Forest model was evaluated on the test dataset using:

- Accuracy Score
- Confusion Matrix
- Classification Report

The project also discusses why accuracy alone can be misleading for imbalanced datasets and why precision and recall should also be considered. 

---

# 💾 Saving the Model

The trained Random Forest model was saved using Pickle.

Saved files:

```
customer_churn_model.pkl
encoders.pkl
```

The label encoders are also saved so that new customer data can be encoded exactly the same way during prediction.

---

# 🔮 Prediction System

A prediction system was built that:

- Loads the saved model
- Loads the saved label encoders
- Accepts new customer information
- Encodes categorical values
- Predicts whether the customer will churn
- Displays prediction probabilities

---

# 📁 Project Structure

```
Customer-Churn-Prediction/

│── Customer_Churn_Prediction.ipynb
│── WA_Fn-UseC_-Telco-Customer-Churn.csv
│── customer_churn_model.pkl
│── encoders.pkl
│── README.md
```

---

# 🚀 Workflow

```
Dataset
    │
    ▼
Import Libraries
    │
    ▼
Load Dataset
    │
    ▼
Data Cleaning
    │
    ▼
Exploratory Data Analysis
    │
    ▼
Label Encoding
    │
    ▼
Train-Test Split
    │
    ▼
SMOTE
    │
    ▼
Train Multiple Models
    │
    ▼
5-Fold Cross Validation
    │
    ▼
Select Best Model
    │
    ▼
Model Evaluation
    │
    ▼
Save Model & Encoders
    │
    ▼
Build Prediction System
```

---

# 📚 Python Libraries Used

```python
numpy
pandas
matplotlib
seaborn
sklearn
xgboost
imblearn
pickle
```

---

# 📖 Concepts Covered

- Exploratory Data Analysis (EDA)
- Label Encoding
- Correlation Analysis
- Feature Engineering
- Train-Test Split
- Class Imbalance
- SMOTE
- Decision Tree
- Random Forest
- XGBoost
- Cross Validation
- Model Evaluation
- Pickle Serialization
- Customer Churn Prediction

---

# 🙏 Acknowledgements

- IBM Telco Customer Churn Dataset
- Scikit-Learn Documentation
- XGBoost Documentation

This project was implemented by following Siddhardhan's Machine Learning project walkthrough and reproducing the complete pipeline while understanding each stage of the workflow.

---

⭐ If you found this project helpful, consider giving it a star.
