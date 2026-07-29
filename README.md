# 🏠 House Price Prediction Using Machine Learning

## 📌 Project Overview

This project implements a Machine Learning regression system to predict house prices using the **Ames Housing Dataset**.

The objective is to build a complete end-to-end regression pipeline that includes:

* Exploratory Data Analysis
* Data Cleaning
* Feature Engineering
* Categorical Feature Encoding
* Feature Scaling
* Model Training
* Model Evaluation
* Model Persistence

The project follows an iterative modelling approach:

1. **Baseline Model** → Linear Regression to establish initial performance.
2. **Improved Model** → Ridge Regression with regularization to improve generalization and reduce overfitting.

---

# 🎯 Problem Statement

House prices depend on multiple interacting factors such as:

* Overall quality of the house
* Living area
* Location
* Number of rooms
* Garage and basement facilities
* Year built
* Property features

The goal is to build a regression model that can accurately estimate house prices based on these features.

---

# 📂 Dataset

## Ames Housing Dataset

The project uses the **House Prices: Advanced Regression Techniques** dataset from Kaggle.

### Dataset Characteristics:

* Training samples: 1460
* Features: 79 explanatory variables
* Target variable: `SalePrice`

The dataset contains:

* Numerical features
* Ordinal categorical features
* Nominal categorical features

---

# 🛠️ Tech Stack

## Programming Language

* Python

## Libraries Used

| Library      | Purpose                                       |
| ------------ | --------------------------------------------- |
| Pandas       | Data manipulation and analysis                |
| NumPy        | Numerical computation                         |
| Matplotlib   | Data visualization                            |
| Seaborn      | Statistical visualization                     |
| Scikit-learn | Machine Learning algorithms and preprocessing |
| Joblib       | Saving trained ML pipelines                   |

---

# 🔄 Machine Learning Workflow

```
Data Collection
        ↓
Data Understanding
        ↓
Exploratory Data Analysis
        ↓
Missing Value Treatment
        ↓
Feature Engineering
        ↓
Categorical Encoding
        ↓
Feature Scaling
        ↓
Model Training
        ↓
Model Evaluation
        ↓
Model Saving
```

---

# 🔍 Exploratory Data Analysis

Performed detailed analysis to understand patterns and relationships in the dataset.

### Analysis Performed:

✅ Missing value analysis

✅ Feature distribution analysis

✅ Correlation analysis

✅ Outlier identification

✅ Relationship between features and target variable

### Visualization Techniques:

* Distribution plots
* Box plots
* Correlation heatmaps
* Scatter plots

---

# 🧹 Data Preprocessing

The following preprocessing steps were applied:

### Missing Value Handling

* Identified missing values
* Applied suitable imputation techniques based on feature type

### Feature Transformation

* Encoded categorical variables
* Applied feature scaling using **StandardScaler**

### Data Splitting

* Training and validation split performed for model evaluation

---

# 🤖 Machine Learning Models

## 1️⃣ Baseline Model

## Linear Regression

Linear Regression was implemented as the initial benchmark model.

### Performance:

| Metric   |            Score |
| -------- | ---------------: |
| MAE      |        22,413.27 |
| MSE      | 2,842,672,390.17 |
| RMSE     |        53,316.72 |
| R² Score |           0.5884 |

### Cross Validation Results:

R² Scores:

```
[0.8825, 0.7698, 0.8763, 0.8609, 0.8886]
```

Average Cross Validation R²:

```
0.8556
```

---

# 2️⃣ Improved Model

## Ridge Regression

Ridge Regression was implemented to improve model stability by applying **L2 regularization**.

Advantages:

* Reduces overfitting
* Handles multicollinearity better
* Improves generalization

### Performance:

| Metric   |  Score |
| -------- | -----: |
| R² Score | 0.7117 |

### Cross Validation Results:

R² Scores:

```
[0.8998, 0.7643, 0.9119, 0.8566, 0.8969]
```

Average Cross Validation R²:

```
0.8659
```

---

# 📊 Model Comparison

| Model             | Test R² Score | Cross Validation Average R² |
| ----------------- | ------------: | --------------------------: |
| Linear Regression |        0.5884 |                      0.8556 |
| Ridge Regression  |        0.7117 |                      0.8659 |

## Final Model Selection

Based on evaluation results, **Ridge Regression** was selected as the improved model because it achieved:

* Higher test R² score
* Better cross-validation performance
* Improved generalization capability

---

# 💾 Model Saving

The trained models were saved using **Joblib**.

The saved pipelines contain:

```
Input Data
      ↓
StandardScaler
      ↓
Regression Model
      ↓
Predicted House Price
```

Saved models:

```
models/
│
├── linear_regression_pipeline.pkl
└── ridge_regression_pipeline.pkl
```

---

# 📁 Project Structure

```
House-Price-Prediction/

│
├── notebooks/
│  
│   └── House_Price_Improved.ipynb
│
├── models/
│   ├── linear_regression_pipeline.pkl
│   └── ridge_regression_pipeline.pkl
│
├── requirements.txt
│
└── README.md
```

---

# ⚙️ Installation & Usage

### Clone Repository

```bash
git clone <repository-link>
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Notebook

```bash
jupyter notebook
```

Open:

```

or

```
House_Price_Improved.ipynb
```

---

# 🚀 Future Improvements

Future enhancements planned:

* Implement advanced ensemble models
* Perform hyperparameter tuning
* Apply feature selection techniques
* Build an interactive prediction application
* Deploy the model using Streamlit

---

# 👩‍💻 Author

**Sanchana Basavaraj Adavi**

Computer Science Engineering - Data Science

---

# ⭐ Acknowledgements

* Kaggle House Prices Dataset
* Scikit-learn Documentation
* Machine Learning Open Source Community
