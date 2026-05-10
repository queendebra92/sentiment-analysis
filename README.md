Here's a README description you can use:

---

## Sentiment Analysis of Social Media Posts Using Machine Learning

This project implements an end-to-end machine learning pipeline for automatically classifying social media posts as **positive** or **negative** — helping businesses monitor public sentiment and manage brand reputation at scale.

### Overview
Using the **Sentiment-140 dataset** (1.6 million labeled tweets), we built a full NLP pipeline covering text preprocessing, TF-IDF feature extraction, and supervised learning model training and evaluation.

### Models Evaluated
| Model | Accuracy | F1-Score |
|---|---|---|
| Naive Bayes | 77.43% | 77.38% |
| **Logistic Regression** | **79.24%** | **79.68%** |
| Linear SVM (SGD) | 76.58% | 77.70% |

Logistic Regression with TF-IDF unigram and bigram features achieved the best performance.

### Tech Stack
- Python, scikit-learn, NLTK
- TF-IDF Vectorization (`sublinear_tf=True`, `ngram_range=(1,2)`)
- Jupyter Notebook

### Dataset
[Sentiment-140 on Kaggle](https://www.kaggle.com/datasets/kazanova/sentiment140) — not included in this repo due to size.

### Course
COSC 674 — Bowie State University
