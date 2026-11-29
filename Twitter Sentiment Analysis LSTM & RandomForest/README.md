# Twitter Sentiment Analysis: LSTM and Random Forest

> Entity-level tweet sentiment with a Random Forest and a Keras LSTM.

## Overview

Predicts the sentiment of tweets about entities with a Random Forest and a Keras LSTM, using the Twitter Entity Sentiment Analysis data.

## Goal

Compare a classic model and an LSTM on tweet sentiment.

## Data

`twitter_training.csv` and `twitter_validation.csv` (Kaggle).

## Approach

- EDA and word clouds.
- Random Forest pipeline.
- Keras LSTM model with a best-model checkpoint.

## Results

- Random Forest: about 0.97 accuracy on 1,000 validation tweets.
- LSTM: about 0.944 validation accuracy.

## Tech stack

Python, scikit-learn, TensorFlow/Keras, NLTK, WordCloud

## Files

- `twitter-sentiment-analysis-lstm-randomforest.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
