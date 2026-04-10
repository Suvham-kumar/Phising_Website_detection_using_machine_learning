# Phishing Website Detection using Machine Learning

## 📌 Overview
This project focuses on detecting phishing websites using machine learning techniques. Various models are trained and evaluated to classify websites as legitimate or phishing based on extracted features.

---

## 📊 Dataset
- Source: UCI Machine Learning Repository
- Features: URL-based and security-related attributes
- Target:
  - 1 → Legitimate
  - 0 → Phishing (converted from -1)

---

##  Methodology

### 1. Data Analysis
- Checked missing values
- Analyzed class distribution
- Identified outliers and variance

### 2. Feature Analysis
- Correlation analysis
- Heatmap visualization
- Feature importance using Random Forest
- Mutual Information analysis

### 3. Model Training
The following models were implemented:
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

---

## Results

| Model               | Accuracy |
|--------------------|----------|
| Logistic Regression| ~92%     |
| Decision Tree      | ~95%     |
| Random Forest      | ~96.7%   |
| XGBoost            | ~96.5%   |

---

## 🏆 Best Model
**Random Forest** achieved the highest accuracy and balanced performance.

---

## 🔍 Key Insights
- Ensemble models performed better than basic models.
- High recall ensures phishing websites are correctly detected.
- Feature importance plays a crucial role in improving performance.

---

##  Limitations
- Only one dataset used
- No real-time data
- Feature-based detection only

---

## Future Work
- Use multiple datasets
- Implement deep learning models
- Real-time phishing detection system

---

## Conclusion
Machine learning models, especially ensemble methods, are highly effective in detecting phishing websites. Random Forest provided the best results in this study.

---