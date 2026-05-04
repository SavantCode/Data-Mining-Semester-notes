# **Difference Between Agglomerative and Divisive Hierarchical Clustering (Detailed)**

---

## **1. Introduction**

Hierarchical clustering is a clustering technique that builds a hierarchy of clusters either by **merging smaller clusters or splitting larger clusters**. It is mainly of two types:

* **Agglomerative Hierarchical Clustering**
* **Divisive Hierarchical Clustering**

Both methods produce a **tree-like structure called a dendrogram**, but their approach is opposite.

---

# **2. Agglomerative Hierarchical Clustering**

## **Definition**

> Agglomerative clustering is a bottom-up approach in which each data point starts as a separate cluster, and clusters are repeatedly merged until only one cluster remains.

---

## **Working (Steps)**

1. Start with each data point as a single cluster
2. Compute distance between all clusters
3. Merge the two closest clusters
4. Recompute distances
5. Repeat until all points form one cluster

---

## **Key Idea**

👉 “Start small and merge to form big clusters”

---

# **3. Divisive Hierarchical Clustering**

## **Definition**

> Divisive clustering is a top-down approach in which all data points start in one cluster, and clusters are recursively split into smaller clusters.

---

## **Working (Steps)**

1. Start with one large cluster containing all data points
2. Find the cluster to split
3. Divide it into two smaller clusters
4. Repeat splitting process
5. Continue until each point becomes a separate cluster

---

## **Key Idea**

👉 “Start big and divide into smaller clusters”

---

# **4. Difference Between Agglomerative and Divisive Clustering**

| Feature                | Agglomerative Clustering                              | Divisive Clustering               |
| ---------------------- | ----------------------------------------------------- | --------------------------------- |
| **Approach**           | Bottom-up                                             | Top-down                          |
| **Starting Point**     | Each data point is a separate cluster                 | All data points in one cluster    |
| **Process**            | Merging clusters step by step                         | Splitting clusters step by step   |
| **Direction**          | Small → Large clusters                                | Large → Small clusters            |
| **Complexity**         | Less computationally expensive                        | More computationally expensive    |
| **Flexibility**        | Easier to implement                                   | More complex to implement         |
| **Common Usage**       | Most widely used method                               | Less commonly used                |
| **Decision Method**    | Based on linkage criteria (single, complete, average) | Based on splitting strategy       |
| **Efficiency**         | More efficient for large datasets                     | Less efficient for large datasets |
| **Example Algorithms** | AGNES (Agglomerative Nesting)                         | DIANA (Divisive Analysis)         |

---

# **5. Simple Example**

## **Agglomerative**

Data points: A, B, C, D

* Start: {A}, {B}, {C}, {D}
* Merge A & B → {AB}
* Merge C & D → {CD}
* Merge {AB} & {CD} → {ABCD}

---

## **Divisive**

Data points: A, B, C, D

* Start: {ABCD}
* Split → {AB}, {CD}
* Split further → {A}, {B}, {C}, {D}

---

# **6. Advantages**

## **Agglomerative**

* Easy to understand and implement
* Widely used in real applications
* Works well for most datasets

## **Divisive**

* Gives better global clustering structure
* Useful when top-level structure is important

---

# **7. Disadvantages**

## **Agglomerative**

* Once merged, clusters cannot be undone
* Sensitive to noise and outliers
* High time complexity for large datasets

## **Divisive**

* Very computationally expensive
* Complex splitting decisions
* Rarely used in practice

---

# **8. Conclusion**

Agglomerative clustering follows a **bottom-up approach** where clusters are formed by merging individual data points, whereas divisive clustering follows a **top-down approach** where a single cluster is repeatedly split. Agglomerative clustering is more commonly used due to its simplicity and efficiency, while divisive clustering is more complex but can provide a better global view of data structure.

---

If you want next, I can give:
✔ 5-mark short answer (exam revision version)
✔ OR dendrogram explanation with diagram
✔ OR comparison of all clustering methods in one table (very important for exams)
