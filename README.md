# 🫀 Predicting Cardiovascular Disease Risk Using Multiple Supervised Machine Learning Models

## 📌 Project Overview
Cardiovascular diseases (CVDs) are one of the leading causes of death worldwide.  
This project leverages **patient health data** to build and compare multiple **supervised machine learning models** to predict the risk of cardiovascular disease.

The goal is to:
- Identify the **most effective model** for reliable and interpretable CVD risk prediction.
- Explore **optimization techniques** such as **Genetic Algorithms (GA)** for enhanced performance and feature selection.
- Compare the impact of **SMOTE** and **ADASYN** methods for addressing class imbalance in the dataset.

---

## 📊 Dataset
**Source:** [UCI Heart Disease Dataset](https://archive.ics.uci.edu/ml/datasets/heart+Disease)

**Features include:**
- Age  
- Sex  
- Chest Pain Type  
- Resting Blood Pressure  
- Serum Cholesterol  
- Fasting Blood Sugar  
- Resting ECG Results  
- Maximum Heart Rate Achieved  
- Exercise-Induced Angina  
- ST Depression (Oldpeak)  
- Slope of Peak Exercise ST Segment  
- Number of Major Vessels (colored by fluoroscopy)

**Target Variable:**
- `1` → Presence of cardiovascular disease  
- `0` → Absence of cardiovascular disease

---

## ⚙️ Methodology

### 🧹 Data Preprocessing
- Handling **missing values**
- **Encoding** categorical variables
- **Scaling** numerical features
- **Outlier detection** to improve data quality

### ⚖️ Class Balancing
To handle class imbalance, we implemented and **compared**:
- **SMOTE (Synthetic Minority Over-sampling Technique)**
- **ADASYN (Adaptive Synthetic Sampling)**

Both methods were evaluated separately to understand their effects on model performance and data balance.

### 🧬 Optimization
We are currently **integrating optimization techniques** such as **Genetic Algorithms (GA)** to:
- Enhance hyperparameter tuning
- Improve model accuracy and generalization
- Optimize feature selection

### 🤖 Model Training & Evaluation
A wide range of **supervised machine learning models** were trained and compared to predict cardiovascular disease risk.

---

## 🤖 Models Used
- Logistic Regression  
- Support Vector Machine (SVM)  
- K-Nearest Neighbors (KNN)  
- Naïve Bayes  
- Decision Tree Classifier  
- Random Forest   
- XGBoost  
- LightGBM

---

## 📈 Evaluation Metrics
Each model was evaluated using the following performance metrics:
- **Accuracy**
- **Precision**
- **Recall**
- *(Additional metrics such as F1-Score and AUC-ROC may also be included in detailed analysis)*

---

## 🔍 Key Insights
- Comparative study of **SMOTE vs ADASYN** revealed performance trade-offs in different models.  
- **Ensemble methods** (Random Forest, XGBoost, LightGBM) generally showed strong predictive ability.  
- **Optimization through Genetic Algorithms** is being explored to further improve model selection and reduce overfitting.

---

## 🧠 Future Work
- Integrate **feature importance analysis** and interpretability tools (e.g., SHAP, LIME).  
- Extend the model to support **real-time predictions** via an API or web interface.  
- Deploy optimized models for **clinical decision support** applications.
