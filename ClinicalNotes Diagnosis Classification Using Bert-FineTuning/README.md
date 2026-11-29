# Clinical Notes Diagnosis Classification with BERT

> Fine-tune BERT to predict a diagnosis from the text of a clinical note.

## Overview

A BERT model is fine-tuned on 5,000 clinical notes to predict the diagnosis, and the notebook also calls the Gemini API. The fine-tuned model is published on the Hugging Face Hub.

## Goal

Predict the diagnosis class from free-text clinical notes.

## Data

`clinical_notes_diagnosis_prediction_5000.csv` (Kaggle).

## Approach

- Text cleaning and label encoding.
- BERT fine-tuning with Hugging Face Transformers, logged to Weights & Biases.
- Evaluation with loss, accuracy, F1 and a classification report.
- Model pushed to the Hub as `ahmed792002/Finetuning_Bert_ClinicalNotes_Diagnosis_Classification`.

## Results

Test accuracy and F1 are 1.0 on the held-out split, which suggests the notes are easy to separate; treat this as a demo of the workflow.

## Tech stack

Python, PyTorch, Hugging Face Transformers, Datasets, scikit-learn, Weights & Biases, Gemini API

## Files

- `ClinicalNotes Diagnosis Classification Using Bert-FineTuning.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
