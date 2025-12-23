# Multiclass News Classification

## Project Overview
This project focuses on **Semantic News Classification** using both **Traditional NLP techniques** and **Artificial Neural Networks (ANN)**. The goal is to classify news articles into multiple categories based on their title and description.

We compare classical ML models like **Logistic Regression** and **LinearSVC (SVM)** with deep learning-based **ANN models** to understand the impact of semantic understanding on text classification.

---

## Features
- **Text Preprocessing Pipeline:**  
  - Unicode normalization  
  - Emoji normalization  
  - Repeated character normalization  
  - Whitespace cleanup  
  - Punctuation and URL removal  
  - HTML tag removal  

- **Manual Tokenization & Stopword Removal** for classical ML models

- **TF-IDF Vectorization** for feature extraction

- **Machine Learning Models:**  
  - Logistic Regression (One-vs-Rest)  
  - Linear Support Vector Classifier (SVM)  

- **Artificial Neural Network:**  
  - Embedding layer for semantic understanding  
  - GlobalAveragePooling  
  - Dense layers with Dropout  
  - Softmax activation for multiclass classification  

- **Evaluation Metrics:**  
  - Accuracy  
  - F1-score, Precision, Recall  
  - Confusion Matrix for detailed class-wise performance  

---

## Dataset
- The dataset contains **news articles** with the following columns:  
  - `Title` – The headline of the news  
  - `Description` – The main content or description  
  - `Class_Index` – The target class for classification  

- Train-test split with stratification is applied to maintain class distribution.

---

## Installation & Dependencies
Install the necessary Python packages:
```bash
pip install numpy pandas scikit-learn matplotlib nltk tensorflow emoji beautifulsoup4


Author
Naim Prottay
Passionate about Machine Learning, NLP, and AI.
Always aiming to create impactful AI solutions.