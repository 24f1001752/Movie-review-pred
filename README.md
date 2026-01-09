
# Movie Review Sentiment Classification

Multi-class sentiment classification (negative, neutral, positive) on movie reviews using a TF-IDF + numeric features pipeline and multinomial logistic regression.

## Problem

A movie review platform wants to classify user reviews into three sentiments:

- 0 = negative  
- 1 = neutral  
- 2 = positive  

Each row contains the review text (`phrase`) and three engineered numeric features (`feature_1`, `feature_2`, `feature_3`). The goal is to train a model that predicts the `sentiment` for unseen reviews.

