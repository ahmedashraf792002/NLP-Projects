# SMS Spam Detection

> Classify SMS messages as spam or not spam.

## Overview

A scikit-learn pipeline with TF-IDF text vectorization and a Multinomial Naive Bayes classifier, saved with pickle.

## Goal

Detect spam messages.

## Data

`spam.csv` (SMS Spam Collection).

## Approach

- Exploration and word clouds.
- Text cleaning with NLTK.
- Multinomial Naive Bayes pipeline, evaluated and saved.

## Results

About 0.98 accuracy on 1,115 test messages.

## Tech stack

Python, scikit-learn, NLTK, WordCloud

## Files

- `Untitled_2.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
