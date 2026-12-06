# AI_Project_Titanic
# Titanic Survival Prediction Using Machine Learning

## Project Overview

This project uses Machine Learning to predict whether a passenger aboard the Titanic survived or did not survive.

The project applies Logistic Regression, a supervised Machine Learning classification algorithm, to analyze passenger information and predict survival outcomes.

The complete workflow includes data loading, data cleaning, exploratory data analysis (EDA), preprocessing, model training, prediction, and evaluation.

## Team Members

| Name | Role |
| Muhammad Arham | Team Member |
| Muhammad Afzal | Team Member |
**Section:** B  
**Instructor:** Asif Ahsan / Muhammad Ahsan

## Objectives

- Understand and explore the Titanic dataset.
- Identify important passenger features.
- Handle missing values.
- Perform Exploratory Data Analysis (EDA).
- Prepare data for Machine Learning.
- Train a Logistic Regression model.
- Predict passenger survival.
- Evaluate model performance using different metrics.

## Dataset Description

The project uses the Kaggle Titanic training dataset.

- Total Rows: 891
- Total Columns: 12
- Target Variable: `Survived`

### Dataset Features

| Feature | Description |
|---|---|
| PassengerId | Passenger identification |
| Survived | Survival status |
| Pclass | Passenger class |
| Name | Passenger name |
| Sex | Passenger gender |
| Age | Passenger age |
| SibSp | Siblings/spouses aboard |
| Parch | Parents/children aboard |
| Ticket | Ticket number |
| Fare | Ticket fare |
| Cabin | Cabin information |
| Embarked | Port of embarkation |

**Target values:**
- 0 = Not Survived
- 1 = Survived

Dataset Source: [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic/data)

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Data Preprocessing

The following preprocessing steps were performed:

1. Checked missing values.
2. Handled missing Age values using median imputation.
3. Handled missing Embarked values using mode imputation.
4. Converted categorical variables using One-Hot Encoding.
5. Prepared selected features for model training.
6. Used a preprocessing and Logistic Regression pipeline.

### Selected Features

- Pclass
- Sex
- Age
- SibSp
- Parch
- Fare
- Embarked

## Machine Learning Algorithm

**Logistic Regression**

Logistic Regression was selected because this project is a binary classification problem.

The model predicts whether a passenger survived based on the selected passenger characteristics.

## Train-Test Split

The dataset was divided into:

- Training Data: 80% (712 rows)
- Testing Data: 20% (179 rows)

Stratification was used to maintain approximately the same class distribution in both sets.

## Model Performance

The Logistic Regression model achieved the following results:

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 80.45% |
| ROC-AUC | 0.8437 |

### Confusion Matrix

```text
[[98 12]
 [23 46]]
```

| Metric | Value |
|---|---:|
| True Negatives | 98 |
| False Positives | 12 |
| False Negatives | 23 |
| True Positives | 46 |

### Classification Report

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Not Survived | 0.81 | 0.89 | 0.85 |
| Survived | 0.79 | 0.67 | 0.72 |

## Exploratory Data Analysis

The project includes visualizations such as:

- Age Distribution
- Fare Distribution
- Survival Distribution
- Passenger Class Analysis
- Correlation Heatmap
- Confusion Matrix
- ROC Curve
- Logistic Regression Coefficients

### Run Using Google Colab

[Open Google Colab](https://colab.research.google.com/)

## Limitations

- The dataset contains only 891 passenger records.
- Some passenger information is missing.
- Logistic Regression may not capture complex relationships.
- The model can make incorrect predictions.
- Results may vary with different train-test splits.

## Future Improvements

- Compare Logistic Regression with Random Forest and Decision Tree.
- Apply hyperparameter tuning.
- Perform cross-validation.
- Introduce additional engineered features.
- Experiment with advanced classification algorithms.

## Conclusion

This project demonstrates a complete Machine Learning workflow using the Titanic dataset.

The Logistic Regression model achieved 80.45% accuracy and a ROC-AUC score of 0.8437.

The results demonstrate that passenger characteristics provide useful information for predicting survival. However, predictions are statistical estimates and are not guaranteed to be correct.

---
