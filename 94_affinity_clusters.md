# 94-Affinity-Clusters

## Theory

Affinity Propagation is an unsupervised clustering algorithm based on the concept of "message passing" between data points. Unlike K-Means, it does not require the number of clusters to be determined or estimated before running the algorithm. Instead, all data points simultaneously consider all other points as potential exemplars (representative cluster centers) and iteratively exchange real-valued messages ("responsibility" and "availability") until a high-quality set of exemplars and corresponding clusters emerges.

In this example, Affinity Propagation automatically discovers clusters and representative exemplar houses from `house_prices.csv` based on their `Size`, `Bedroom`, `Bathroom`, and `Price`.

## Python Code

```python
import pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import AffinityPropagation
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

# Create and train Affinity Propagation
model = AffinityPropagation(random_state=42)
df["Cluster"] = model.fit_predict(X_scaled)

# See cluster assignments
print("Cluster assignments:")
print(df[["Size", "Price", "Cluster"]].head(10))

# Count houses in each cluster
print("\nHouses per cluster:")
print(df["Cluster"].value_counts())

# Number of clusters (automatically found)
n_clusters = len(set(df["Cluster"]))
print(f"\nNumber of clusters found: {n_clusters}")

# Get cluster centers (exemplars)
print("\nCluster centers (exemplars):")
print(df.iloc[model.cluster_centers_indices_][["Size", "Price", "Cluster"]])

# Predict cluster for new house
# Note: Affinity Propagation doesn't have predict() method
new_house = scaler.transform([[7500, 4, 2, 10000000]])
print("\nNew house needs retraining to assign cluster")
```

## How It Works

- `pd.read_csv("house_prices.csv")` loads the housing dataset.
- `map()` converts categorical `Furnishing Status` text labels into numeric values.
- `X` selects the numerical features (`Size`, `Bedroom`, `Bathroom`, `Price`) used for clustering.
- `StandardScaler()` standardizes the features so pairwise similarity metrics treat all variables equally.
- `AffinityPropagation(random_state=42)` initializes the Affinity Propagation clustering model.
- `fit_predict()` runs message passing between points, identifies optimal exemplars, and assigns each house a cluster label.
- `value_counts()` displays the total number of houses assigned to each discovered cluster.
- `model.cluster_centers_indices_` retrieves the dataset indices of the exemplar houses that represent each cluster center.
- Note: While `AffinityPropagation` in newer versions of `scikit-learn` does support `.predict()`, in older workflows or without retraining, new points are either assigned to the nearest exemplar or evaluated by retraining.