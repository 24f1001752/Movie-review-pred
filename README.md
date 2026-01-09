
# Movie Review Sentiment Classification

Multi-class sentiment classification (negative, neutral, positive) on movie reviews using a TF-IDF + numeric features pipeline and multinomial logistic regression.

## Problem

A movie review platform wants to classify user reviews into three sentiments:

- 0 = negative  
- 1 = neutral  
- 2 = positive  

Each row contains the review text (`phrase`) and three engineered numeric features (`feature_1`, `feature_2`, `feature_3`). The goal is to train a model that predicts the `sentiment` for unseen reviews.

## 📥 Get the data

**Option 1: Manual download (easiest)**
1. Go to [Kaggle competition page](https://www.kaggle.com/competitions/mlp-term-3-2025-kaggle-assignment-3/data)
2. Download `train.csv`, `test.csv`, `sample_submission.csv`
3. Put them in `data/` folder

**Option 2: Kaggle API (1 command)**
```bash
pip install kaggle
# Download all files
kaggle competitions download -c mlp-term-3-2025-kaggle-assignment-3 -p data/
unzip data/mlp-term-3-2025-kaggle-assignment-3.zip -d data/
