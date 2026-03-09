# Email Spam Detection using SVM

## Overview

This project implements an **Email Spam Detection system** using Machine Learning.
The model classifies email messages into **Spam** or **Ham (Not Spam)** using text preprocessing, TF-IDF vectorization, and a Support Vector Machine (SVM) classifier.

The goal of this project is to demonstrate the application of Natural Language Processing (NLP) techniques and machine learning algorithms for email filtering.

---

## Features

* Text preprocessing (lowercasing, punctuation removal)
* Stopword removal
* Tokenization
* TF-IDF vectorization
* Train/Test dataset split
* Spam classification using SVM
* Model evaluation using accuracy, precision, and recall

---

## Technologies Used

* Python
* Pandas
* Scikit-learn
* NLTK

---

## Dataset

The project uses an email dataset containing labeled messages:

| Label | Email                           |
| ----- | ------------------------------- |
| ham   | Normal email message            |
| spam  | Unwanted or promotional message |

The dataset contains two columns:

* **label** → spam or ham
* **email** → text of the message

---

## Machine Learning Pipeline

1. Load the dataset
2. Clean and preprocess text data
3. Remove stopwords and punctuation
4. Convert text into numerical features using TF-IDF
5. Split data into training and testing sets
6. Train the SVM classifier
7. Evaluate model performance

---

## Model

The classifier used in this project is:

Support Vector Machine (SVM)

SVM is effective for text classification problems because it can handle high-dimensional feature spaces created by TF-IDF vectorization.

---

## Evaluation Metrics

The model performance is evaluated using:

* **Accuracy** – Overall correctness of predictions
* **Precision** – Percentage of predicted spam that is actually spam
* **Recall** – Percentage of actual spam emails correctly detected

Example output:

Accuracy: 0.97
Precision: 0.96
Recall: 0.95

---

## Project Structure

Email-Spam-Detector/

├── spam_detector.ipynb
├── spam.csv
├── README.md
└── requirements.txt

---

## Installation

Clone the repository:

```
git clone https://github.com/yourusername/email-spam-detector.git
```

Install required libraries:

```
pip install pandas scikit-learn nltk
```

---

## How to Run

1. Open the notebook `spam_detector.ipynb`
2. Run all cells
3. The model will train and evaluate automatically

---

## Future Improvements

* Build a web interface using Flask or Streamlit
* Train on a larger email dataset
* Add deep learning models like LSTM or BERT
* Deploy the model as an API

---

## Author

**Yoganasree S**

Artificial Intelligence and Machine Learning Student
Easwari Engineering College
