# NLP with Disaster Tweets

> Predict whether a tweet is about a real disaster, comparing text representations.

## Overview

A solution to the Kaggle competition "NLP with Disaster Tweets". It compares CountVectorizer, TF-IDF, Word2Vec and GloVe (100d) features with Logistic Regression, Random Forest and an LSTM.

## Goal

Learn how different text representations change results.

## Data

Kaggle `nlp-getting-started` (`train.csv`, `test.csv`) and GloVe 6B 100d vectors.

## Approach

- Text cleaning and word clouds.
- CountVectorizer and TF-IDF with classic models.
- Word2Vec and GloVe embeddings with an LSTM.
- Create submission files.

## Tech stack

Python, scikit-learn, gensim, TensorFlow/Keras, WordCloud

## Files

- `nlp-with-disaster-tweets-using-word2vec-glove-tfid.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
