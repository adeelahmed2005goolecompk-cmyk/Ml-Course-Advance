# 100-preprocessing

## Theory

**Data Preprocessing** is a foundational phase in the machine learning pipeline that transforms raw, noisy, and incomplete data into a clean, structured, and machine-readable format. Because most machine learning algorithms require numerical inputs, cannot handle missing values directly, and are sensitive to differing feature scales, proper preprocessing directly determines model accuracy and convergence.

A standard end-to-end preprocessing pipeline typically includes:

1. **Handling Missing Values (Imputation):** Filling missing numerical data using robust statistics like the **median**, and replacing missing categorical values with placeholders or the **mode** (most frequent category).
2. **Encoding Categorical Data:** Converting text labels into numbers using **Label Encoding** for binary/target variables and **One-Hot Encoding** for nominal multi-class categories (avoiding artificial ordinal rankings).
3. **Feature Scaling:** Normalizing numerical features (e.g., via **Min-Max Scaling** to a $[0, 1]$ range) so features with larger magnitudes do not dominate distance- or gradient-based algorithms.
4. **Feature Selection:** Removing non-predictive identifiers or high-cardinality text columns (such as names or ticket numbers) and separating input features ($X$) from the target variable ($Y$).
5. **Data Splitting:** Partitioning the processed dataset into independent **training** and **testing** sets to evaluate generalization on unseen data without data leakage.

In this example, the script demonstrates a complete 6-step preprocessing workflow on the Titanic dataset (`titanic_data.csv` or generated sample data), even integrating an unsupervised **Mini-Batch K-Means** clustering step before performing an 80/20 train-test split.

## Python Code

```python
import numpy as np
import pandas as pd
from sklearn.cluster import MiniBatchKMeans
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import LabelEncoder, MinMaxScaler

# 1. Safe Data Loading
try:
    df = pd.read_csv("titanic_data.csv")
except FileNotFoundError:
    print("Warning: titanic_data.csv not found. Using generated sample data instead.")
    df = pd.DataFrame(
        {
            "PassengerId": range(1, 101),
            "Survived": np.random.choice([0, 1], size=100),
            "Pclass": np.random.choice([1, 2, 3], size=100),
            "Name": [f"Person_{i}" for i in range(100)],
            "Gender": np.random.choice(["male", "female"], size=100),
            "Age": [np.random.randint(1, 80) if i % 5 != 0 else np.nan for i in range(100)], # Contains missing values
            "SibSp": np.random.randint(0, 4, 100),
            "Parch": np.random.randint(0, 4, 100),
            "Ticket": [f"T_{i}" for i in range(100)],
            "Fare": [np.random.uniform(10, 300) if i % 10 != 0 else np.nan for i in range(100)], # Contains missing values
            "Cabin": np.random.choice(["A1", "B2", "C3", None], size=100),
            "Embarked": np.random.choice(["S", "C", "Q", None], size=100),
        }
    )

print("################################# Step 1: Handling Missing Values #################################")

# Fill missing numerical values with median
df["Age"] = df["Age"].fillna(df["Age"].median()).astype(int)
df["Fare"] = df["Fare"].fillna(df["Fare"].median())

# Fill missing categorical values with mode (most common value)
df["Cabin"] = df["Cabin"].fillna("Unknown")
df["Embarked"] = df["Embarked"].fillna(df["Embarked"].mode()[0])

print("Missing values after cleaning:\n", df.isnull().sum())

print("################################# Step 2: Encoding Categorical Data #################################")

le = LabelEncoder()

# Label encode target / binary columns
df["Survived"] = le.fit_transform(df["Survived"])
df["Gender"] = le.fit_transform(df["Gender"])

# One-hot encode multi-class text columns (e.g., Embarked)
df = pd.get_dummies(df, columns=["Embarked"], drop_first=True, dtype=int)

print("Gender and Survived encoded successfully.")

print("################################# Step 3: Feature Scaling #################################")

# Create scaler for numeric values
scaler = MinMaxScaler(feature_range=(0, 1))

# Scale Age and Fare
df[["Age", "Fare"]] = scaler.fit_transform(df[["Age", "Fare"]])

print("Scaled Age & Fare:\n", df[["Age", "Fare"]].head())

print("################################# Step 4: Feature Selection #################################")

# Drop non-predictive text columns (Name, Ticket, Cabin) and select features
X = df.drop(columns=["Name", "Ticket", "Cabin", "Survived"])
Y = df["Survived"]

print("Features X:\n", X.head())
print("Target Y:\n", Y.head())

print("################################# Step 5: Clustering #################################")

# Train Mini-Batch K-Means on numeric features
model = MiniBatchKMeans(n_clusters=3, batch_size=10, random_state=42)
df_clusters = model.fit_predict(X)

print("Cluster assignments (First 5):")
print(df_clusters[:5])

print("################################# Step 6: Splitting Data #################################")

X_train, X_test, y_train, y_test = train_test_split(
    X, Y, test_size=0.2, random_state=42
)

print("Training Data Features Shape:", X_train.shape)
print("Testing Data Features Shape:", X_test.shape)
print("Training Data Sample:\n", X_train.head())
```

## How It Works

* **Safe Data Loading:** `try ... except FileNotFoundError` attempts to read `titanic_data.csv` and falls back to generating a synthetic 100-row DataFrame containing intentional `NaN` and `None` values so the cleaning steps can still execute.
* **Step 1 (Handling Missing Values):** `fillna()` imputes missing `Age` and `Fare` entries with their column medians, replaces missing `Cabin` entries with `"Unknown"`, and fills missing `Embarked` values using the most frequent category (`.mode()[0]`).
* **Step 2 (Encoding Categorical Data):** `LabelEncoder()` converts `Survived` and `Gender` into integer labels (`0` and `1`), while `pd.get_dummies(..., drop_first=True)` one-hot encodes `Embarked` into binary indicator columns without multicollinearity.
* **Step 3 (Feature Scaling):** `MinMaxScaler(feature_range=(0, 1))` rescales `Age` and `Fare` so all values fall strictly between `0` and `1`.
* **Step 4 (Feature Selection):** `df.drop()` removes raw text identifier columns (`Name`, `Ticket`, `Cabin`) along with the target `Survived` to isolate the feature matrix `X` and target vector `Y`.
* **Step 5 (Clustering):** `MiniBatchKMeans(n_clusters=3, batch_size=10)` groups the cleaned numerical features into 3 clusters.
* **Step 6 (Splitting Data):** `train_test_split(..., test_size=0.2, random_state=42)` partitions `X` and `Y` into 80% training and 20% testing subsets ready for supervised model training.