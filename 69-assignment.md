# 69-assignment

## 1. LightGBM Regression

**LightGBM (Light Gradient Boosting Machine)** is a gradient boosting algorithm that builds decision trees sequentially. Each new tree helps reduce the errors made by the previous trees. It is designed to train efficiently and can be used for regression and classification.

### Code

```python
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from lightgbm import LGBMRegressor
import pandas as pd

df = pd.read_csv("data.csv")
print(df)

X = df[["StudentID", "Physics", "Math", "Age", "Attendance", "English"]]
y = df["Chemistry"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=0
)

model = LGBMRegressor(random_state=0)
model.fit(X_train, y_train)

y_pred = model.predict(X_test)

print("\nPredicted Values:")
print(y_pred)

plt.scatter(y_test, y_pred)
plt.xlabel("Actual Chemistry")
plt.ylabel("Predicted Chemistry")
plt.title("LightGBM Regression")
plt.show()
```

### Important Concepts

- `LGBMRegressor` is used when the target value is continuous.
- `fit()` trains the model on the training data.
- `predict()` estimates Chemistry scores for the test records.
- The scatter plot compares actual Chemistry values with predicted values. Points closer to the diagonal relationship indicate more accurate predictions.

---

## 2. CatBoost Regression

**CatBoost** is a gradient boosting algorithm based on decision trees. It is designed to work especially well with categorical features and can handle categorical data when those features are supplied correctly.

### Code

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns

from sklearn.model_selection import train_test_split
from catboost import CatBoostRegressor

df = pd.read_csv("data2.csv")
print(df)

X = df[[
    "StudentId", "Name", "Age", "Gender", "Physics",
    "Chemistry", "Math", "English", "Attendance"
]]
y = df["English"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

model = CatBoostRegressor(
    iterations=100,
    learning_rate=0.1,
    loss_function="L2",
    verbose=True
)

model.fit(X_train, y_train)

y_pred = model.predict(X_test)
print(y_pred)

plt.bar(range(len(y_pred)), y_pred)
plt.show()
```

### Important Concepts

- `iterations` sets the number of boosting iterations (trees).
- `learning_rate` controls how much each new tree contributes to the model.
- `loss_function="L2"` uses squared error as the regression loss.
- `verbose=True` displays training progress.
- CatBoost can use categorical columns, but they must be passed to the model as categorical features or handled through an appropriate preprocessing approach.

---

## 3. ElasticNet Regression

**ElasticNet Regression** is a linear regression technique that combines L1 (Lasso) and L2 (Ridge) regularization. Regularization adds a penalty to the model to help control large coefficients and reduce overfitting.

ElasticNet is useful when a dataset has many features, especially when some features are correlated.

### Code

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.linear_model import ElasticNet
import pandas as pd

df = pd.read_csv("correlation_matrix.csv")
print(df)

X = df[[
    "PassengerId", "Survived", "P class", "Name",
    "Gender", "SibSp", "parch", "Ticket", "Fare", "Cabin"
]]
y = df["Survived"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=0
)

model = ElasticNet()
model.fit(X_train, y_train)

y_pred = model.predict(X_test)
print(y_pred)
```

### Important Concepts

- **L1 regularization:** Can reduce some coefficients to zero, which can help with feature selection.
- **L2 regularization:** Shrinks coefficients to reduce their size.
- **ElasticNet:** Combines both L1 and L2 penalties.
- `alpha` controls the overall strength of regularization.
- `l1_ratio` controls the balance between L1 and L2 regularization.

---

## 4. Ridge Regression

**Ridge Regression** is a linear regression algorithm that uses L2 regularization. It adds a penalty based on the squared size of the model coefficients, helping reduce overfitting and control large coefficients.

### Code

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd

from sklearn.model_selection import train_test_split
from sklearn.linear_model import Ridge
from sklearn.metrics import mean_squared_error

df = pd.read_csv("titanic_dataset.csv")
print(df.head(10))

X = df[[
    "PassengerId", "Survived", "Pclass", "Name",
    "Gender", "Age", "SibSp", "Parch", "Fare", "Cabin"
]]
y = df["Gender"]

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=0
)

model = Ridge()
model.fit(X_train, y_train)

y_pred = model.predict(X_test)

mse = mean_squared_error(y_test, y_pred)
print("Mean Squared Error:", mse)

plt.hist(y_test)
plt.xlabel("Actual Values")
plt.ylabel("Frequency")
plt.title("Ridge Regression Histogram")
plt.show()
```

### Important Concepts

- Ridge uses L2 regularization to reduce the size of coefficients.
- `alpha` controls the strength of the penalty.
- Mean Squared Error (MSE) measures the average squared difference between actual and predicted values.
- Ridge is intended for numerical regression targets. A categorical target such as `Gender` should generally be encoded and handled with a suitable classification model instead.

---

## 5. Quick Comparison

| Algorithm | Main idea | Common use |
|---|---|---|
| LightGBM Regressor | Gradient boosting with decision trees | Efficient regression on structured data |
| CatBoost Regressor | Gradient boosting designed to handle categorical features | Regression with categorical and numerical data |
| ElasticNet | Linear regression with L1 and L2 regularization | Regression with many or correlated features |
| Ridge | Linear regression with L2 regularization | Regression where coefficient shrinkage is useful |

## 6. Notes About the Uploaded Assignment

- The original examples are written as commented-out code, so Python will not execute them until the comments are removed.
- In the CatBoost example, `X` must be selected from the DataFrame (`df[...]`), not defined as a plain list of column-name strings.
- In the ElasticNet example, the model must be created and fitted before calling `predict()`. The feature names must also match the actual dataset columns.
- In the Ridge example, the training and testing sets must be created before fitting the model. Ridge is a regression model, so the target should be a continuous numerical value rather than an unencoded category.
- The original plotting line `plt.barplot(...)` is not a Matplotlib function. The example above uses Matplotlib's `plt.bar(...)` for a bar chart.
- Check that every listed column exists in the selected CSV file before running an example.
