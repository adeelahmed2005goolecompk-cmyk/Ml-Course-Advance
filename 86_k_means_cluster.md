# 86-K-Means(CLUSTER)

## Theory

K-Means Clustering is an unsupervised machine learning algorithm that partitions a dataset into $K$ distinct, non-overlapping clusters based on feature similarity. It works iteratively by assigning each data point to its nearest cluster centroid (typically using Euclidean distance) and updating the centroids to the mean of the assigned points until convergence. Because distance calculations are sensitive to feature scales, standardizing features beforehand is essential.

In this example, K-Means groups houses from `house_prices.csv` into 3 clusters based on their `Size`, `Bedroom`, `Bathroom`, and `Price`.

## Python Code

```python
import pandas as pd
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler
import matplotlib.pyplot as plt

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

# Scale the data (important for K-Means)
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# Create and train K-Means (3 clusters)
model = KMeans(n_clusters=3, random_state=42)
df["Cluster"] = model.fit_predict(X_scaled)

# See cluster assignments
print("Cluster assignments:")
print(df[["Size", "Price", "Cluster"]].head(10))

# Count houses in each cluster
print("\nHouses per cluster:")
print(df["Cluster"].value_counts())

# Predict cluster for new house
new_house = scaler.transform([[7500, 4, 2, 10000000]])
print("\nNew house belongs to cluster:", model.predict(new_house)[0])
```

## How It Works

- `pd.read_csv("house_prices.csv")` loads the housing dataset.
- `map()` converts categorical `Furnishing Status` text labels into numeric values.
- `X` selects the numerical features (`Size`, `Bedroom`, `Bathroom`, `Price`) used for clustering.
- `StandardScaler()` standardizes the features so each has a mean of 0 and a standard deviation of 1, preventing large values like `Price` from dominating distance calculations.
- `KMeans(n_clusters=3, random_state=42)` initializes the K-Means model to partition the data into 3 clusters.
- `fit_predict()` trains the model on the scaled data and assigns a cluster label to each house.
- `value_counts()` displays the total number of houses assigned to each cluster.
- `scaler.transform()` scales a new house's features using the same parameters before `model.predict()` assigns it to a cluster.