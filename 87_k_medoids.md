# 87-K-Medoids

## Theory

K-Medoids Clustering is an unsupervised partitioning algorithm closely related to K-Means. Instead of using the mathematical mean of points in a cluster as the center (centroid), K-Medoids selects an actual data point from the dataset—called a **medoid**—to represent each cluster. Because medoids minimize the sum of pairwise dissimilarities rather than squared Euclidean distances, K-Medoids is significantly more robust to noise and outliers than K-Means.

In this example, K-Medoids groups houses from `house_prices.csv` into 3 clusters based on their `Size`, `Bedroom`, `Bathroom`, and `Price`.

## Python Code

```python
import pandas as pd
from sklearn.preprocessing import StandardScaler
from pyclustering.cluster.kmedoids import kmedoids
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

# Convert to list for pyclustering
data = X_scaled.tolist()

# Initial medoids (choose 3 random points)
initial_medoids = [0, 50, 100]

# Create and train K-Medoids
model = kmedoids(data, initial_medoids)
model.process()

# Get clusters
clusters = model.get_clusters()
medoids = model.get_medoids()

print("Number of clusters:", len(clusters))
print("Cluster sizes:", [len(c) for c in clusters])
print("Medoid indices:", medoids)

# Assign clusters to dataframe
df["Cluster"] = -1
for cluster_idx, cluster_points in enumerate(clusters):
    for point_idx in cluster_points:
        df.iloc[point_idx, df.columns.get_loc("Cluster")] = cluster_idx

print("\nCluster assignments:")
print(df[["Size", "Price", "Cluster"]].head(10))

# Count houses in each cluster
print("\nHouses per cluster:")
print(df["Cluster"].value_counts())
```

## How It Works

* `pd.read_csv("house_prices.csv")` loads the housing dataset.
* `map()` converts categorical `Furnishing Status` text labels into numeric values.
* `X` selects the numerical features (`Size`, `Bedroom`, `Bathroom`, `Price`) used for clustering.
* `StandardScaler()` standardizes the features so all variables contribute equally to distance calculations.
* `tolist()` converts the scaled NumPy array into a Python list format required by the `pyclustering` library.
* `initial_medoids = [0, 50, 100]` specifies the starting indices of three data points to act as initial cluster centers.
* `kmedoids(data, initial_medoids)` initializes the model, and `model.process()` runs the clustering algorithm.
* `get_clusters()` and `get_medoids()` retrieve the grouped point indices and the final medoid indices.
* The loop maps each data point index back to its assigned cluster label in the `Cluster` column of the DataFrame.
* `value_counts()` displays the total number of houses assigned to each cluster.