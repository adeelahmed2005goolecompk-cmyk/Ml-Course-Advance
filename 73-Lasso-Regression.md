# 73-Lasso-Regression

## Theory

Lasso Regression is a linear regression technique that uses **L1 regularization**. It helps reduce overfitting by penalizing large coefficients and can make some coefficients exactly zero, which may help select the most useful features.

In this example, a Lasso model uses passenger information from the Titanic dataset to predict the passenger's fare.

## Python Code

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import Lasso
from sklearn.metrics import mean_squared_error, r2_score

# Read data
df = pd.read_csv("titanic_dataset.csv")

# Delete rows with missing values
df = df.dropna()

# Convert Gender to numbers
df["Gender"] = df["Gender"].map({"male": 0, "female": 1})

# Features and target
X = df[["Pclass", "Gender", "Age", "SibSp", "Parch"]]
y = df["Fare"]

# Split data into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Train the Lasso model
model = Lasso()
model.fit(X_train, y_train)

# Make predictions
y_pred = model.predict(X_test)

# Evaluate the model
print("MSE:", mean_squared_error(y_test, y_pred))
print("R2 Score:", r2_score(y_test, y_pred))

# Predict the fare for a new passenger
new = pd.DataFrame(
    [[3, 1, 25, 0, 0]],
    columns=["Pclass", "Gender", "Age", "SibSp", "Parch"]
)
print("Predicted Fare:", model.predict(new)[0])
```

## How It Works

- `dropna()` removes rows containing missing values.
- `map()` converts gender categories into numeric values: male = 0 and female = 1.
- `X` contains passenger features, while `y` contains the fare to predict.
- `train_test_split()` separates the data into training and testing sets.
- `Lasso()` creates the Lasso Regression model, and `fit()` trains it.
- `mean_squared_error()` measures the average squared prediction error.
- `r2_score()` measures how well the model explains variation in the target values.
- The final DataFrame provides the passenger details used for a new fare prediction.
