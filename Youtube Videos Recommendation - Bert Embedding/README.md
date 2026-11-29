# YouTube Video Recommendation with BERT Embeddings

> Recommend similar videos from their titles with BERT embeddings and cosine similarity.

## Overview

Computes `bert-base-uncased` embeddings for video titles and recommends the top N most similar videos by cosine similarity.

## Goal

Build a simple content-based recommender.

## Data

Top trending YouTube videos 2021 (`US_videos_data.csv`, Kaggle).

## Approach

- Clean the data and build BERT embeddings.
- Compute cosine similarity between a title and all others.
- `recommend_videos` returns the top matches.

## Tech stack

Python, PyTorch, Transformers, scikit-learn, Pandas

## Files

- `youtube-videos-recommendation-sys-bert-embedding.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
