# Language Detection

> Identify the language of a text among 17 languages.

## Overview

A text classifier that predicts which of 17 languages a sentence is written in, built with a feed-forward neural network in Keras (a Random Forest is also tried).

## Goal

Build a language identifier.

## Data

Language Detection dataset from Kaggle (`Language Detection.csv`, 10,337 rows, 2 columns).

## Approach

- Text cleaning and visualization.
- Vectorize the text with TF-IDF and train a Dense network (512-256-128 units, softmax over 17 languages) for 5 epochs.
- Compare with a Random Forest classifier.

## Results

About 0.97 accuracy on the held-out data.

## Tech stack

Python, TensorFlow/Keras, scikit-learn, NLTK, spaCy

## Files

- `language-detection (1).ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
