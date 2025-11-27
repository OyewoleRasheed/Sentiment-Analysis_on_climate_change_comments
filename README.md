# 🌎 Sentiment Analysis of Climate Change Discussions

**Analysis of ~70,000 RC Groups comments using classical and transformer-based NLP models**

This project investigates public sentiment on climate change—particularly perceptions of fossil fuel combustion and its impact on global warming—by analyzing ~70,000 user comments from the RC Groups forum. Using a mix of rule-based and transformer-based NLP models, the analysis provides both quantitative metrics and qualitative insights into how sentiment evolves over time in response to major climate events and policies.

---

## ⭐ Key Features

* **Multi-model sentiment analysis** using VADER, TextBlob, ClimateBERT, and BERT
* **TextBlob achieved the highest accuracy** among all tested models
* **Temporal sentiment tracking** to understand how public opinion shifts
* **Topic modeling with TopicBERT** to identify recurring themes
* **Large-scale dataset (~70k comments)** with comprehensive preprocessing

---

## 🧹 Data Preparation

Performed rigorous preprocessing to ensure data quality, including:

* Typo correction
* Punctuation normalization
* Tokenization
* Removal of noise and irrelevant text patterns

---

## 🤖 Models & Evaluation

Applied and evaluated multiple sentiment classifiers:

* **VADER**
* **TextBlob**
* **ClimateBERT**
* **BERT Base**

Evaluation metrics:

* Accuracy
* Precision
* Recall
* F1-score

---

## 🧠 Topic Modeling

Used **TopicBERT** to identify dominant themes in climate-related discussions, revealing patterns in public concerns and misconceptions.

---

## 📈 Time-Series Sentiment Analysis

Analyzed how sentiment changed around:

* Major climate policy announcements
* Global warming reports
* Environmental events
  This provides insight into how public perception responds to real-world developments.
