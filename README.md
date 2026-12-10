
# Maternal Health Risk Prediction

### Maternal Health Risk Analysis using K-Means Clustering and Random Forest

## 📌 Project Overview

This project focuses on analyzing maternal health data and developing a machine learning system to identify maternal health risk levels.

The project combines K-Means Clustering for grouping maternal health characteristics and Random Forest for risk classification. It also includes data preprocessing, exploratory data analysis (EDA), model evaluation, and web application development using Streamlit.

## 🎯 Project Objectives

- Analyze maternal health characteristics using statistical methods.
- Identify patterns and group maternal health data using K-Means Clustering.
- Develop a Random Forest classification model.
- Evaluate model performance using appropriate evaluation metrics.
- Implement a web-based prediction system using Streamlit.

## 📊 Dataset

The project uses the Maternal Health Risk Dataset obtained from Kaggle.

**Dataset Information:**
- Total records: 1,014
- Numerical attributes: 6
- Target attribute: RiskLevel

**Features:**

| Attribute | Description |
|---|---|
| Age | Mother's age |
| SystolicBP | Systolic blood pressure |
| DiastolicBP | Diastolic blood pressure |
| BS | Blood sugar level |
| BodyTemp | Body temperature |
| HeartRate | Heart rate |
| RiskLevel | Maternal health risk category |

Dataset source:
https://www.kaggle.com/datasets/csafrit2/maternal-health-risk-data

## ⚙️ Methodology

### 1. Data Preprocessing
- Dataset structure inspection.
- Missing value checking.
- Duplicate data checking.
- Feature selection.
- Data standardization using StandardScaler.

### 2. Exploratory Data Analysis (EDA)
- Descriptive statistics.
- Correlation heatmap.
- Distribution analysis using histograms.

### 3. K-Means Clustering
K-Means was applied to group maternal health data into three clusters representing different risk levels.

The Elbow Method was used to determine the number of clusters, while Silhouette Score was used for clustering evaluation.

### 4. Random Forest Classification
The clustering results were used as labels for the subsequent classification process using Random Forest.

### 5. Model Evaluation
Model performance was evaluated using:
- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-Score

### 6. Web Application
A web-based application called Safe Pregnancy Predictor was developed using Streamlit to demonstrate the prediction system.

## 📈 Results

| Evaluation Metric | Result |
|---|---:|
| Number of Clusters | 3 |
| Silhouette Score | 0.2927 |
| Random Forest Accuracy | 99.51% |

The K-Means algorithm produced three maternal health risk groups. The Random Forest model achieved an accuracy of 99.51% in the reported evaluation.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Streamlit
- Joblib

## 📂 Project Structure

```text
maternal-health-risk-prediction/
│
├── README.md
├── requirements.txt
├── data/
├── notebooks/
├── app/
├── models/
└── images/
```

## ⚠️ Disclaimer

This project is developed for academic and educational purposes. The model is not intended to replace professional medical diagnosis or clinical decision-making.

## 👩‍💻 Project Status

Completed – Academic Project
