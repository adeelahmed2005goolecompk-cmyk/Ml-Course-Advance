# 97-Sillhoette.method

## Theory

The **Silhouette Method** is a validation technique used to evaluate the quality of clustering results and determine the optimal number of clusters ($K$). It measures how similar each data point is to its own cluster (cohesion) compared to other neighboring clusters (separation).

For each data point $i$, the Silhouette Coefficient $s(i)$ is calculated as:

$$s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))}$$

where $a(i)$ is the average intra-cluster distance and $b(i)$ is the lowest average distance to any other cluster. Scores range from $-1$ to $+1$:
* **Close to $+1$:** The sample is well-matched to its own cluster and poorly matched to neighboring clusters.
* **Around $0$:** The sample lies near the decision boundary between two clusters.
* **Negative values:** The sample may have been assigned to the wrong cluster.

In addition to the Silhouette Score, this script demonstrates complementary internal clustering evaluation metrics (**Inertia/Elbow Method**, **Calinski-Harabasz Index**, and **Davies-Bouldin Index**), **Principal Component Analysis (PCA)** for 2D cluster visualization, and a comparative evaluation across **K-Means**, **Agglomerative Hierarchical Clustering**, **DBSCAN**, and **Gaussian Mixture Models (GMM)** on both a student marks dataset (`data2.csv`) and the built-in Iris dataset.

## Python Code

```python
from sklearn.preprocessing import MinMaxScaler
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.metrics import silhouette_score
from sklearn.metrics import calinski_harabasz_score
from sklearn.metrics import davies_bouldin_score
from sklearn.decomposition import PCA
from sklearn.datasets import load_iris
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans
from sklearn.cluster import AgglomerativeClustering
from sklearn.cluster import DBSCAN
from sklearn.mixture import GaussianMixture


df = pd.read_csv("data2.csv")
print(df)

print(df.isnull().sum())

df["Math"] = df["Math"].fillna(
    df["Math"].median()
)

print("Duplicates:")


print(df.duplicated().sum())

df = df.drop_duplicates()

print(df)

X = df[
    [
        "Math",
        "Physics",
        "Chemistry"
    ]
]

print(X)


scaler = StandardScaler()

X_scaled = scaler.fit_transform(X)

print(X_scaled)


scaler = MinMaxScaler()

X_scaled = scaler.fit_transform(X)

print(X_scaled)


model = KMeans(
    n_clusters=3,
    random_state=42,
    n_init=10
)

labels = model.fit_predict(X_scaled)

print(labels)


inertias = []

for k in range(2, 11):
    model = KMeans(
        n_clusters=k,
        random_state=42,
        n_init=10
    )

    model.fit(X_scaled)

    inertias.append(
        model.inertia_
    )

plt.plot(
    range(2, 11),
    inertias,
    marker="o"
)

plt.xlabel("Number of Clusters")
plt.ylabel("Inertia")

plt.title("Silhouette Method")

plt.show()


score = silhouette_score(
    X_scaled,
    labels
)

print("Silhouette Score:", score)


scores = []

for k in range(2, 11):

    model = KMeans(
        n_clusters=k,
        random_state=42,
        n_init=10
    )

    labels = model.fit_predict(
        X_scaled
    )

    score = silhouette_score(
        X_scaled,
        labels
    )

    scores.append(score)


for k, score in zip(
    range(2, 11),
    scores
):

    print(
        "K:",
        k,
        "Score:",
        score
    )


score = calinski_harabasz_score(
    X_scaled,
    labels
)

print(
    "Calinski-Harabasz Score:",
    score
)


score = davies_bouldin_score(
    X_scaled,
    labels
)

print(
    "Davies-Bouldin Score:",
    score
)


pca = PCA(
    n_components=2
)

X_pca = pca.fit_transform(
    X_scaled
)

print(X_pca)


plt.scatter(
    X_pca[:, 0],
    X_pca[:, 1],
    c=labels
)

plt.xlabel("Principal Component 1")

plt.ylabel("Principal Component 2")

plt.title(
    "Clusters Visualized Using PCA"
)

plt.show()



iris = load_iris()

X = iris.data

print(X.shape)


scaler = StandardScaler()

X_scaled = scaler.fit_transform(X)

model = KMeans(
    n_clusters=3,
    random_state=42,
    n_init=10
)

labels = model.fit_predict(
    X_scaled
)

print(labels)



pca = PCA(
    n_components=2
)

X_pca = pca.fit_transform(
    X_scaled
)

plt.scatter(
    X_pca[:, 0],
    X_pca[:, 1],
    c=labels
)

plt.xlabel("PC1")

plt.ylabel("PC2")

plt.title(
    "Iris Dataset Clustering"
)

plt.show()


# K-Means

kmeans = KMeans(
    n_clusters=3,
    random_state=42,
    n_init=10
)

kmeans_labels = kmeans.fit_predict(
    X_scaled
)

# Hierarchical

hierarchical = AgglomerativeClustering(
    n_clusters=3
)

hierarchical_labels = hierarchical.fit_predict(
    X_scaled
)

# DBSCAN

dbscan = DBSCAN(
    eps=0.8,
    min_samples=5
)

dbscan_labels = dbscan.fit_predict(
    X_scaled
)

# GMM

gmm = GaussianMixture(
    n_components=3,
    random_state=42
)

gmm_labels = gmm.fit_predict(
    X_scaled
)

print("K-Means:")
print(kmeans_labels)

print("\nHierarchical:")
print(hierarchical_labels)

print("\nDBSCAN:")
print(dbscan_labels)

print("\nGMM:")
print(gmm_labels)



algorithms = {

    "K-Means":
        kmeans_labels,

    "Hierarchical":
        hierarchical_labels,

    "DBSCAN":
        dbscan_labels,

    "GMM":
        gmm_labels
}


for name, labels in algorithms.items():

    # Ignore DBSCAN if it creates only one cluster

    unique_labels = set(labels)

    if len(unique_labels) > 1:

        score = silhouette_score(
            X_scaled,
            labels
        )

        print(
            name,
            ":",
            score
        )

    else:

        print(
            name,
            ": Cannot calculate"
        )
```

## How It Works

* `pd.read_csv("data2.csv")` loads the student dataset, while `fillna()` imputes missing `Math` scores with the median and `drop_duplicates()` removes duplicate rows.
* `StandardScaler()` and `MinMaxScaler()` scale the selected subject features (`Math`, `Physics`, `Chemistry`) to normalize feature ranges before clustering.
* `KMeans()` runs clustering across values of $K$ from `2` to `10`, recording `model.inertia_` (within-cluster sum of squares) and plotting the curve using `matplotlib`.
* `silhouette_score()` computes the average Silhouette Coefficient for each $K$ to help identify the optimal cluster count.
* `calinski_harabasz_score()` and `davies_bouldin_score()` evaluate cluster compactness and separation (higher Calinski-Harabasz and lower Davies-Bouldin scores indicate better clustering).
* `PCA(n_components=2)` reduces the multi-dimensional features into two principal components so `plt.scatter()` can visualize the clusters in 2D.
* `load_iris()` loads the Iris dataset, standardizes its features, and compares `KMeans`, `AgglomerativeClustering`, `DBSCAN`, and `GaussianMixture` side-by-side using their Silhouette Scores.