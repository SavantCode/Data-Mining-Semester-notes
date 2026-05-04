# **PAM (Partitioning Around Medoids) – Detailed Explanation**

---

## **1. Introduction**

PAM (Partitioning Around Medoids) is a clustering algorithm used in data mining that is similar to K-Means, but more robust and accurate because it uses **medoids instead of centroids**.

It is a **partitioning clustering method** mainly used for **small to medium datasets**.

---

## **2. Definition**

> PAM (Partitioning Around Medoids) is a clustering algorithm that divides a dataset into k clusters by selecting representative objects called medoids and minimizing the dissimilarity between data points and their nearest medoid.

---

## **3. Basic Idea**

* Instead of using **mean (like K-Means)**, PAM uses **actual data points as centers**
* These centers are called **medoids**
* Each point is assigned to the nearest medoid

👉 Medoid = most centrally located object in a cluster

---

## **4. Why Medoids Instead of Means?**

* Mean can be affected by outliers
* Medoid is a real data point → more stable
* More suitable for categorical and noisy data

---

## **5. Working of PAM Algorithm**

PAM works in **two main phases**:

---

# **Phase 1: BUILD Phase**

### **Step 1: Select initial medoids**

* Choose k random data points as initial medoids

---

### **Step 2: Assign points to nearest medoid**

* Compute distance between each point and medoids
* Assign each point to closest medoid

---

### **Step 3: Compute total cost**

* Cost = sum of dissimilarities between points and medoids

---

### **Step 4: Improve medoids**

* Try replacing a medoid with a non-medoid point
* If cost reduces → accept swap
* Otherwise reject

---

# **Phase 2: SWAP Phase**

### **Step 5: Repeat swapping**

* Keep swapping medoids with non-medoids
* Continue until no improvement is possible

---

## **6. Distance Measure**

PAM uses **dissimilarity measures**, such as:

* Euclidean distance
* Manhattan distance
* Any general distance metric

---

## **7. Example (Simple Understanding)**

Suppose we have customer data:

* Choose k = 2 clusters
* Select 2 medoids randomly (say customer A and D)
* Assign all customers to nearest medoid
* Try swapping medoids to reduce total distance
* Final medoids represent clusters

---

## **8. Advantages of PAM**

* More robust to outliers than K-Means
* Works well with noisy data
* Uses actual data points as centers
* More accurate clustering results

---

## **9. Disadvantages of PAM**

* Very slow for large datasets
* High computational cost
* Not suitable for big data
* Requires full distance matrix (expensive)

---

## **10. Difference Between K-Means and PAM**

| Feature                 | K-Means         | PAM                        |
| ----------------------- | --------------- | -------------------------- |
| Center type             | Centroid (mean) | Medoid (actual data point) |
| Sensitivity to outliers | High            | Low                        |
| Data type               | Numerical       | Numerical + categorical    |
| Speed                   | Fast            | Slow                       |
| Accuracy                | Moderate        | Higher                     |
| Scalability             | Good            | Poor                       |

---

## **11. Applications of PAM**

* Customer segmentation
* Pattern recognition
* Medical data clustering
* Image clustering
* Social network analysis

---

## **12. Conclusion**

PAM (Partitioning Around Medoids) is a partitioning clustering algorithm that improves upon K-Means by using actual data points (medoids) as cluster centers. It is more robust to noise and outliers but computationally expensive, making it suitable only for small to medium datasets.

---

If you want next, I can give:
✔ CLARA vs PAM (very important exam question)
✔ OR K-Medoids algorithm step-by-step numerical example
✔ OR 5-mark short notes for revision 👍
