# Paraphrase Classification with XLNet

> Fine-tune XLNet to decide whether two sentences mean the same.

## Overview

XLNet is fine-tuned on a paraphrase task from the GLUE benchmark and published as `ahmed792002/Finetuning_XLNET_Paraphrase_Classification`.

## Goal

Classify sentence pairs as paraphrase or not.

## Data

GLUE paraphrase data (Hugging Face Datasets).

## Approach

- Tokenize sentence pairs for XLNet.
- Fine-tune with the Hugging Face Trainer and Weights & Biases.
- Evaluate with accuracy, F1 and a classification report.

## Results

Test accuracy is about 0.845 and F1 about 0.845 (test loss 0.97).

## Tech stack

Python, PyTorch, Hugging Face Transformers, Datasets, scikit-learn, Weights & Biases, NLTK

## Files

- `Paraphrase_Classification_Using_XLNET.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
