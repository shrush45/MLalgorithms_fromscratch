# Machine Learning Algorithms from Scratch

## Overview

This repository contains my implementations of Machine Learning algorithms from scratch using Python and NumPy, without relying on machine learning libraries such as scikit-learn for model development.

The goal of this project is to understand the mathematical concepts and implementation details behind each algorithm rather than simply using pre-built libraries.

As I continue learning Machine Learning, I will keep adding more algorithms to this repository.

---

## Algorithms Implemented

| Algorithm                          | Status        |
| ---------------------------------- | ------------- |
| Linear Regression                  | ✅ Completed   |
| Logistic Regression                | ⏳ Coming Soon |
| K-Nearest Neighbors (KNN)          | ⏳ Coming Soon |
| Decision Tree                      | ⏳ Coming Soon |
| Random Forest                      | ⏳ Coming Soon |
| Naive Bayes                        | ⏳ Coming Soon |
| Support Vector Machine (SVM)       | ⏳ Coming Soon |
| K-Means Clustering                 | ⏳ Coming Soon |
| Principal Component Analysis (PCA) | ⏳ Coming Soon |

---

## Linear Regression

### Features

* Implemented Linear Regression from scratch
* Computed Mean of X and Y
* Calculated Variance and Covariance manually
* Computed Slope (m) and Intercept (b)
* Predicted new values using the regression equation
* Visualized the regression line using Matplotlib and Seaborn

### Formula Used

Slope:

m = sum of product of deviations / Sum of square of deviations for X

Intercept:

b = Mean(Y) − m × Mean(X)

Prediction:

Y = mX + b

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Repository Structure

```
MLalgorithms_fromscratch/
│
├── LR_from_scratch/
│   ├── LR_ml.ipynb
│   ├── pizza_price_predict.csv
│   └── requirements.txt
│
├── LogisticRegression/
├── DecisionTree/
├── RandomForest/
├── KNN/
├── SVM/
└── README.md
```

---

## Future Work

* Implement each algorithm from scratch
* Compare results with scikit-learn implementations
* Add mathematical explanations
* Add evaluation metrics
* Include real-world datasets
* Improve visualizations

---

## Author

**Shrushti Salunke**

Learning Machine Learning by implementing algorithms from first principles using Python.
