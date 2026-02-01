<div align="center">

# Breast Cancer Classification (Logistic Regression)

![last-commit](https://img.shields.io/github/last-commit/MahadAjmal586/Breast-Cancer-Classification?style=flat&logo=git&logoColor=white&color=00c853)
![repo-top-language](https://img.shields.io/github/languages/top/MahadAjmal586/Breast-Cancer-Classification?style=flat&color=00c853)
![repo-language-count](https://img.shields.io/github/languages/count/MahadAjmal586/Breast-Cancer-Classification?style=flat&color=00c853)

**Built with:**

![Python](https://img.shields.io/badge/Python-3776AB.svg?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458.svg?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243.svg?style=flat&logo=numpy&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E.svg?style=flat&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C.svg?style=flat)
![Seaborn](https://img.shields.io/badge/Seaborn-2C2D72.svg?style=flat)

<br>

A machine learning project that predicts **malignant vs benign breast cancer** using **Logistic Regression**, with full data preprocessing, visualization, scaling, and evaluation.

</div>

## Table of Contents

- [Project Description](#project-description)
- [Dataset](#dataset)
- [Tech Stack](#tech-stack)
- [Workflow](#workflow)
- [Model & Evaluation](#model--evaluation)
- [Project Structure](#project-structure)

---

## Project Description

This project focuses on **binary classification of breast cancer tumors** using medical diagnostic features.  
The goal is to predict whether a tumor is **malignant (M)** or **benign (B)** based on numerical measurements.

The notebook walks through:
- Data inspection and cleaning
- Feature scaling
- Logistic Regression training
- Model evaluation using classification metrics

This project is ideal for beginners learning **end-to-end machine learning workflows**.

---

## Dataset

- Source: Breast Cancer Wisconsin Dataset  
- Format: CSV (`data.csv`)
- Target column: `diagnosis`
  - `M` → Malignant (1)
  - `B` → Benign (0)

### Preprocessing Steps
- Dropped irrelevant columns (`id`, `Unnamed: 32`)
- Converted target labels to numerical format
- Checked missing values
- Standardized features using `StandardScaler`

---

## Tech Stack

- **Programming Language:** Python  
- **Data Handling:** Pandas, NumPy  
- **Visualization:** Matplotlib, Seaborn  
- **Machine Learning:** Scikit-learn  
- **Model:** Logistic Regression  

---

## Workflow

1. Load and explore dataset  
2. Clean unnecessary columns  
3. Encode target variable  
4. Visualize class distribution  
5. Scale numerical features  
6. Split data into training and testing sets  
7. Train Logistic Regression model  
8. Evaluate model performance  

---

## Model & Evaluation

- **Algorithm:** Logistic Regression  
- **Train/Test Split:** 80% / 20%  
- **Evaluation Metric:** Classification Report  

The model performance is evaluated using:
- Precision
- Recall
- F1-score
- Accuracy

This provides a clear understanding of how well the model distinguishes between malignant and benign cases.

---

## Project Structure

```
Breast-Cancer-Classification/
│
├── data.csv # Dataset file
├── Breast Cancer.ipynb # Jupyter Notebook (model & analysis)
├── README.md # Project documentation
├── requirements.txt # Python dependencies (recommended)
└── .gitignore
```
