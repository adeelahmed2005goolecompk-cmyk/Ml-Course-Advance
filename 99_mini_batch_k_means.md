# 99-Mini-Batch-K-Means

## Theory

Mini-Batch K-Means is a scalable variation of the standard K-Means clustering algorithm designed to handle large datasets efficiently. Instead of computing distances between every data point in the entire dataset and the cluster centroids at each iteration, Mini-Batch K-Means randomly samples small, fixed-size subsets of the data (called **mini-batches**) in each iteration to update the centroids. This drastically reduces computation time and memory usage while typically producing cluster quality very close to standard K-Means.

In this example, Mini-Batch K-Means groups passengers into 3 clusters based on their `Age` and `Fare` (falling back to randomly generated sample data if `titanic_dataset.csv` is unavailable).

## Python Code

```python
import numpy as np
import pandas as pd
from sklearn.cluster import MiniBatchKMeans

# Load CSV if available, otherwise create quick dummy data
try:
    df = pd.read_csv("titanic_dataset.csv")
    X = df[["Age", "Fare"]].dropna()
except FileNotFoundError:
    print("Warning: titanic.csv not found. Using generated sample data instead.")
    X = pd.DataFrame(
        {
            "Age": np.random.randint(1, 80, 100),
            "Fare": np.random.randint(10, 300, 100),
        }
    )

# Train Mini-Batch K-Means
model = MiniBatchKMeans(n_clusters=3, batch_size=10, random_state=42)
df_clusters = model.fit_predict(X)

print("Clusters :")
print(df_clusters[:5])
```

## How It Works

* `try ... except FileNotFoundError:` attempts to load `titanic_dataset.csv` and extract non-null `Age` and `Fare` values; if the file is missing, it generates 100 random sample records using NumPy.

* `MiniBatchKMeans(n_clusters=3, batch_size=10, random_state=42)` initializes the clustering model to partition the data into 3 clusters using mini-batches of 10 samples per iteration.

* `fit_predict(X)` trains the centroids incrementally across mini-batches and returns the assigned cluster label (`0`, `1`, or `2`) for each data point.

* `df_clusters[:5]` prints the cluster assignments for the first five records.