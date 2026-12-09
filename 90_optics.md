# 90-OPTICS

## Theory

OPTICS (Ordering Points To Identify the Clustering Structure) is a density-based clustering algorithm similar to DBSCAN, but designed to overcome one of DBSCAN's main limitations: the inability to detect meaningful clusters in data of varying densities. Instead of relying on a single global neighborhood radius ($\epsilon$), OPTICS orders data points spatially and computes a **reachability distance** for each point, allowing it to extract clusters across different density levels.

Key parameters include:
- `min_samples`: The minimum number of points in a neighborhood for a point to be considered a core point.
- `xi`: Determines the minimum steepness on the reachability plot that constitutes a cluster boundary.
- `min_cluster_size`: The minimum number of samples required to form a cluster (expressed as a fraction of total samples or an integer).

In this example, OPTICS groups houses from `house_prices.csv` based on their `Size`, `Bedroom`, `Bathroom`, and `Price`, labeling outliers as `-1`.

## Python Code

```python
import pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import OPTICS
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

# Create and train OPTICS
model = OPTICS(min_samples=5, xi=0.05, min_cluster_size=0.1)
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
# Note: OPTICS doesn't have predict() method
new_house = scaler.transform([[7500, 4, 2, 10000000]])
print("\nNew house will be assigned when retrained")
```

## How It Works

- `pd.read_csv("house_prices.csv")` loads the housing dataset.
- `map()` converts categorical `Furnishing Status` text labels into numeric values.
- `X` selects the numerical features (`Size`, `Bedroom`, `Bathroom`, `Price`) used for clustering.
- `StandardScaler()` standardizes the features so distance calculations are not skewed by different variable scales.
- `OPTICS(min_samples=5, xi=0.05, min_cluster_size=0.1)` initializes the OPTICS model with density and cluster-extraction thresholds.
- `fit_predict()` computes reachability distances, extracts clusters, and assigns each house a cluster label (`-1` indicates noise/outliers).
- `value_counts()` displays the total number of houses in each cluster as well as noise points.
- `n_clusters` calculates the number of discovered clusters by excluding the `-1` noise label.
- Like DBSCAN, OPTICS does not have a built-in `.predict()` method for unseen data, requiring retraining or a nearest-neighbor approach for new houses.