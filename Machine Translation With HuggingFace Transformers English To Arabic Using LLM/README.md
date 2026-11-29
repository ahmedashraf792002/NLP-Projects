# English to Arabic Machine Translation with mBART

> Fine-tune mBART-large-50 for English-to-Arabic translation.

## Overview

Fine-tunes `facebook/mbart-large-50` on a 10K English-Arabic sentence dataset and publishes it as `ahmed792002/Finetuning_MBart_English_Arabic_Translation`.

## Goal

Translate English text into Arabic with a fine-tuned multilingual model.

## Data

`akbargherbal/10K_english_to_arabic_dataset_for_FT` (Hugging Face Datasets).

## Approach

- Tokenize source and target text with the mBART tokenizer.
- Fine-tune with the Hugging Face Trainer, tracked in Weights & Biases.
- Translate test sentences.

## Results

Final test loss is about 1.22.

## Tech stack

Python, PyTorch, Hugging Face Transformers, Datasets, scikit-learn, Weights & Biases

## Files

- `Machine_Translation_With_HuggingFace_Transformers_English_To_Arabic_Using_LLM.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
