# 79-Logistic-Linear-Regression

## Important Note

The uploaded file is named **Logistic Linear Regression**, but the code inside it uses **Gaussian Naive Bayes** (`GaussianNB`), not Logistic Regression. The notes below explain the code that is actually present in the file.

## Theory

Gaussian Naive Bayes is a supervised machine learning algorithm used for **classification**. It applies Bayes' theorem and assumes that features are conditionally independent given the class. It models continuous feature values using a Gaussian (normal) distribution.

In this example, the model uses a student's Physics, Chemistry, and Math marks to classify the student's result as Pass or Fail. The result is encoded as Pass = 1 and Fail = 0.

## Python Code

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import GaussianNB
from sklearn.metrics import accuracy_score, classification_report

# Read data
df = pd.read_csv("data.csv")

# Drop rows with missing values
df = df.dropna()

# Convert Result categories into numbers
df["Result"] = df["Result"].map({"Pass": 1, "Fail": 0})

# Features and target
X = df[["Physics", "Chemistry", "Math"]]
y = df["Result"]

# Split data into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Train the Gaussian Naive Bayes classifier
model = GaussianNB()
model.fit(X_train, y_train)

# Make predictions
y_pred = model.predict(X_test)

# Evaluate the model
print("Accuracy:", accuracy_score(y_test, y_pred))
print(classification_report(y_test, y_pred))

# Predict the result for a new student
new = pd.DataFrame(
    [[85, 90, 88]],
    columns=["Physics", "Chemistry", "Math"]
)
print("Predicted Result:", model.predict(new)[0])
```

## How It Works

- `dropna()` removes rows containing missing values.
- `map()` converts `Pass` to `1` and `Fail` to `0`.
- `X` contains the subject marks, while `y` contains the student's result.
- `train_test_split()` divides the dataset into training and testing sets.
- `GaussianNB()` creates the Gaussian Naive Bayes classifier.
- `fit()` trains the classifier using the training data.
- `accuracy_score()` calculates the proportion of correct predictions.
- `classification_report()` displays precision, recall, F1-score, and support.
- The final DataFrame supplies marks for a new student's classification.
