# 📊 Data Preprocessing in Machine Learning

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Library-Pandas-150458.svg)](https://pandas.pydata.org/)
[![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-F7931E.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An end-to-end guide and implementation of essential **Data Preprocessing Techniques** in Machine Learning using Python. Preprocessing is a foundational step in building robust, high-performance ML models by transforming raw, messy data into clean, structured formats.

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Key Preprocessing Steps Covered](#-key-preprocessing-steps-covered)
- [Tech Stack](#-tech-stack)
- [Installation & Setup](#-installation--setup)
- [Usage](#-usage)
- [Key Takeaways](#-key-takeaways)

---

## 📖 Overview

Raw real-world datasets often contain missing values, duplicate entries, inconsistent formats, or extreme numerical ranges. Feeding unprocessed data into machine learning algorithms leads to inaccurate predictions and model bias.

This repository covers the 6 core stages of data preprocessing:
1. **Data Cleaning:** Handling null values and duplicates.
2. **Data Transformation:** Normalization ($0 \text{ to } 1$) vs Standardization ($Z\text{-score}$).
3. **Categorical Encoding:** Converting non-numeric values using Label Encoding and One-Hot Encoding.
4. **Feature Scaling:** Rescaling variables for gradient stability.
5. **Feature Selection:** Analyzing feature correlations using visual heatmaps.
6. **Data Splitting:** Partitioning datasets into Training and Testing sets.

---

## 🛠️ Key Preprocessing Steps Covered

### 1. Data Cleaning
- Dropping duplicate rows with `.drop_duplicates()`.
- Imputing missing numerical values using Mean and Median metrics (`.fillna()`).

### 2. Data Transformation & Scaling
- **Min-Max Scaling:** Rescales values between 0 and 1 via `MinMaxScaler()`.
- **Standardization:** Transforms data to have Mean = 0 and Variance = 1 via `StandardScaler()`.

### 3. Encoding Categorical Variables
- **Label Encoding:** Assigns sequential integers to ordinal features (`LabelEncoder`).
- **One-Hot Encoding:** Creates binary columns for nominal features (`OneHotEncoder`).

### 4. Feature Selection
- Computes correlation matrices with `.corr()`.
- Visualizes feature-target relationships using `seaborn.heatmap()`.

### 5. Data Splitting
- Uses `train_test_split()` from `sklearn.model_selection` to separate data into training (80%) and testing (20%) subsets.

---

## 💻 Tech Stack

- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Machine Learning Toolkit:** Scikit-Learn
- **Data Visualization:** Seaborn, Matplotlib

---

## ⚙️ Installation & Setup

1. **Clone the repository:**
   git clone [https://github.com/your-username/data-preprocessing-ml.git](https://github.com/your-username/data-preprocessing-ml.git)
   cd data-preprocessing-ml
2. **Install required dependencies:**
 pip install pandas numpy scikit-learn seaborn matplotlib
3. **Run the Jupyter / Colab Notebook:**
   jupyter notebook
   
   
