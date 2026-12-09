# 93-Gaussian-Mixture-Model

## Theory

Gaussian Mixture Model (GMM) is a probabilistic, unsupervised clustering algorithm that assumes all data points are generated from a mixture of a finite number of Gaussian (normal) distributions with unknown parameters. Unlike K-Means, which performs "hard" clustering by assigning each point strictly to a single cluster, GMM performs "soft" clustering using the Expectation-Maximization (EM) algorithm—calculating the probability that each data point belongs to every cluster and allowing for elliptical cluster shapes.

In this example, GMM models houses from `house_prices.csv` as a mixture of 3 Gaussian components based on their `Size`, `Bedroom`, `Bathroom`, and `Price`, and outputs both cluster assignments and membership probabilities.

## Python Code

```python
import pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.mixture import GaussianMixture
import numpy as np

# Read data
df = pd.read_csv("house_prices.csv")

# Convert text to numbers
df["Furnishing Status"] = df["Furnishing Status"].map({
    "furnished": 2,
    "semi-furnished": 1,
    "unfurnished": 0
})

# Features for clustering
X = df[["Size", "Bedroom", "Bathroom", "Price"]]

# Scale the data
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# Create and train GMM (3 clusters)
model = GaussianMixture(n_components=3, random_state=42)
df["Cluster"] = model.fit_predict(X_scaled)

# See cluster assignments
print("Cluster assignments:")
print(df[["Size", "Price", "Cluster"]].head(10))

# Count houses in each cluster
print("\nHouses per cluster:")
print(df["Cluster"].value_counts())

# Get probabilities for each cluster
probs = model.predict_proba(X_scaled)
print(f"\nProbability shape: {probs.shape}")

# Predict cluster for new house
new_house = scaler.transform([[7500, 4, 2, 10000000]])
print(f"\nNew house belongs to cluster: {model.predict(new_house)[0]}")

# See probability for each cluster
print(f"Probabilities for clusters: {model.predict_proba(new_house)[0]}")
```

## How It Works

- `pd.read_csv("house_prices.csv")` loads the housing dataset.
- `map()` converts categorical `Furnishing Status` text labels into numeric values.
- `X` selects the numerical features (`Size`, `Bedroom`, `Bathroom`, `Price`) used for clustering.
- `StandardScaler()` standardizes the features so each variable has zero mean and unit variance.
- `GaussianMixture(n_components=3, random_state=42)` initializes the GMM model with 3 Gaussian components.
- `fit_predict()` fits the Gaussian distributions via Expectation-Maximization and assigns each house to its highest-probability cluster.
- `value_counts()` displays the total number of houses assigned to each cluster.
- `predict_proba()` computes the soft-assignment probabilities of each house belonging to each of the 3 clusters.
- `scaler.transform()` scales a new house's features before `model.predict()` and `model.predict_proba()` output its most likely cluster and individual cluster probabilities.