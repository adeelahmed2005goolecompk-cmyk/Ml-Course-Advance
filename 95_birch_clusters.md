# 95-Birch-Clusters

## Theory

BIRCH (Balanced Iterative Reducing and Clustering using Hierarchies) is an unsupervised hierarchical clustering algorithm designed specifically for very large datasets. It incrementally and dynamically clusters incoming multi-dimensional metric data points to produce the best quality clustering with available memory and time constraints. BIRCH builds a height-balanced tree structure called a **Clustering Feature (CF) Tree**, which compresses large datasets into dense summary subclusters before applying a global clustering step.

In this example, the script clusters houses from `house_prices.csv` based on their `Size`, `Bedroom`, `Bathroom`, and `Price`. *(Note: The current script implements `AffinityPropagation` from Scikit-Learn.)*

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

* `pd.read_csv("house_prices.csv")` loads the housing dataset.
* `map()` converts categorical `Furnishing Status` text labels into numeric values.
* `X` selects the numerical features (`Size`, `Bedroom`, `Bathroom`, `Price`) used for clustering.
* `StandardScaler()` standardizes the features so distance/similarity metrics treat all variables equally.
* `AffinityPropagation(random_state=42)` initializes the clustering model.
* `fit_predict()` fits the model to the scaled data and assigns each house a cluster label.
* `value_counts()` displays the total number of houses assigned to each discovered cluster.
* `model.cluster_centers_indices_` retrieves the dataset indices of the exemplar houses that represent each cluster center.