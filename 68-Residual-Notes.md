# Residual Analysis in Linear Regression

## 1. Introduction

A **residual** is the difference between an actual value and the value predicted by a machine learning model.

Residual analysis is used to understand how well a regression model performs and to identify patterns in its prediction errors.

\[
Residual = Actual\ Value - Predicted\ Value
\]

A residual close to zero means the prediction is close to the actual value.

## 2. Importing Libraries

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error
```

These libraries are used for data handling, splitting the dataset, training a linear regression model, plotting residuals, and measuring prediction error.

## 3. Loading the Dataset

```python
df = pd.read_csv("data2.csv")
print(df)
```

Pandas loads the CSV dataset into a DataFrame so it can be prepared for model training.

## 4. Linear Regression Model

**Linear Regression** is a supervised machine learning algorithm used to predict continuous numerical values. It models the relationship between input features and a target variable by fitting a line that minimizes the sum of squared errors.

```python
model = LinearRegression()

model.fit(X_train, y_train)

y_pred = model.predict(X_test)
```

- `fit()` trains the model using the training data.
- `predict()` generates predictions for the test data.
- `X_train`, `X_test`, `y_train`, and `y_test` must be prepared before this step.

## 5. Calculating Residuals

Residuals show the difference between actual test values and predicted values.

```python
residuals = y_test - y_pred

print(residuals)
```

- **Positive residual:** The actual value is greater than the prediction.
- **Negative residual:** The prediction is greater than the actual value.
- **Zero residual:** The prediction exactly matches the actual value.

## 6. Residual Plot

A residual plot is a scatter plot that displays predicted values on the x-axis and residuals on the y-axis. It helps check whether the model's errors follow a pattern.

```python
plt.scatter(y_pred, residuals)

plt.axhline(0)

plt.xlabel("Predicted Values")
plt.ylabel("Residuals")

plt.show()
```

### Interpreting the Plot

- **Random scatter around zero:** Often indicates that a linear model is suitable.
- **Curved pattern:** May indicate a non-linear relationship that the model has not captured.
- **Increasing or decreasing spread:** May indicate non-constant error variance.
- **Large residuals:** May point to observations the model predicts poorly.

## 7. Mean Squared Error (MSE)

Mean Squared Error measures the average squared difference between actual and predicted values. A lower MSE generally indicates smaller prediction errors.

```python
mse = mean_squared_error(y_test, y_pred)

print("Mean Squared Error:", mse)
```

## 8. Important Note About the Uploaded Code

The uploaded script contains this line:

```python
residuals = y_test, - y_pred
```

This does not calculate residuals correctly; it creates a tuple. The intended calculation is:

```python
residuals = y_test - y_pred
```

Also, residuals are calculated before the model is fitted and predictions are generated in the uploaded script. Move the residual calculation after `model.predict(X_test)`. The script also needs the train-test split and feature/target definitions before using `X_train`, `X_test`, `y_train`, and `y_test`.

## 9. Summary

Residual analysis helps evaluate regression predictions by examining the differences between actual and predicted values. A residual plot can reveal patterns in errors that a single evaluation metric may not show.
