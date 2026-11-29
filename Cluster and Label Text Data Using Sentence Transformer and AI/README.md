# Cluster and Label Text with Sentence Transformers

> A short notebook that groups sentences by meaning using sentence embeddings.

## Overview

Explains what SentenceTransformers are, encodes a small corpus with the `all-MiniLM-L6-v2` model, and groups it with Agglomerative Clustering (3 clusters).

## Goal

Show how embeddings plus clustering can organize unlabeled text.

## Data

A small example corpus defined in the notebook.

## Approach

- Encode sentences with `all-MiniLM-L6-v2`.
- Cluster the embeddings with scikit-learn.
- Read the resulting groups.

## Tech stack

Python, sentence-transformers, scikit-learn

## Files

- `Cluster and Label Text Data Using Sentence Transformer and AI .ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
