# Text Summarization: Extractive and Abstractive

> Summarize dialogues with word-frequency sentence scoring and with a transformer.

## Overview

Implements an extractive summarizer (score sentences by normalized word frequency) and an abstractive summarizer with a Hugging Face pipeline.

## Goal

Compare extractive and abstractive summarization.

## Data

`knkarthick/dialogsum` (Hugging Face Datasets).

## Approach

- Clean text with spaCy and NLTK.
- Score sentences and select the top ones (extractive).
- Use a pretrained transformer pipeline (abstractive).

## Tech stack

Python, spaCy, NLTK, Transformers, Datasets

## Files

- `text-summarization-sentence-scores-transformers.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
