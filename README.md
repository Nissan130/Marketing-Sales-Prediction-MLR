# Sales Prediction using Multiple Linear Regression (Advertising Dataset)

This project predicts **Sales** based on advertising budgets using **Multiple Linear Regression**.

## Dataset
Download link: [Advertising Budget and Sales](https://www.kaggle.com/datasets/yasserh/advertising-sales-dataset?resource=download)

Features (inputs):
- TV budget
- Radio budget
- Newspaper budget

Target (output):
- Sales

## Project Structure
```text
Marketing-Sales-Prediction-MLR/
│
├─ data/
│  ├─ raw/
│  │  └─ Advertising Budget and Sales.csv
│
├─ notebooks/
│  └─ marketing-sales-prediction-mlr.ipynb
│
├─ models/
│  └─ linear_regression_model.joblib
│
├─ reports/
│  ├─ figures/
│  └─ summary.md
│
└─ README.md
```

## What the Notebook Does

- Load dataset

- Clean column names + remove unwanted columns (e.g., Unnamed: 0)

- Exploratory Data Analysis (histograms, scatter plots, correlation heatmap)

- Train/Test split

- Train Multiple Linear Regression model

- Evaluate (MAE, MSE, RMSE, R²)

- Diagnostics (residual plot)

- Cross-validation (R²)

- Save model (joblib) and test on new sample input

### Requirements

Install these Python packages:

- numpy

- pandas

- matplotlib

- scikit-learn

- joblib

#### Install
``` text
pip install numpy pandas matplotlib scikit-learn joblib 
```

### How to Run

- Put the dataset in: *data/raw/Advertising Budget and Sales.csv*

- Open the notebook: *notebooks/marketing-sales-prediction-mlr.ipynb*

- Run cells top-to-bottom.


***Notes:***

Linear Regression assumes: linear relationships, independent errors, and no extreme multicollinearity.
