# SafeMail: Phishing Email Detection

A web-based framework for detecting phishing emails using machine learning and natural language processing.

## Project Overview

SafeMail is designed to identify potentially malicious or phishing emails based on their content.

The project uses machine learning techniques to process email text, extract relevant features, and classify emails based on their characteristics.

## Objective

The main objective of this project is to develop a system that can:

- Analyze email content
- Extract relevant text features
- Identify patterns associated with phishing emails
- Classify emails as phishing or legitimate
- Provide a web-based interface for phishing detection

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Flask
- HTML
- CSS
- JavaScript
- Jupyter Notebook

## Machine Learning Approach

The project uses Natural Language Processing techniques to process email content and convert textual information into numerical features.

TF-IDF vectorization is used to represent email text as numerical feature vectors.

A trained machine learning model is then used to classify the email and determine whether it is potentially phishing.

## Dataset

The project uses multiple email datasets for training and evaluation.

The repository includes the following datasets:

- Ling.csv
- Nazario.csv
- Nigerian_Fraud.csv
- SpamAssasin.csv

Additional datasets used during development are not included because of GitHub file-size limitations.

These include larger datasets such as:

- CEAS_08.csv
- Enron.csv
- phishing_email.csv

## Machine Learning Model

The project uses a trained TF-IDF vectorizer and machine learning model for phishing email classification.

The TF-IDF vectorizer included in the repository is:

- tfidf_vectorizer.pkl

The trained phishing detection model is not included in the repository because of GitHub's individual file-size limitations.

## Web Application

The project includes a Flask-based web application that provides an interface for submitting email content and obtaining a phishing detection result.

The frontend uses HTML, CSS, and JavaScript.

## Project Structure

```text
SafeMail-Phishing-Detection/
│
├── app.py
├── phishing_detection.py
├── wsgi.py
├── requirements.txt
│
├── test.ipynb
├── test_api.py
├── test_model.py
│
├── tfidf_vectorizer.pkl
│
├── Ling.csv
├── Nazario.csv
├── Nigerian_Fraud.csv
└── SpamAssasin.csv
│
├── index.html
├── script.js
└── style.css
