# 76-XGBOOST

## Important Note

The uploaded file is named **XGBOOST**, but the code inside it uses **Elastic Net Regression**, not XGBoost. The notes below describe the code that is actually in the file.

## Theory

Elastic Net Regression is a linear regression method that combines **L1 (Lasso)** and **L2 (Ridge)** regularization. It penalizes large model coefficients to help reduce overfitting. The `l1_ratio` parameter controls the balance between L1 and L2 regularization.

In this example, the model uses a student's Physics, Chemistry, and Math marks to predict the student's result.

## Python Code

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import ElasticNet
from sklearn.metrics import mean_squared_error, r2_score

# Read data
df = pd.read_csv("data2.csv")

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
- `train_test_split()` divides the data into training and testing sets.
- `ElasticNet(alpha=1.0, l1_ratio=0.5)` creates a model using both L1 and L2 regularization.
- `mean_squared_error()` and `r2_score()` evaluate the model's predictions.
- The final DataFrame supplies marks for a new student's result prediction.
