# OIBSIP_DataAnalytics-task3-L2
This project focuses on detecting fraudulent financial transactions using machine learning techniques. It analyzes transaction data to identify unusual patterns and anomalies using models such as Logistic Regression and Decision Trees, helping distinguish between legitimate and fraudulent activities.
# Fraud Detection

## Objective
The objective of this project is to detect fraudulent transactions by analyzing transaction data and identifying unusual patterns using machine learning techniques. The project demonstrates how predictive models can help prevent financial fraud.

## Dataset
Dataset Link: (https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
The dataset contains transaction-related information used to identify patterns that indicate fraudulent or legitimate activities.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- VS Code

## Steps Performed
1. Collected the dataset containing financial transaction data.
2. Explored the dataset to understand its structure and features.
3. Cleaned and prepared the dataset for analysis.
4. Performed feature selection and feature engineering.
5. Implemented machine learning models such as Logistic Regression and Decision Trees.
6. Trained and evaluated the models for fraud detection.
7. Visualized patterns and anomalies in transaction data.

## Code (Example)

```python
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split

X = data.drop("fraud", axis=1)
y = data["fraud"]

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)

model = LogisticRegression()
model.fit(X_train, y_train)
Key Insights

Fraud detection relies on identifying unusual patterns in transaction data.

Machine learning models help distinguish fraudulent transactions from normal ones.

Feature engineering improves detection accuracy.

Outcome

The project demonstrates how machine learning techniques can help detect fraudulent transactions and support financial security systems.

Author

Ayesha Asna
