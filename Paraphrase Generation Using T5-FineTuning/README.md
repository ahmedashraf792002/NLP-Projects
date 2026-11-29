# Paraphrase Generation with T5

> Fine-tune T5 to rewrite a sentence in other words.

## Overview

T5 is fine-tuned on PAWS to generate paraphrases of an input sentence.

## Goal

Generate paraphrases automatically.

## Data

PAWS (Hugging Face Datasets).

## Approach

- Prepare input and target text for T5.
- Fine-tune with the Hugging Face Trainer and Weights & Biases.
- Generate paraphrases for test sentences.

## Results

Final test loss is about 0.196.

## Tech stack

Python, PyTorch, Hugging Face Transformers, Datasets, scikit-learn, Weights & Biases

## Files

- `paraphrase_generation_using_t5_finetuning.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
