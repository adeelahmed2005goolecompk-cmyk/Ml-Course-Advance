# 92-Spectral-Clusters

## Theory

Spectral Clustering is a graph-based unsupervised clustering algorithm that uses the eigenvalues (spectrum) of a similarity matrix to reduce the dimensionality of the data before clustering in fewer dimensions. Instead of assuming clusters are spherical around a center (like K-Means), Spectral Clustering treats data points as nodes in a connected graph and finds optimal cuts through low-density regions, making it highly effective at identifying complex, non-convex cluster shapes.

In this example, Spectral Clustering partitions houses from `house_prices.csv` into 3 clusters based on their `Size`, `Bedroom`, `Bathroom`, and `Price`.

## Python Code

```python
import pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import SpectralClustering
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

# Create and train Spectral Clustering (3 clusters)
model = SpectralClustering(n_clusters=3, random_state=42)
df["Cluster"] = model.fit_predict(X_scaled)

# See cluster assignments
print("Cluster assignments:")
print(df[["Size", "Price", "Cluster"]].head(10))

# Count houses in each cluster
print("\nHouses per cluster:")
print(df["Cluster"].value_counts())

# Predict cluster for new house
# Note: Spectral Clustering doesn't have predict() method
# Need to retrain with all data including new point
new_house = scaler.transform([[7500, 4, 2, 10000000]])
print("\nNew house needs retraining to assign cluster")
```

## How It Works

- `pd.read_csv("house_prices.csv")` loads the housing dataset.
- `map()` converts categorical `Furnishing Status` text labels into numeric values.
- `X` selects the numerical features (`Size`, `Bedroom`, `Bathroom`, `Price`) used for clustering.
- `StandardScaler()` standardizes the features so affinity/similarity calculations treat all variables equally.
- `SpectralClustering(n_clusters=3, random_state=42)` initializes the Spectral Clustering model to partition the graph into 3 clusters.
- `fit_predict()` constructs the affinity matrix, computes the graph Laplacian eigenvectors, and assigns a cluster label to each house.
- `value_counts()` displays the total number of houses assigned to each cluster.
- Because Spectral Clustering is graph-based and transductive, it does not have a `.predict()` method—assigning a new house requires retraining with the new data included.