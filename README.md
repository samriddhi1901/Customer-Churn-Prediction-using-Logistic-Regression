# Customer Churn Prediction Using Logistic Regression

## 📌 Project Overview

Customer churn is one of the major challenges faced by telecommunication companies. 
Predicting which customers are likely to leave helps businesses take proactive actions 
such as improving customer experience, offering personalized services, and reducing revenue loss.

In this project, a **Machine Learning model using Logistic Regression** is developed to 
predict whether a telecom customer will churn based on demographic information and service 
usage patterns.

---

## 🎯 Objective

The main objective of this project is to build a classification model that can predict 
customer churn accurately.

The project aims to:

- Analyze customer demographic and service-related data.
- Perform data preprocessing and feature transformation.
- Build a Logistic Regression model for churn prediction.
- Evaluate model performance using different classification metrics.
- Identify important factors influencing customer churn.

---

## 📂 Dataset

**Dataset Name:** Telco Customer Churn Dataset

**Source:** Kaggle

Dataset Link:
https://www.kaggle.com/datasets/blastchar/telco-customer-churn

### Dataset Description

The dataset contains customer information from a telecommunications company, including:

- Customer demographics
- Account information
- Internet and phone services
- Contract details
- Monthly charges
- Total charges
- Customer churn status

**Target Variable:**
- `Churn` → Indicates whether a customer has left the company.

---

## 🛠️ Technologies & Libraries Used

### Programming Language
- Python

### Libraries

| Library | Purpose |
|---------|---------|
| Pandas | Data loading and manipulation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning model development and evaluation |

---

## ⚙️ Methodology

The project follows the following machine learning workflow:

### 1. Data Loading
- Imported the Telco Customer Churn dataset using Pandas.
- Examined the dataset structure and initial records.

### 2. Data Understanding
- Identified numerical and categorical features.
- Analyzed the target variable (`Churn`).
- Checked dataset information and dimensions.

### 3. Data Preprocessing

Performed the following preprocessing steps:

- Checked for missing values.
- Converted numerical columns into appropriate data types.
- Handled missing values using suitable techniques.
- Removed irrelevant features such as customer ID.
- Encoded categorical variables into numerical format.

### 4. Train-Test Split

The dataset was divided into:

- **80% Training Data**
- **20% Testing Data**

The training data was used to train the Logistic Regression model, while testing data 
was used to evaluate performance.

### 5. Model Development

A Logistic Regression classification model was implemented to predict customer churn.

Workflow:

```
Input Features
      ↓
Data Preprocessing
      ↓
Train-Test Split
      ↓
Logistic Regression Model
      ↓
Churn Prediction
```

---

## 📊 Model Evaluation

The model performance was evaluated using:

### Accuracy Score
Measures the overall percentage of correct predictions.

### Precision
Measures how many predicted churn customers were actually churn customers.

### Recall
Measures how effectively the model identifies actual churn customers.

### F1-Score
Provides a balance between precision and recall.

### Confusion Matrix
Visualizes correct and incorrect predictions made by the model.

---

## 📈 Results

The Logistic Regression model successfully predicts customer churn based on customer 
characteristics and service usage patterns.

Evaluation metrics obtained:

| Metric | Score |
|--------|-------|
| Accuracy |0.8161  |
| Precision | 0.6792 |
| Recall | 0.5790|
| F1-Score |0.6251|

<img width="322" height="257" alt="image" src="https://github.com/user-attachments/assets/a1523386-c2b8-473a-964e-8854ae0ea4c2" />

### Observations:

- Logistic Regression provides a reliable baseline model for churn prediction.
- Customer contract type, tenure, and monthly charges have a significant impact on churn.
- The model can help companies identify high-risk customers and take retention measures.

---

## 🔍 Key Factors Influencing Customer Churn

Important factors affecting customer churn include:

- Contract type
- Customer tenure
- Monthly charges
- Internet service type
- Payment method
- Availability of additional services

Customers with shorter tenure and flexible contracts are more likely to churn.

---

## ⚠️ Limitations

Although Logistic Regression is simple and interpretable, it has some limitations:

- It assumes a linear relationship between input features and the target variable.
- It may not capture complex patterns in customer behavior.
- Advanced models like Random Forest, XGBoost, or Neural Networks may achieve better performance.

---

## ✅ Conclusion

This project demonstrates the application of Machine Learning for predicting customer churn 
in the telecom industry. Data preprocessing techniques such as handling missing values and 
encoding categorical variables improved the quality of input data. A Logistic Regression 
model was trained and evaluated using accuracy, precision, recall, F1-score, and confusion 
matrix.

The model helps identify customers who are likely to leave the service, allowing businesses 
to design effective retention strategies. However, Logistic Regression has limitations in 
handling complex nonlinear relationships between features. Future improvements can include 
using advanced machine learning algorithms and feature engineering techniques.

---

## 👩‍💻 Author

**Samriddhi Shrivastava**

Integrated M.Tech - Data Science

---

## 📁 Project Structure

```
Customer-Churn-Prediction/
│
├── Assignment-2.ipynb      # Jupyter Notebook containing implementation
├── README.md               # Project documentation
│
└── Dataset (Not included)
```

> Note: The dataset is not uploaded to GitHub due to licensing restrictions. 
> The Kaggle dataset link is provided above.
