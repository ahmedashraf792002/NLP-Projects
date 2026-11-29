# LABR: Large-scale Arabic Book Reviews

> Polarity classification of Arabic book reviews with several feature types and neural models.

## Overview

An in-depth notebook on the LABR dataset: polarity classification with CNN models on Bag-of-Words, TF-IDF and Word2Vec embeddings, plus an LSTM, with SMOTE to balance the classes.

## Goal

Compare text representations and neural architectures on Arabic book reviews.

## Data

LABR reviews (`reviews.tsv.txt`, Kaggle).

## Approach

- Visualize and pre-process the Arabic reviews.
- Feature extraction: Bag-of-Words, TF-IDF and Word2Vec (gensim).
- Balance classes with SMOTE.
- CNN and LSTM models in Keras, each evaluated.

## Tech stack

Python, TensorFlow/Keras, gensim, scikit-learn, imbalanced-learn, NLTK

## Files

- `labr-using-cnn-lstm-bow-tf-idf-word-embedding.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
