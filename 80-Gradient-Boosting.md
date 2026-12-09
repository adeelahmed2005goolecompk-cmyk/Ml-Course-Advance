# 80-Gradient-Boosting

## Important Note

The uploaded file is named **Gradient Boosting**, but the code inside it uses **Support Vector Machine (SVM)** with `SVC`, not Gradient Boosting. The notes below explain the code that is actually present in the file.

## Theory

Support Vector Machine (SVM) is a supervised machine learning algorithm used for classification and regression. For classification, it finds a decision boundary (hyperplane) that separates classes while aiming to maximize the margin between them.

In this example, the SVM classifier uses a student's Physics, Chemistry, Math marks, and Gender to predict whether the student passes or fails.

## Python Code

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.svm import SVC
from sklearn.metrics import accuracy_score, classification_report

# Read data
df = pd.read_csv("data2.csv")

# Convert text categories into numbers
df["Gender"] = df["Gender"].map({"male": 0, "female": 1})
df["Result"] = df["Result"].map({"Pass": 1, "Fail": 0})

# Fill missing values with 0
df = df.fillna(0)

# Features and target
X = df[["Physics", "Chemistry", "Math", "Gender"]]
y = df["Result"]

# Split data into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Train the SVM classifier
model = SVC()
model.fit(X_train, y_train)

# Make predictions
y_pred = model.predict(X_test)

# Evaluate the model
print("Accuracy:", accuracy_score(y_test, y_pred))
print(classification_report(y_test, y_pred))

# Predict the result for a new student
new = pd.DataFrame(
    [[85, 90, 88, 1]],
    columns=["Physics", "Chemistry", "Math", "Gender"]
)
print("Predicted Result:", model.predict(new)[0])
```

## How It Works

- `map()` converts Gender and Result categories into numeric values.
- `fillna(0)` replaces missing values with zero.
- `X` contains the student's marks and gender, while `y` contains the encoded result.
- `train_test_split()` divides the dataset into training and testing sets.
- `SVC()` creates the Support Vector Classifier.
- `fit()` trains the model using the training data.
- `accuracy_score()` calculates the proportion of correct predictions.
- `classification_report()` displays precision, recall, F1-score, and support.
- The final DataFrame supplies information for a new student's classification.
