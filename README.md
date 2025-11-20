This repository contains my hands-on project where I build a machine learning model to predict customer churn. Churn is when a customer stops doing business with a company, and predicting it is a classic and super valuable business problem.

I built this as a learning exercise to solidify my understanding of a complete ML pipeline, from data cleaning to model evaluation.

## What's Inside?

This project walks through the following steps:

1.  **Data Loading & Exploration:** We start by understanding our dataset from a telecom company.
2.  **Data Preprocessing & Cleaning:** This is where the real work begins! We handled missing values, encoded categorical variables (like 'gender', 'InternetService'), and scaled numerical features. This step is crucial for getting good model performance.
3.  **Model Building:** I implemented and trained a **Logistic Regression** model. It's a great, interpretable starting point for classification problems like this one.
4.  **Evaluation:** We don't just trust the model—we test it! I evaluated the model using:
    *   A Confusion Matrix
    *   A Classification Report (Precision, Recall, F1-Score)
    *   Accuracy Score

## The Dataset

The dataset used is the popular **"Telco Customer Churn"** dataset, which is publicly available on Kaggle. It contains information about a telco's customers and whether they left the company within the last month.

Key features include:
*   `tenure`: How long the customer has been with the company.
*   `MonthlyCharges`: The amount charged to the customer monthly.
*   `TotalCharges`: The total amount charged to the customer.
*   `InternetService`, `OnlineSecurity`, `Contract`, and many more.

## Results

After training the Logistic Regression model on the preprocessed data, we achieved an accuracy of **~81%** on the test set. The model does a decent job of identifying customers who are likely to churn!

The classification report showed us where the model performs well and where it might be confusing classes, which is a great insight for future improvements.

## How to Run This Project

The easiest way to run this code is in **Google Colab**, which is how I developed it!

1.  Click on the `churn_prediction.ipynb` notebook above.
2.  At the top of the notebook, click the **"Open in Colab"** badge.
3.  Once in Colab, you can run each cell step-by-step (Ctrl+Enter) or run the entire notebook (Runtime -> Run all).
4.  The dataset is automatically downloaded within the notebook, so no extra setup is needed!

## Technologies Used

*   **Python**
*   **Libraries:**
    *   `pandas` & `numpy` for data manipulation
    *   `seaborn` & `matplotlib` for data visualization
    *   `scikit-learn` for machine learning (LogisticRegression, train_test_split, StandardScaler, etc.)

