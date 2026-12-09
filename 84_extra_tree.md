# 84-Extra-Tree

## Theory

Extra Trees (Extremely Randomized Trees) is an ensemble learning algorithm that builds multiple unpruned decision trees and combines their predictions (by majority voting for classification) to improve accuracy and control overfitting. Unlike Random Forests, which find the optimal split threshold for each feature, Extra Trees selects split points completely at random, making it faster to train and adding extra variance reduction.

In this example, the Extra Trees Classifier uses passenger features from the Titanic dataset (`Pclass`, `Gender`, `Age`, `SibSp`, `Parch`, and `Fare`) to predict the target `Result` category (`S`, `C`, or `Q`).

## Python Code

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.ensemble import ExtraTreesClassifier
from sklearn.metrics import accuracy_score, classification_report

# Read data
df = pd.read_csv("titanic_dataset.csv")

# Convert text to numbers
df["Gender"] = df["Gender"].map({"male": 0, "female": 1})
df["Result"] = df["Result"].map({"S": 0, "C": 1, "Q": 2})  # Result is the target

# Fill empty values with 0
df = df.fillna(0)

# Features and target
X = df[["Pclass", "Gender", "Age", "SibSp", "Parch", "Fare"]]
y = df["Result"]

# Split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Train Extra Trees Classifier
model = ExtraTreesClassifier()
model.fit(X_train, y_train)

# Predict
y_pred = model.predict(X_test)

# Results
print("Accuracy:", accuracy_score(y_test, y_pred))
print(classification_report(y_test, y_pred))

# Predict new passenger
new = pd.DataFrame([[3, 1, 25, 0, 0, 7.25]], columns=["Pclass", "Gender", "Age", "SibSp", "Parch", "Fare"])
print("Predicted Result:", model.predict(new)[0])
```

## How It Works

- `pd.read_csv("titanic_dataset.csv")` loads the Titanic dataset.
- `map()` converts categorical text values for `Gender` and `Result` into numeric labels.
- `fillna(0)` replaces any missing values in the dataset with zero.
- `X` holds the passenger features (`Pclass`, `Gender`, `Age`, `SibSp`, `Parch`, `Fare`), while `y` holds the encoded `Result` target.
- `train_test_split()` splits the data into 80% training and 20% testing sets.
- `ExtraTreesClassifier()` initializes the Extra Trees model.
- `fit()` trains the ensemble of randomized decision trees on the training data.
- `accuracy_score()` evaluates overall prediction accuracy on the test set.
- `classification_report()` provides precision, recall, F1-score, and support for each class.
- The final `DataFrame` supplies a sample passenger's details to predict their `Result`.