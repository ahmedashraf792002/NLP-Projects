# BBC News Classification with BERT and CNN

> Classify BBC news articles into topics with BERT (PyTorch and TensorFlow) and a CNN.

## Overview

Three notebooks solve the same news-topic task: BERT with the Hugging Face Trainer, BERT in TensorFlow, and a CNN baseline.

## Goal

Classify BBC news articles by category and compare transformers with a CNN.

## Data

BBC news text dataset (`bbc-text.csv`, Kaggle).

## Approach

- EDA with word clouds and class counts; text cleaning with NLTK.
- Oversampling with imbalanced-learn where needed.
- BERT fine-tuning with the Hugging Face `Trainer` (PyTorch) and a TensorFlow version.
- A CNN text classifier notebook for comparison.
- Evaluation with classification reports and predictions on test data.

## Results

- BERT with Trainer: about 0.98 accuracy on 445 test articles.
- BERT in TensorFlow: about 0.97 accuracy.

## Tech stack

Python, PyTorch, TensorFlow, Transformers, scikit-learn, NLTK, WordCloud

## Files

- `bbc-news-classification-using-bert-trainer.ipynb`
- `bbc-news-classification-using-bert-tensorflow.ipynb`
- `bbc-classification-using-cnn.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
