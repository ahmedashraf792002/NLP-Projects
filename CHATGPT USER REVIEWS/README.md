# ChatGPT User Reviews Sentiment

> Sentiment analysis of ChatGPT app reviews with ML, LSTM and BERT.

## Overview

Three notebooks classify user reviews of ChatGPT: classical ML with TF-IDF (part 2), an LSTM (part 1) and a fine-tuned BERT (part 3).

## Goal

See how well different model families read sentiment in short app reviews.

## Data

ChatGPT user reviews (`CHATGPT.csv`, Kaggle).

## Approach

- Part 2: TF-IDF features with Logistic Regression, KNN, SVC, Decision Tree, Random Forest, XGBoost, LightGBM and CatBoost, tuned with GridSearchCV.
- Part 1: Keras LSTM.
- Part 3: BERT fine-tuning with Hugging Face and Weights & Biases.

## Results

- ML notebook: 0.85 accuracy, 0.88 precision, 0.76 recall and 0.82 F1 for the last evaluated model.
- BERT notebook: about 0.90 accuracy on its test split.

## Tech stack

Python, scikit-learn, XGBoost, LightGBM, CatBoost, TensorFlow/Keras, PyTorch, Transformers, Plotly

## Files

- `chatgpt-user-reviews-using-lstm-part1-acc-86.ipynb`
- `chatgpt-user-reviews-using-ml-part2-acc-85.ipynb`
- `chatgpt-user-reviews-using-bert-part3-acc-95.ipynb`

## How to run

Open the notebook in Kaggle, Google Colab or Jupyter and run the cells from top to bottom. Install the libraries listed above (`pip install ...`). Datasets are not stored in this repo; download them from the source named in the Data section and update the paths in the first cells. Transformer notebooks work best on a GPU.

---

Part of [NLP-Projects](https://github.com/ahmedashraf792002/NLP-Projects) by Ahmed Ashraf.
