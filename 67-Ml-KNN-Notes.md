# K-Nearest Neighbors (KNN)

## 1. Introduction

K-Nearest Neighbors (KNN) is a supervised machine learning algorithm used for classification and regression. It predicts the class of a new data point by finding the **K closest data points** in the training dataset.

For classification, KNN assigns the class that appears most frequently among the nearest neighbors.

## 2. How KNN Works

1. Choose the value of `K`.
2. Calculate the distance between the new data point and training data.
3. Find the K nearest neighbors.
4. Predict the most common class among those neighbors.

### Choosing K

- **Small K:** More sensitive to noise and outliers.
- **Large K:** Produces smoother predictions but may miss local patterns.
- The best K depends on the dataset and should be tested.

## 3. Importing Libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.model_selection import train_test_split
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.impute import SimpleImputer
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import (
    accuracy_score,
    precision_score,
    recall_score,
    f1_score,
    confusion_matrix,
    classification_report
)
```

These libraries are used for data handling, visualization, preprocessing, model training, and evaluation.

## 4. Loading and Inspecting Data

```python
df = pd.read_csv("titanic_dataset.csv")

print(df.head())
print(df.shape)
print(df.columns)
print(df.dtypes)
print(df.isnull().sum())
print(df.duplicated().sum())
print(df.describe(include="all").T)
```

Data inspection helps understand the dataset, identify missing values, check data types, and find duplicate records.

## 5. Data Preprocessing

Data preprocessing prepares raw data for machine learning. It includes cleaning column names, handling missing values, removing duplicates, and converting categorical data into numerical form.

### Removing Duplicates

```python
df = df.drop_duplicates().reset_index(drop=True)
```

### Selecting the Target

The target is the output the model learns to predict. In a churn dataset, `0` can represent a customer who stays and `1` a customer who churns.

```python
target = "Churn"

df[target] = (
    df[target]
    .astype(str)
    .str.strip()
    .str.lower()
    .map({"yes": 1, "no": 0})
)

df = df.dropna(subset=[target])

y = df[target].astype(int)
X = df.drop(columns=[target])
```

## 6. Feature Types

- **Numerical features:** Values represented by numbers, such as age or monthly charges.
- **Categorical features:** Groups or labels, such as contract type or payment method.

```python
numeric_features = X.select_dtypes(
    include=np.number
).columns.tolist()

categorical_features = X.select_dtypes(
    exclude=np.number
).columns.tolist()
```

## 7. Train-Test Split

The dataset is divided into training and testing sets. The training set teaches the model, while the testing set checks its performance on unseen data.

```python
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.20,
    random_state=42,
    stratify=y
)
```

Here, 80% of the data is used for training and 20% for testing.

## 8. Feature Scaling and Encoding

KNN uses distances to find neighboring data points. Therefore, numerical features should be scaled so that features with larger ranges do not dominate distance calculations.

**StandardScaler** standardizes numerical values. **OneHotEncoder** converts categorical values into numerical columns.

```python
numeric_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler())
])

categorical_pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="most_frequent")),
    ("encoder", OneHotEncoder(
        handle_unknown="ignore",
        sparse_output=False
    ))
])
```

A `ColumnTransformer` applies the correct preprocessing steps to each feature type.

```python
preprocessor = ColumnTransformer([
    ("numeric", numeric_pipeline, numeric_features),
    ("categorical", categorical_pipeline, categorical_features)
])
```

## 9. Training the KNN Model

`KNeighborsClassifier` is the Scikit-learn implementation of KNN classification. The parameter `n_neighbors=5` means the model considers the five nearest neighbors when predicting a class.

```python
knn_model = Pipeline([
    ("preprocessor", preprocessor),
    ("knn", KNeighborsClassifier(n_neighbors=5))
])

knn_model.fit(X_train, y_train)

y_pred = knn_model.predict(X_test)
```

A `Pipeline` combines preprocessing and model training into one workflow.

## 10. Model Evaluation

Model evaluation measures how well the model predicts the correct classes.

### Accuracy

The percentage of all predictions that are correct.

```python
accuracy = accuracy_score(y_test, y_pred)
```

### Precision

Measures how many predicted positive cases are actually positive.

```python
precision = precision_score(
    y_test, y_pred, zero_division=0
)
```

### Recall

Measures how many actual positive cases the model correctly identifies.

```python
recall = recall_score(
    y_test, y_pred, zero_division=0
)
```

### F1 Score

The harmonic mean of precision and recall. It balances both metrics.

```python
f1 = f1_score(
    y_test, y_pred, zero_division=0
)
```

### Classification Report

```python
print(classification_report(
    y_test,
    y_pred,
    zero_division=0
))
```

### Confusion Matrix

A confusion matrix compares actual classes with predicted classes. It shows true positives, true negatives, false positives, and false negatives.

```python
cm = confusion_matrix(y_test, y_pred)

sns.heatmap(
    cm,
    annot=True,
    fmt="d",
    cmap="Blues"
)
plt.xlabel("Predicted")
plt.ylabel("Actual")
plt.show()
```

## 11. Hyperparameter Tuning

Hyperparameter tuning means testing different model settings to find a value that gives better performance. In KNN, the main parameter to test is `K`, the number of neighbors.

```python
k_values = [1, 3, 5, 7, 9, 11, 15, 21, 31]

results = []

for k in k_values:
    model = Pipeline([
        ("preprocessor", preprocessor),
        ("knn", KNeighborsClassifier(n_neighbors=k))
    ])

    model.fit(X_train, y_train)
    predictions = model.predict(X_test)

    results.append({
        "K": k,
        "Accuracy": accuracy_score(y_test, predictions),
        "Precision": precision_score(
            y_test, predictions, zero_division=0
        ),
        "Recall": recall_score(
            y_test, predictions, zero_division=0
        ),
        "F1": f1_score(
            y_test, predictions, zero_division=0
        )
    })

results_df = pd.DataFrame(results)
print(results_df)
```

The best K in this example is selected using the highest F1 score:

```python
best_k = int(
    results_df.loc[results_df["F1"].idxmax(), "K"]
)
```

**Note:** The supplied script compares K values using the test set. A better evaluation practice is to use a validation set or cross-validation for selecting K, then keep the test set for the final evaluation.

## 12. Final Model

After selecting the best K, the final model is trained using that value.

```python
final_model = Pipeline([
    ("preprocessor", preprocessor),
    ("knn", KNeighborsClassifier(n_neighbors=best_k))
])

final_model.fit(X_train, y_train)

final_pred = final_model.predict(X_test)

print("Accuracy:", accuracy_score(y_test, final_pred))
print("Precision:", precision_score(
    y_test, final_pred, zero_division=0
))
print("Recall:", recall_score(
    y_test, final_pred, zero_division=0
))
print("F1 Score:", f1_score(
    y_test, final_pred, zero_division=0
))
```

## 13. Advantages and Disadvantages

### Advantages
- Simple and easy to understand.
- Can be used for classification and regression.
- Does not require a complex training process.

### Disadvantages
- Prediction can be slow on large datasets.
- Sensitive to feature scaling and irrelevant features.
- Performance depends on the choice of K and distance measure.

## 14. Project Workflow

```text
Load Dataset
     |
Inspect and Clean Data
     |
Select Features and Target
     |
Split Training and Testing Data
     |
Preprocess Numerical and Categorical Features
     |
Train KNN Model
     |
Evaluate Model
     |
Tune K
     |
Train Final Model
```
