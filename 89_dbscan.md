# 89-DBSCAN

## Theory

DBSCAN (Density-Based Spatial Clustering of Applications with Noise) is an unsupervised clustering algorithm that groups together data points that are closely packed together in high-density regions, while marking points in low-density regions as outliers (noise). Unlike K-Means or K-Medoids, DBSCAN does not require you to specify the number of clusters in advance and can discover clusters of arbitrary shapes.

It relies on two key parameters:
* $\epsilon$ (`eps`): The maximum distance between two points for one to be considered as in the neighborhood of the other.
* `min_samples`: The minimum number of points required within the $\epsilon$-neighborhood to form a dense region (core point).

In this example, DBSCAN groups houses from `house_prices.csv` based on their `Size`, `Bedroom`, `Bathroom`, and `Price`, labeling outliers with `-1`.

## Python Code

```python
import pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import DBSCAN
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

# Create and train DBSCAN
model = DBSCAN(eps=0.5, min_samples=5)
df["Cluster"] = model.fit_predict(X_scaled)

# See cluster assignments
print("Cluster assignments:")
print(df[["Size", "Price", "Cluster"]].head(10))

# Count houses in each cluster (-1 means noise/outliers)
print("\nHouses per cluster:")
print(df["Cluster"].value_counts())

# Number of clusters (excluding noise)
n_clusters = len(set(df["Cluster"])) - (1 if -1 in df["Cluster"].values else 0)
print(f"\nNumber of clusters: {n_clusters}")

# Predict cluster for new house
# Note: DBSCAN doesn't have predict() method
# You need to retrain or use nearest neighbor approach
new_house = scaler.transform([[7500, 4, 2, 10000000]])
print("\nNew house will be assigned when retrained")
```

## How It Works

* `pd.read_csv("house_prices.csv")` loads the housing dataset.
* `map()` converts categorical `Furnishing Status` text labels into numeric values.
* `X` selects the numerical features (`Size`, `Bedroom`, `Bathroom`, `Price`) used for clustering.
* `StandardScaler()` standardizes the features so distance thresholds ($\epsilon$) apply evenly across all variables.
* `DBSCAN(eps=0.5, min_samples=5)` initializes the model with a neighborhood radius of `0.5` and a minimum density of `5` points.
* `fit_predict()` runs the clustering algorithm and assigns each house a cluster ID, using `-1` for noise/outliers.
* `value_counts()` displays the number of houses in each cluster as well as the count of noise points (`-1`).
* `n_clusters` calculates the total number of valid clusters found by excluding the `-1` noise label.
* Because DBSCAN is transductive and has no built-in `.predict()` method for unseen data, new points require retraining or a nearest-neighbor lookup.