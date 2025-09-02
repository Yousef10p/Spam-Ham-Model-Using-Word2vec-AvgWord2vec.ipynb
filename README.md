# 📧 Spam Detection with Word2Vec + RandomForest

This project implements a **spam classifier** using **Word2Vec embeddings** and a **RandomForestClassifier**.  
It achieves **98.28% accuracy** on the dataset.

---

## 📌 Table of Contents
- [Introduction](#introduction)
- [Dataset](#dataset)
- [Preprocessing](#preprocessing)
- [Model](#model)
- [Results](#results)
- [How to Run](#how-to-run)

---

## 🔹 Introduction
Spam emails and messages are a major problem in digital communication.  
This project demonstrates how to apply **Natural Language Processing (NLP)** and **Machine Learning** techniques to detect spam messages.

---

## 📊 Dataset
- Source: [SMS Spam Collection Dataset](https://archive.ics.uci.edu/ml/datasets/SMS+Spam+Collection)  
- Total samples: ~5,500 messages  
- Labels:  
  - `ham` → legitimate message  
  - `spam` → spam message  

---

## 🛠 Preprocessing
1. Clean text (remove punctuation, lowercase, lemmatization).  
2. Tokenization into words.  
3. Word embeddings generated using **Word2Vec (Gensim)**.  
4. Each sentence represented as **average Word2Vec vector**.  

---

## 🤖 Model
- **RandomForestClassifier** trained on Word2Vec embeddings.  
- Training/test split: 80/20.  

---

## ✅ Results
- **Accuracy:** 98.28%  

### Classification Report
| Class | Precision | Recall | F1-score | Support |
|-------|-----------|--------|----------|---------|
| Ham (0)   | 0.98 | 1.00 | 0.99 | 1199 |
| Spam (1)  | 0.98 | 0.89 | 0.93 | 193 |
| **Accuracy** |     |      | **0.98** | 1392 |
| **Macro Avg** | 0.98 | 0.94 | 0.96 | 1392 |
| **Weighted Avg** | 0.98 | 0.98 | 0.98 | 1392 |

### Confusion Matrix
|              | Predicted Ham | Predicted Spam |
|--------------|---------------|----------------|
| **Actual Ham**  | 1196          | 3             |
| **Actual Spam** | 22            | 171           |

---

## 🚀 How to Run
Clone the repo and install dependencies:
```bash
git clone https://github.com/Yousef10p/Spam-Ham-Model-Using-Word2vec-AvgWord2vec.ipynb.git
pip install -r requirements.txt
