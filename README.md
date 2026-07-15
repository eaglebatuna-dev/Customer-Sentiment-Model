# 📊 Customer Sentiment Prediction Capstone

This repository contains the capstone project for predicting customer sentiment (Detractor, Passive, Promoter) using machine learning.  
The goal is to help CX teams proactively identify detractors, improve Net Promoter Score (NPS), and reduce churn.

---

## 📂 Repository Structure
├── data/                # Raw and processed datasets
├── notebooks/           # Jupyter notebooks (EDA, modeling, fairness, reproducibility)
│   └── Customer_Sentiment_Model.ipynb
├── src/                 # Scripts for preprocessing and training
├── models/              # Saved models and pipelines
├── requirements.txt     # Dependencies for reproducibility
└── README.md            # Project documentation
---

## 🔍 Project Workflow
1. **Introduction & Dataset Overview**  
   - Customer sentiment dataset with NPS categories.  
2. **EDA (Exploratory Data Analysis)**  
   - Resolution Time, Digital Engagement, Service Cases vs NPS Category.  
   - Correlation heatmaps and feature distributions.  
3. **Feature Engineering**  
   - Encoding categorical variables, scaling numeric features.  
4. **Model Training & Evaluation**  
   - Logistic Regression and Random Forest.  
   - Metrics: Accuracy, F1‑Score, ROC‑AUC.  
   - **Snapshot KPI Chart:** Accuracy ( approx. 99%) and Retention Uplift (approx. +3%).  
5. **Interpretability**  
   - SHAP, LIME, and Partial Dependence Plots for transparency.  
6. **Fairness Analysis**  
   - Group‑level accuracy and F1 scores.  
   - Demographic Parity and Disparate Impact (~1.03).  
7. **Reproducibility**  
   - GitHub repo structure, requirements.txt, and saved artifacts.  

---

## 📊 Results Snapshot
- **Accuracy:** ~99%  
- **Retention Uplift (proxy):** ~+3%  
- **Fairness:** Disparate Impact ratio ≈ 1.03 (close to parity)  

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/customer-sentiment-model.git
pip install -r requirements.txt
jupyter notebook notebooks/Customer_Sentiment_Model.ipynb
