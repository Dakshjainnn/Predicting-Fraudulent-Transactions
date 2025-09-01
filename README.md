Project Overview
This project aims to build a fraud detection model using a dataset of financial transactions. The goal is to identify fraudulent transactions to prevent financial losses.

Dataset
The dataset used in this project is Fraud.csv, which contains transaction details including the amount, transaction type, and balance information before and after the transaction.

Methodology
The following steps were performed in this notebook:

Data Loading and Sampling: The dataset was loaded and a sample was taken for efficient processing.
Data Cleaning: Missing values were checked, outliers in the 'amount' column were handled, and multicollinearity between 'oldbalanceOrg' and 'newbalanceOrig' was addressed by dropping 'newbalanceOrig'.
Preprocessing: Categorical features were encoded, the data was split into training and testing sets, numerical features were scaled, and SMOTE was applied to handle class imbalance in the training data.
Model Training: A Random Forest classifier was trained on the preprocessed training data.
Model Evaluation: The performance of the trained model was evaluated using a confusion matrix, classification report, ROC curve, and AUC score.
Results
The Random Forest model achieved an AUC score of [Insert AUC Score from output] and the classification report shows [Summarize key metrics like precision, recall, and f1-score for both classes].

How to Run the Notebook
Upload the Fraud.csv file to your Colab environment.
Run the cells sequentially.
Libraries Used
pandas
scikit-learn
matplotlib
seaborn
imblearn
