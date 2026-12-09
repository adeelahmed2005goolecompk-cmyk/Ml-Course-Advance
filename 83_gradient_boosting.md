# 79-Gradient-Boosting

## Theory

Gradient Boosting is an ensemble machine learning technique that builds models sequentially, where each new model attempts to correct the residual errors made by the previous models using gradient descent optimization. This iterative process combines many weak learners (typically decision trees) into a strong predictive model.

In this example, the script uses a student's Physics, Chemistry, and Math marks, along with Gender, to predict whether the student passes or fails. *(Note: The current script implements `SVC` from Scikit-Learn.)*

## Python Code

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.svm import SVC
from sklearn.metrics import accuracy_score, classification_report

# Read data
df = pd.read_csv("data2.csv")

# Convert text to numbers
df["Gender"] = df["Gender"].map({"male": 0, "female": 1})
df["Result"] = df["Result"].map({"Pass": 1, "Fail": 0})

# Fill empty values with 0
df = df.fillna(0)

# Features and target
X = df[["Physics", "Chemistry", "Math", "Gender"]]
y = df["Result"]

# Split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Train SVM
model = SVC()
model.fit(X_train, y_train)

# Predict
y_pred = model.predict(X_test)

# Results
print("Accuracy:", accuracy_score(y_test, y_pred))
print(classification_report(y_test, y_pred))

# Predict new student
new = pd.DataFrame([[85, 90, 88, 1]], columns=["Physics", "Chemistry", "Math", "Gender"])
print("Predicted Result:", model.predict(new)[0])
```

## How It Works

- `pd.read_csv("data2.csv")` loads the dataset from `data2.csv`.
- `map()` converts Gender and Result categories into numeric values.
- `fillna(0)` replaces missing values with zero.
- `X` contains the student's marks and gender, while `y` contains the encoded result.
- `train_test_split()` divides the dataset into training and testing sets.
- `SVC()` initializes the classifier model.
- `fit()` trains the model on the training data.
- `accuracy_score()` calculates the proportion of correct predictions.
- `classification_report()` displays precision, recall, F1-score, and support.
- The final DataFrame supplies information for a new student's prediction.