## Hierarchical Clustering  Agglomerative andd Divisive Algorithm 
YouTube Link : https://youtu.be/wl2_3DVOfKc

![alt text](image-19.png)
![alt text](image-20.png)
![alt text](image-21.png)
![alt text](image-22.png)
![alt text](image-23.png)
![alt text](image-24.png)


# **Hierarchical Clustering (Agglomerative and Divisive Algorithms)**

---

## **1. Introduction**

Hierarchical Clustering is a type of clustering technique in data mining that builds a **tree-like structure (hierarchy)** of clusters.

Unlike partitioning methods (like K-Means), hierarchical clustering:

* Does **not require number of clusters in advance**
* Produces a **nested sequence of clusters**
* Represents results using a **dendrogram (tree diagram)**

It is widely used for understanding data structure and relationships between data objects.

---

## **2. Definition**

> Hierarchical clustering is a clustering method that builds a hierarchy of clusters either by repeatedly merging smaller clusters into larger ones (agglomerative) or splitting larger clusters into smaller ones (divisive).

---

## **3. Types of Hierarchical Clustering**

Hierarchical clustering is mainly of two types:

1. **Agglomerative Hierarchical Clustering (Bottom-Up approach)**
2. **Divisive Hierarchical Clustering (Top-Down approach)**

---

# **4. Agglomerative Hierarchical Clustering (Bottom-Up)**

## **4.1 Concept**

Agglomerative clustering starts with:

* Each data point as an **individual cluster**
* Then repeatedly **merges the closest clusters** until only one cluster remains

👉 This is the most commonly used method.

---

## **4.2 Steps of Agglomerative Clustering**

1. Start with **n clusters (each data point is a cluster)**
2. Compute distance between all clusters
3. Find the **two closest clusters**
4. Merge them into a single cluster
5. Recompute distances
6. Repeat steps 3–5 until only one cluster remains

---

## **4.3 Example Idea**

If we have points A, B, C, D:

* Start: {A}, {B}, {C}, {D}
* Merge closest: {A,B}
* Then merge next closest: {C,D}
* Final: {A,B,C,D}

---

## **4.4 Linkage Methods (Very Important)**

To measure distance between clusters, we use:

### 1. Single Linkage

* Distance = **minimum distance between points of two clusters**
* Can create long chain-like clusters

---

### 2. Complete Linkage

* Distance = **maximum distance between points of clusters**
* Produces compact clusters

---

### 3. Average Linkage

* Distance = **average distance between all points of clusters**
* Balanced approach

---

### 4. Centroid Linkage

* Distance between **centroids of clusters**

---

## **4.5 Advantages**

* No need to predefine number of clusters
* Easy to understand and visualize
* Produces dendrogram (useful for analysis)

---

## **4.6 Disadvantages**

* High time complexity (slow for large datasets)
* Once merged, clusters cannot be undone
* Sensitive to noise and outliers

---

---

# **5. Divisive Hierarchical Clustering (Top-Down)**

## **5.1 Concept**

Divisive clustering works in the opposite way:

* Start with **one large cluster containing all data points**
* Recursively **split clusters into smaller ones**

---

## **5.2 Steps of Divisive Clustering**

1. Start with all data points in a single cluster
2. Find the cluster to split
3. Split it into two smaller clusters
4. Repeat splitting process
5. Continue until each data point becomes a separate cluster

---

## **5.3 Example Idea**

Start:

* {A, B, C, D}

Step 1:

* Split → {A, B} and {C, D}

Step 2:

* Split further → {A}, {B}, {C}, {D}

---

## **5.4 Advantages**

* Produces more accurate global structure in some cases
* Useful when initial data is strongly grouped

---

## **5.5 Disadvantages**

* Very computationally expensive
* Harder to implement than agglomerative method
* Requires decision on how to split clusters

---

---

## **6. Dendrogram (Very Important)**

A **dendrogram** is a tree-like diagram that shows:

* How clusters are merged or split
* At what distance clusters are formed

### **How to use dendrogram:**

* Cut the tree at a certain height
* Number of branches = number of clusters

---

## **7. Difference Between Agglomerative and Divisive**

| Feature    | Agglomerative           | Divisive           |
| ---------- | ----------------------- | ------------------ |
| Approach   | Bottom-up               | Top-down           |
| Start      | Each point is a cluster | One big cluster    |
| Process    | Merge clusters          | Split clusters     |
| Complexity | Less than divisive      | More expensive     |
| Usage      | Most commonly used      | Less commonly used |

---

## **8. Applications of Hierarchical Clustering**

* Customer segmentation
* Document classification
* Bioinformatics (gene classification)
* Image analysis
* Social network analysis

---

## **9. Conclusion**

Hierarchical clustering is a powerful clustering technique that builds a tree-like structure of data clusters. Agglomerative clustering merges smaller clusters step by step, while divisive clustering splits larger clusters step by step. The resulting dendrogram helps visualize relationships among data points effectively.

---

If you want next, I can give:
✔ 5-mark short answer version
✔ Dendrogram diagram explanation (very important for exams)
✔ OR comparison: Hierarchical vs K-Means vs DBSCAN (most asked question)
