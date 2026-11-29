# Arabic Sentiment Reviews

> Sentiment classification of 330k Arabic reviews with three families of models.

## Overview

Three notebooks classify Arabic reviews by sentiment: an LSTM in Keras (part 1), classical machine learning (part 2) and a fine-tuned BERT (part 3). A fourth notebook builds a BiLSTM in PyTorch.

## Goal

Compare deep sequence models, classic ML and transformers on the same Arabic text task.

## Data

330k Arabic Sentiment Reviews (`arabic_sentiment_reviews.csv`, Kaggle).

## Approach

- Text preprocessing with regular expressions and NLTK.
- Part 1: Keras LSTM sequence model, evaluated with accuracy, loss and a classification report.
- Part 2: scikit-learn, XGBoost, LightGBM and Decision Tree / Random Forest classifiers with accuracy, precision, recall and F1.
- Part 3: BERT fine-tuning with Hugging Face Transformers and Weights & Biases logging.
- Extra: a PyTorch BiLSTM sentiment notebook.

## Results

- LSTM (part 1): about 0.89 test accuracy.
- BERT (part 3): about 0.89 accuracy on its test split.

## Tech stack

Python, TensorFlow/Keras, PyTorch, Transformers, scikit-learn, XGBoost, LightGBM, NLTK

## Files

- `arabic-sentiment-reviews-using-lstm-part1.ipynb`
- `arabic-sentiment-reviews-using-ml-part2.ipynb`
- `arabic-sentiment-reviews-using-bert-part3.ipynb`
- `sentiment-analysis-using-bilstm-in-pytorch.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
