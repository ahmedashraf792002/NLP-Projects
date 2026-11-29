# Text Summarization with a Fine-tuned T5

> Fine-tune T5 to summarize chat conversations.

## Overview

T5 is fine-tuned on the SAMSum dialogue dataset to write short summaries.

## Goal

Produce short, readable summaries of conversations.

## Data

SAMSum train, validation and test CSV files (Kaggle).

## Approach

- Clean the dialogues and tokenize them for T5.
- Fine-tune with the Hugging Face Trainer and Weights & Biases.
- Generate summaries for test dialogues.

## Results

Final test loss is about 0.35.

## Tech stack

Python, PyTorch, Hugging Face Transformers, Datasets, scikit-learn, Weights & Biases

## Files

- `text-summarization-using-t5-finetuning.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
