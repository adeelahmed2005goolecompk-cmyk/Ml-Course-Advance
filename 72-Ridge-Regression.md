# 72-Ridge-Regression

## Theory

Ridge Regression is a linear regression technique that uses **L2 regularization** to reduce the impact of large model coefficients. It helps control overfitting, especially when input features are strongly related to one another.

In this example, the model learns to predict a house's price using its size, number of bathrooms, number of bedrooms, and whether it has a basement.

## Python Code

```python
import pandas as pd
from sklearn.linear_model import Ridge

# Load the dataset
df = pd.read_csv("house_prices.csv")

# Select input features and target
X = df[["Size", "Bathroom", "Bedroom", "Basement"]]
y = df["Price"]

# Create and train the Ridge Regression model
model = Ridge()
model.fit(X, y)

# Predict the price of a new house
new_house = [[2800, 3, 4, 1]]
price = model.predict(new_house)

print("Predicted House Price:", price[0])
```

## How It Works

- `X` contains the house features used for prediction.
- `y` contains the actual house prices the model learns from.
- `Ridge()` creates the Ridge Regression model.
- `fit(X, y)` trains the model on the dataset.
- `predict()` estimates the price for a new house with the supplied feature values.
