# 💳 Credit Card Fraud Detection using Machine Learning

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical-blue?style=for-the-badge&logo=numpy)
![License](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

### Detecting Fraudulent Credit Card Transactions using Machine Learning

*A complete end-to-end Machine Learning project for identifying fraudulent transactions from highly imbalanced financial data.*

</div>

---

# 📌 Project Overview

Credit card fraud has become one of the biggest challenges in digital banking and online payments. Fraudulent transactions account for only a tiny fraction of total transactions, making fraud detection a highly imbalanced classification problem.

This project develops a Machine Learning pipeline capable of distinguishing fraudulent transactions from legitimate ones using historical transaction data. The notebook covers the complete workflow from data preprocessing and exploratory data analysis (EDA) to model training and evaluation.

---

# 🎯 Objectives

- Understand the structure of credit card transaction data.
- Perform Exploratory Data Analysis (EDA).
- Detect missing values and data inconsistencies.
- Analyze class imbalance.
- Prepare the dataset for Machine Learning.
- Train a fraud detection model.
- Evaluate model performance using classification metrics.
- Identify fraudulent transactions with high recall and precision.

---

# 🚀 Features

- ✅ Data Cleaning
- ✅ Exploratory Data Analysis (EDA)
- ✅ Fraud vs Normal Transaction Analysis
- ✅ Data Visualization
- ✅ Feature Scaling
- ✅ Train/Test Split
- ✅ Machine Learning Classification
- ✅ Confusion Matrix
- ✅ Classification Report
- ✅ Precision, Recall & F1 Score
- ✅ ROC-AUC Evaluation

---

# 🛠️ Technologies Used

| Category | Technologies |
|----------|--------------|
| Programming Language | Python |
| IDE | Jupyter Notebook |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-Learn |
| Model Evaluation | Classification Report, Confusion Matrix, ROC Curve |

---

# 📂 Project Structure

```text
CREDIT_CARD_FRAUD_DETECTION
│
├── 15_3_credit_card_fraud_detection.ipynb
├── requirements.txt
├── README.md
├── .gitignore
└── creditcard.csv (Download Separately)
```

---

# 📊 Dataset

### Dataset Name

Credit Card Fraud Detection Dataset

### Dataset Description

The dataset contains transactions made by European cardholders over two days.

Because fraud cases represent a very small percentage of all transactions, this dataset is highly imbalanced.

### Dataset Features

| Feature | Description |
|----------|-------------|
| Time | Seconds elapsed between each transaction |
| V1-V28 | PCA transformed confidential features |
| Amount | Transaction Amount |
| Class | Target Variable |

### Target Variable

| Value | Meaning |
|-------|----------|
| 0 | Legitimate Transaction |
| 1 | Fraudulent Transaction |

---

# ⚠️ Dataset Availability

The original dataset is **not included** in this repository because it exceeds GitHub's standard file size limit.

Please download the dataset and place it inside the project folder.

Expected structure:

```text
CREDIT_CARD_FRAUD_DETECTION
│
├── creditcard.csv
├── 15_3_credit_card_fraud_detection.ipynb
```

---

# 🔄 Machine Learning Workflow

```text
Credit Card Dataset
        │
        ▼
Load Dataset
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Feature Engineering
        │
        ▼
Train-Test Split
        │
        ▼
Model Training
        │
        ▼
Prediction
        │
        ▼
Performance Evaluation
        │
        ▼
Fraud Detection
```

---

# 📈 Exploratory Data Analysis

The notebook includes:

- Dataset Inspection
- Statistical Summary
- Class Distribution
- Correlation Analysis
- Transaction Amount Analysis
- Fraud Distribution
- Feature Relationships
- Data Visualization

---

# 🤖 Machine Learning Pipeline

```text
Load Dataset
      │
      ▼
Preprocessing
      │
      ▼
Feature Scaling
      │
      ▼
Train-Test Split
      │
      ▼
Machine Learning Model
      │
      ▼
Prediction
      │
      ▼
Evaluation Metrics
```

---

# 📊 Evaluation Metrics

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC-AUC Score

> **Note:** Since the dataset is highly imbalanced, Precision, Recall, F1 Score, and ROC-AUC provide a more meaningful assessment than Accuracy alone.

---

# ▶️ Installation

## Clone Repository

```bash
git clone https://github.com/Mousam098/CREDIT_CARD_FRAUD_DETECTION.git
```

Move into the project directory:

```bash
cd CREDIT_CARD_FRAUD_DETECTION
```

---

## Create Virtual Environment

```bash
python -m venv fraudenv
```

Activate the environment.

### Windows

```bash
fraudenv\Scripts\activate
```

### Linux / macOS

```bash
source fraudenv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Launch Jupyter Notebook

```bash
python -m notebook
```

Open:

```
15_3_credit_card_fraud_detection.ipynb
```

Run all notebook cells.

---

# 📋 Requirements

Major libraries used:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- imbalanced-learn
- notebook
- jupyter

Install them using:

```bash
pip install -r requirements.txt
```

---

# 📸 Output

The notebook generates:

- Data Summary
- Missing Value Analysis
- Class Distribution
- Statistical Analysis
- Fraud Detection Insights
- Confusion Matrix
- Classification Report
- Performance Metrics

---

# 💡 Future Improvements

- Deploy using Streamlit
- Flask API Integration
- Real-time Fraud Detection
- Hyperparameter Optimization
- XGBoost & LightGBM Comparison
- Deep Learning Model
- Explainable AI (SHAP)
- Docker Deployment
- Cloud Deployment

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a new branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push to GitHub.

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

# 👨‍💻 Author

**Mousom Koley**

- GitHub: https://github.com/Mousam098

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

<div align="center">

### ⭐ If you like this project, don't forget to star the repository! ⭐

</div>
