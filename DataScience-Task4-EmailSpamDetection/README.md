# OIBSIP Task 4 – Email Spam Detection with Machine Learning

## Project Overview

This project focuses on detecting spam and legitimate text messages using Natural Language Processing (NLP) and Machine Learning techniques.

The SMS Spam Collection dataset is used to train and evaluate machine learning classification models.

## Objective

- Understand and explore the spam message dataset.
- Perform text preprocessing and cleaning.
- Convert text messages into numerical features using TF-IDF.
- Build machine learning classification models.
- Evaluate and compare model performance.

## Dataset

**Dataset Name:** SMS Spam Collection

The dataset contains two categories:

- **Ham:** Legitimate messages.
- **Spam:** Unwanted messages.

**Dataset Columns:**
- Label
- Message

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn
- Regular Expressions
- Jupyter Notebook

## Text Preprocessing

The following preprocessing techniques were applied:

- Lowercase conversion
- Punctuation and special character removal
- Number removal
- Extra whitespace removal
- Stopword removal

## Feature Extraction

TF-IDF (Term Frequency–Inverse Document Frequency) was used to convert text messages into numerical features.

## Machine Learning Algorithms

1. Multinomial Naive Bayes
2. Logistic Regression

## Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report
- Confusion Matrix

A performance comparison was also created to compare both algorithms.

## Project Structure

```text
Task 4 - Email Spam Detection/
│
├── Email_Spam_Detection.ipynb
├── DATA/
│   └── SMSSpamCollection
├── README.md
└── requirements.txt
```

## Conclusion

This project demonstrates how Natural Language Processing and Machine Learning techniques can be used to classify SMS messages as spam or ham.

Both Multinomial Naive Bayes and Logistic Regression were implemented and evaluated to understand their performance in spam detection.
