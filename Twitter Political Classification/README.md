# Twitter Political Classification

> Classify political tweets with classic ML and an LSTM.

## Overview

Classifies tweets from an Indian Twitter political dataset using Logistic Regression, Random Forest, Bernoulli Naive Bayes and an LSTM.

## Goal

Predict the political class of a tweet.

## Data

`final_combined_enriched_v4.csv` (Indian Twitter political classification dataset, Kaggle).

## Approach

- EDA and word clouds.
- Text pre-processing with NLTK.
- Train and compare ML models and an LSTM.

## Results

- Random Forest: about 0.989 test accuracy.
- Bernoulli Naive Bayes: about 0.971 test accuracy.

## Tech stack

Python, scikit-learn, TensorFlow/Keras, NLTK, WordCloud

## Files

- `twitter-political-classification.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
