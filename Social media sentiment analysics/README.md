# Social Media Sentiment Analysis

> Sentiment analysis of tweets with Random Forest and VADER.

## Overview

Classifies airline tweets by sentiment with a Random Forest (with SMOTE for balance) and compares it with NLTK's VADER SentimentIntensityAnalyzer.

## Goal

Predict tweet sentiment and compare a trained model with a rule-based analyzer.

## Data

`Tweets.csv` (airline tweets with sentiment labels).

## Approach

- Exploration, text cleaning and word clouds.
- Random Forest pipeline with SMOTE.
- VADER sentiment scoring and confusion matrix.

## Results

Random Forest: about 0.92 test accuracy on 4,131 test tweets.

## Tech stack

Python, scikit-learn, imbalanced-learn, NLTK, WordCloud

## Files

- `Untitled_2.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
