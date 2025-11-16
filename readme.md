## 📘 Student Performance Analysis & Modeling

This notebook analyzes StudentsPerformance.csv and builds a model to predict student performance from demographic and educational features.

### 📂 Project Overview
- Data loading & exploration
    - Read StudentsPerformance.csv and inspect head/shape/descriptive stats
- Data cleaning & preprocessing
    - Handle missing values, encode categorical variables, compute mean score
- Exploratory Data Analysis (EDA)
    - Visualize distributions and relationships with seaborn/matplotlib
- Modeling & evaluation
    - Train/test split, train a classifier, and evaluate with confusion matrix and classification report

Example: load dataset
```python
import pandas as pd
df = pd.read_csv("StudentsPerformance.csv")
df.head()
```

Displays head, shape, and descriptive statistics

Data cleaning & preprocessing

Computes a mean score from math, reading, and writing scores

Drops the original individual score columns

Exploratory Data Analysis (EDA)

Uses seaborn and matplotlib visualizations

Grid-style aesthetic (sns.set_style('darkgrid'))

Train–test split

Separates features (X) and target (y)

Uses train_test_split with test_size=0.2

Modeling

Trains a Logistic Regression classifier

Uses liblinear solver

Evaluates model with:

Confusion Matrix

Classification Report

🧠 Model

The model predicts whether a student belongs to a certain performance class (based on transformed mean score), using demographic inputs such as:

Gender

Lunch type

Test preparation course

Parental level of education

Race/Ethnicity

📦 Dependencies

Core libraries used:

pandas
numpy
matplotlib
seaborn
scikit-learn

▶️ How to Run

Install required libraries:

pip install pandas numpy matplotlib seaborn scikit-learn


Place StudentsPerformance.csv in the same directory.

Run the notebook:

jupyter notebook

📈 Results

The output includes:

EDA plots

Cleaned dataset

Logistic Regression model performance

Classification metrics