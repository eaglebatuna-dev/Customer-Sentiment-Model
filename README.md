# Customer Sentiment Prediction Capstone

## 📌 Project Overview
This repository contains the capstone project for predicting customer sentiment (Detractor, Passive, Promoter) using a Random Forest classifier. The project emphasizes interpretability (SHAP, LIME, PDP) and fairness considerations to ensure transparency and trust in model outcomes.

---

## 📂 Repository Structure
├── notebooks/          # Jupyter notebooks (exploration, modeling, interpretability)
│   └── Customer_Sentiment_Model.ipynb
├── src/                # Python scripts (data preprocessing, model training, utils)
│   └── preprocess.py
│   └── train_model.py
│   └── interpretability.py
├── data/               # Input datasets (raw and processed)
│   └── customer_data.csv
├── models/             # Saved trained models
│   └── rf_model.pkl
├── README.md           # Project documentation
└── requirements.txt    # Dependencies
---

## ⚙️ Methodology
- **Data Preprocessing**  
  Handled categorical and numeric features with a ColumnTransformer.  
  Engineered features such as Service Cases, Resolution Time, and NPS Score.  

- **Model Development**  
  Trained and evaluated a Random Forest classifier.  
  Assessed performance across multi-class outcomes.  

- **Interpretability Toolkit**  
  - SHAP → Global feature importance  
  - LIME → Local instance explanations  
  - PDP → Feature effect visualization  

- **Bias & Fairness**  
  Identified risks of class imbalance and socio-economic bias.  
  Proposed mitigation strategies (resampling, class weights, fairness audits).  

---

## 📊 Key Insights
- NPS Score strongly drives Promoter predictions.  
- Service Cases and Resolution Time increase Detractor risk.  
- Transaction Frequency influences customer engagement patterns.  

---

## 🛡️ Fairness Considerations
- Class imbalance may skew predictions toward majority classes.  
- Socio-economic features (Income Bracket, Gender) require monitoring to avoid bias.  
- Mitigation strategies include resampling, class weighting, and feature audits.  

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/customer-sentiment-model.git
pip install -r requirements.txt
jupyter notebook notebooks/Customer_Sentiment_Model.ipynb

---

👉 Next step: let’s draft your **requirements.txt** file so this section works properly. Do you want me to generate a ready‑to‑use list of dependencies (scikit‑learn, shap, lime, matplotlib, pandas, numpy) for you?
