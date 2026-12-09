# 98-cross-validation

## Theory

**Cross-Validation** is a statistical resampling technique used to evaluate the generalization performance of machine learning models on unseen data and prevent overfitting. Instead of relying on a single train-test split—which can be sensitive to how the data happens to be divided—**$K$-Fold Cross-Validation** splits the dataset into $K$ equal-sized subsets (folds). The model is trained on $K - 1$ folds and evaluated on the remaining fold. This process repeats $K$ times so that every fold serves as the validation set once, and the final performance metric is averaged across all $K$ runs.

In this example, 5-fold cross-validation (`cv=5`) is used to compare multiple algorithms across two tasks:
1. **Classification:** Evaluates **Logistic Regression**, **Decision Tree**, and **K-Nearest Neighbors (KNN)** on the Iris dataset using **Accuracy**.
2. **Regression:** Evaluates **Linear Regression**, **Decision Tree**, and **K-Nearest Neighbors (KNN)** on the Diabetes dataset using the **$R^2$ (Coefficient of Determination)** score.

## Python Code

```python
import pandas as pd

from sklearn.model_selection import cross_val_score
from sklearn.linear_model import LinearRegression, LogisticRegression
from sklearn.tree import DecisionTreeRegressor, DecisionTreeClassifier
from sklearn.neighbors import KNeighborsRegressor, KNeighborsClassifier
from sklearn.datasets import load_iris, load_diabetes


# ============================================================
# 1. CLASSIFICATION DATASET
# ============================================================

iris = load_iris()

X = iris.data
y = iris.target

models = {
    "Logistic Regression": LogisticRegression(max_iter=1000),
    "Decision Tree": DecisionTreeClassifier(random_state=42),
    "KNN": KNeighborsClassifier()
}

print("=" * 60)
print("CLASSIFICATION - 5 FOLD CROSS VALIDATION")
print("=" * 60)

for name, model in models.items():

    scores = cross_val_score(
        model,
        X,
        y,
        cv=5,
        scoring="accuracy"
    )

    print(f"\n{name}")
    print("Scores:", scores)
    print("Average Accuracy:", scores.mean())


# ============================================================
# 2. REGRESSION DATASET
# ============================================================

diabetes = load_diabetes()

X = diabetes.data
y = diabetes.target

models = {
    "Linear Regression": LinearRegression(),
    "Decision Tree": DecisionTreeRegressor(random_state=42),
    "KNN": KNeighborsRegressor()
}

print("\n")
print("=" * 60)
print("REGRESSION - 5 FOLD CROSS VALIDATION")
print("=" * 60)

for name, model in models.items():

    scores = cross_val_score(
        model,
        X,
        y,
        cv=5,
        scoring="r2"
    )

    print(f"\n{name}")
    print("R2 Scores:", scores)
    print("Average R2:", scores.mean())
```

## How It Works

* `load_iris()` and `load_diabetes()` load Scikit-Learn's built-in classification and regression datasets, separating features (`X`) and targets (`y`).
* `models` dictionaries store multiple classifier and regressor instances (`LogisticRegression`, `LinearRegression`, `DecisionTreeClassifier`, `DecisionTreeRegressor`, `KNeighborsClassifier`, `KNeighborsRegressor`) for side-by-side comparison.
* `cross_val_score(model, X, y, cv=5, scoring=...)` automatically splits the data into 5 folds, trains and evaluates each model 5 times, and returns an array of 5 validation scores.
* `scoring="accuracy"` measures the proportion of correct class predictions for the Iris classification models, while `scoring="r2"` measures the variance explained by the Diabetes regression models.
* `scores.mean()` computes the average performance across all 5 folds to provide a reliable benchmark for each algorithm.