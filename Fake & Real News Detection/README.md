# Fake and Real News Detection (text classification pipeline)

> A scikit-learn text-classification pipeline with Random Forest and Logistic Regression.

## Overview

A pipeline notebook with EDA, a Random Forest model and a Logistic Regression model, each checked and saved with pickle. Note: as saved, the notebook reads `Tweets.csv` (airline tweets with sentiment labels), so the results are for that data.

## Goal

Practice building, evaluating and saving a text-classification pipeline.

## Data

`Tweets.csv` as read by the notebook.

## Approach

- Exploration with count plots and word clouds.
- Text cleaning with NLTK and TF-IDF vectorization in a scikit-learn pipeline.
- Random Forest and Logistic Regression models, saved with pickle.

## Results

Pipeline accuracy is about 0.92 on 4,131 test rows.

## Tech stack

Python, scikit-learn, NLTK, WordCloud

## Files

- `Fake & Real News Detection.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
