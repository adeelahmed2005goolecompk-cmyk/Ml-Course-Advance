# 75-Bayesian-Linear-Regression

## Important Note

Although the source file is named **Bayesian Linear Regression**, its code actually implements **Elastic Net Regression** using `ElasticNet` from scikit-learn. The notes below explain the code that is present in the file.

## Theory

Elastic Net Regression is a linear regression method that combines **L1 (Lasso)** and **L2 (Ridge)** regularization. It helps reduce overfitting by penalizing large model coefficients. The `l1_ratio` parameter controls the balance between the two types of regularization.

In this example, the model uses a student's Physics, Chemistry, and Math marks to predict the student's result.

## Python Code

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import ElasticNet
from sklearn.metrics import mean_squared_error, r2_score

# Read data
df = pd.read_csv("data.csv")

# Fill missing numeric values with column means
df = df.fillna(df.mean(numeric_only=True))

# Convert Result categories into numbers
df["Result"] = df["Result"].replace({"Pass": 1, "Fail": 0})

# Features and target
X = df[["Physics", "Chemistry", "Math"]]
y = df["Result"]

# Split data into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Train the Elastic Net model
model = ElasticNet(alpha=1.0, l1_ratio=0.5)
model.fit(X_train, y_train)

# Make predictions and evaluate the model
y_pred = model.predict(X_test)
print("MSE:", mean_squared_error(y_test, y_pred))
print("R2 Score:", r2_score(y_test, y_pred))

# Predict the result for a new student
new = pd.DataFrame(
    [[85, 90, 88]],
    columns=["Physics", "Chemistry", "Math"]
)
print("Predicted Result:", model.predict(new)[0])
```

## How It Works

- `fillna()` replaces missing numeric values with the mean of each numeric column.
- `replace()` converts `Pass` to `1` and `Fail` to `0`.
- `X` contains the subject marks, while `y` contains the encoded student result.
- `train_test_split()` separates the data into training and testing sets.
- `ElasticNet(alpha=1.0, l1_ratio=0.5)` creates a model using both L1 and L2 regularization.
- `mean_squared_error()` and `r2_score()` evaluate the model's predictions.
- The final DataFrame supplies marks for a new student's result prediction.
