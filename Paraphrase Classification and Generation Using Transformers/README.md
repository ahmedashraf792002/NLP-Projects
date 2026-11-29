# Paraphrase Classification and Generation

> Two transformer notebooks on paraphrasing: detect paraphrases (XLNet) and generate them (T5).

## Overview

Pairs an XLNet paraphrase classifier with a T5 paraphrase generator trained on the PAWS dataset.

## Goal

Cover both sides of the paraphrase task: detection and generation.

## Data

GLUE paraphrase data for the classifier and PAWS for the generator (Hugging Face Datasets).

## Approach

- XLNet fine-tuning for classification.
- T5 fine-tuning for paraphrase generation.
- Both tracked with Weights & Biases.

## Results

- XLNet: about 0.845 test accuracy.
- T5 generation: test loss about 0.196.

## Tech stack

Python, PyTorch, Hugging Face Transformers, Datasets, scikit-learn, Weights & Biases

## Files

- `Paraphrase_Classification_Using_XLNET.ipynb`
- `paraphrase_generation_using_t5_finetuning.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
