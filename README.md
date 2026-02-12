---
title: NLPSentimentAnalysis
emoji: 🎬
colorFrom: indigo
colorTo: pink
sdk: docker
app_port: 8501
tags:
- streamlit
pinned: false
short_description: Predict 5-class movie review sentiment using TF-IDF + Linear
license: mit
---

# 🎬 Movie Review Sentiment Analysis

This Streamlit app predicts the sentiment of movie review phrases from the Rotten Tomatoes dataset.

## ✅ Model
- **Text representation:** TF-IDF (1–2 grams)
- **Classifier:** LinearSVC
- **Classes:** 5 labels  
  - 0 = negative  
  - 1 = somewhat negative  
  - 2 = neutral  
  - 3 = somewhat positive  
  - 4 = positive  

The model was selected after comparing multiple baselines. LinearSVC achieved the best validation performance (around **0.65** accuracy) and the most balanced macro F1-score.

## 📦 Files in this repo
- `app.py` → Streamlit app
- `sentiment_pipeline.pkl` → saved pipeline (TF-IDF + LinearSVC)
- `label_names.pkl` → label mapping for display
- `requirements.txt` → dependencies

## 🚀 Run locally
```bash
pip install -r requirements.txt
streamlit run app.py