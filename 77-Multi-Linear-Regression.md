# 77-Multi-Linear-Regression

## Theory

Multiple Linear Regression is a supervised machine learning algorithm used to predict a target value using **two or more input features**. It learns the relationship between the input variables and the target variable.

In this example, the model uses a student's Physics, Chemistry, and Math marks to predict whether the student passes or fails. The result is converted into numeric values: Pass = 1 and Fail = 0.

## Python Code

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score

# Read data
df = pd.read_csv("data.csv")

# Convert text categories into numbers
if "Gender" in df.columns:
    df["Gender"] = df["Gender"].map({"male": 0, "female": 1})
df["Result"] = df["Result"].map({"Pass": 1, "Fail": 0})

# Fill missing values with 0
df = df.fillna(0)

# Features and target
X = df[["Physics", "Chemistry", "Math"]]
y = df["Result"]

# Check the number of rows
print("Total rows:", len(df))

# Split data into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Train the model
model = LinearRegression()
model.fit(X_train, y_train)

# Make predictions
y_pred = model.predict(X_test)

# Evaluate the model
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

- `pd.read_csv()` loads the dataset.
- `map()` converts the text categories into numeric values.
- `fillna(0)` replaces missing values with zero.
- `X` contains the three subject marks, while `y` contains the encoded result.
- `train_test_split()` divides the data into training and testing sets.
- `LinearRegression()` creates the regression model, and `fit()` trains it.
- `mean_squared_error()` and `r2_score()` measure model performance.
- The final DataFrame supplies marks for a new student's prediction.
