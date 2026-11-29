# Healthcare Chatbot with a Fine-tuned T5

> A T5 model fine-tuned on health-related chat data to answer questions.

## Overview

T5 is fine-tuned as a sequence-to-sequence chatbot on a health conversation dataset. The model is pushed to the Hub as `ahmed792002/Finetuning_T5_HealthCare_Chatbot`.

## Goal

Build a small question-answering chatbot for healthcare conversations.

## Data

`full_Chat_data.csv` (Kaggle, Alzheimer-related chat dataset).

## Approach

- Text cleaning and tokenization with the T5 tokenizer.
- Fine-tune T5 with the Hugging Face Trainer, tracked in Weights & Biases.
- Generate answers for test questions.

## Results

Final test loss is about 0.10. This is an educational demo, not medical advice.

## Tech stack

Python, PyTorch, Hugging Face Transformers, Datasets, scikit-learn, Weights & Biases

## Files

- `HealthCare Chatbot Using T5-FineTuning.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
