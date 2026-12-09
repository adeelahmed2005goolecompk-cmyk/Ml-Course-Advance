# 96-SGD-classifier

## Theory

Stochastic Gradient Descent (SGD) Classifier is an efficient, linear supervised learning algorithm that optimizes a loss function (such as hinge loss for linear SVM or log-loss for logistic regression) using stochastic gradient descent. Instead of computing gradients over the entire dataset at every iteration, SGD updates model weights incrementally using one sample (or a small mini-batch) at a time, making it fast and well-suited for large-scale datasets. Because gradient descent is sensitive to feature magnitudes, scaling the input features beforehand is essential for proper convergence.

In this example, the SGD Classifier uses house attributes (`Size`, `Bedroom`, `Bathroom`, `Guestroom`, `Stories`, and `Parking`) from `house_prices.csv` to classify whether a house is expensive (`Price > 5,000,000`) or cheap.

## Python Code

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import SGDClassifier
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import accuracy_score, classification_report

# Read data
df = pd.read_csv("house_prices.csv")

# Convert text to numbers
df["Furnishing Status"] = df["Furnishing Status"].map({
    "furnished": 2,
    "semi-furnished": 1,
    "unfurnished": 0
})

# Create target (1 if price > 5 million, else 0)
df["Price_Class"] = (df["Price"] > 5000000).astype(int)

# Features and target
X = df[["Size", "Bedroom", "Bathroom", "Guestroom", "Stories", "Parking"]]
y = df["Price_Class"]

# Scale features
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# Split
X_train, X_test, y_train, y_test = train_test_split(X_scaled, y, test_size=0.2, random_state=42)

# Train SGD Classifier
model = SGDClassifier(random_state=42)
model.fit(X_train, y_train)

# Predict
y_pred = model.predict(X_test)

# Results
print("Accuracy:", accuracy_score(y_test, y_pred))
print(classification_report(y_test, y_pred))

# Predict new house
new = scaler.transform([[7500, 4, 2, 0, 3, 2]])
print("Predicted Class (1=Expensive, 0=Cheap):", model.predict(new)[0])
```

## How It Works

* `pd.read_csv("house_prices.csv")` loads the housing dataset.
* `map()` converts categorical `Furnishing Status` text labels into numeric values.
* `(df["Price"] > 5000000).astype(int)` creates a binary target column `Price_Class` (`1` for expensive houses over 5 million, `0` otherwise).
* `X` selects the input features (`Size`, `Bedroom`, `Bathroom`, `Guestroom`, `Stories`, `Parking`), while `y` holds the binary target `Price_Class`.
* `StandardScaler()` standardizes the features so gradient descent steps converge smoothly across all variables.
* `train_test_split()` divides the scaled dataset into 80% training and 20% testing sets.
* `SGDClassifier(random_state=42)` initializes the linear classifier trained via Stochastic Gradient Descent.
* `fit()` trains the model on the training data.
* `accuracy_score()` and `classification_report()` evaluate the model's accuracy, precision, recall, and F1-score on the test set.
* `scaler.transform()` scales a new house's features before `model.predict()` classifies it as `1` (Expensive) or `0` (Cheap).