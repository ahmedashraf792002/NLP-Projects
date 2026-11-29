# Text Classification with Longformer

> Fine-tune Longformer on long IMDb movie reviews.

## Overview

Fine-tunes Longformer, a transformer for long documents, on IMDb movie reviews and publishes it as `ahmed792002/Finetuning_Longformer_IMDb_movie_reviews_Classification`.

## Goal

Classify long reviews as positive or negative.

## Data

`jahjinx/IMDb_movie_reviews` (Hugging Face Datasets).

## Approach

- Tokenize long reviews with the Longformer tokenizer.
- Fine-tune with the Hugging Face Trainer and Weights & Biases.
- Evaluate on 10,000 test reviews.

## Results

Test accuracy 0.921 and F1 0.921 (test loss 0.40).

## Tech stack

Python, PyTorch, Hugging Face Transformers, Datasets, scikit-learn, Weights & Biases

## Files

- `text-classification-using-longformer-finetuning.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
