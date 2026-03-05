## Credit Card Fraud Detection

This project implements a machine learning model to detect fraudulent credit card transactions using a real-world dataset containing **284,807 transactions**. The dataset is highly imbalanced, with only a small number of fraudulent transactions compared to legitimate ones. To address this issue, **undersampling** was used to create a balanced dataset for model training.

The project includes data preprocessing, exploratory data analysis, splitting the dataset into training and testing sets, and training two machine learning models: **Logistic Regression** and **Random Forest**. The models were evaluated using **accuracy, precision, recall, and F1-score** to measure their performance in detecting fraud. After comparing both models, **Random Forest achieved slightly better performance with approximately 94% accuracy** on the test dataset.

## Key Features
- Data preprocessing and exploratory data analysis  
- Handling class imbalance using undersampling  
- Implementation of Logistic Regression and Random Forest models  
- Model evaluation using accuracy, precision, recall, and F1-score  
- Prediction of fraudulent vs legitimate transactions  

## Tools Used
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Google Colab  

## Dataset
The dataset used in this project is the **Credit Card Fraud Detection Dataset** available on Kaggle.

- Total Transactions: 284,807  
- Fraudulent Transactions: 492  
- Legitimate Transactions: 284,315  

Dataset Link:  
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
