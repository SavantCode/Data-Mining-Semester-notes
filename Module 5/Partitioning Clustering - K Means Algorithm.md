## Partitioning Clustering - K Means Algorithm
YouTube Link : https://youtu.be/190xjQHVdrE

![alt text](image-12.png)
![alt text](image-13.png)
![alt text](image-14.png)
![alt text](image-15.png)
![alt text](image-16.png)
![alt text](image-17.png)
![alt text](image-18.png)



# **Partitioning Clustering (with K-Means Algorithm)**

---

## **1. Introduction**

Partitioning clustering is a major type of clustering technique used in data mining where a dataset is divided into a **fixed number of clusters (K clusters)**.

Each data object belongs to **exactly one cluster**, and the goal is to organize data in such a way that:

* Objects within a cluster are highly similar
* Objects in different clusters are highly dissimilar

It is one of the most widely used clustering approaches due to its simplicity and efficiency.

---

## **2. Definition**

> Partitioning clustering is a technique that divides a dataset of n objects into k number of clusters such that each object belongs to exactly one cluster and the clusters are formed based on similarity measures.

---

## **3. Key Idea**

* We decide the number of clusters **K in advance**
* Then we group data points into K clusters
* Each cluster has a representative point called a **centroid (mean point)**

---

## **4. K-Means Clustering (Most Important Algorithm)**

### **Definition**

K-Means is a partitioning clustering algorithm that divides a dataset into K clusters by minimizing the distance between data points and the cluster centroid.

---

## **5. Working Principle of K-Means**

K-Means works in an iterative manner:

### **Step 1: Choose number of clusters (K)**

* Decide how many clusters are needed

---

### **Step 2: Initialize centroids**

* Randomly select K points as initial centroids

---

### **Step 3: Assign points to nearest centroid**

* Calculate distance (usually Euclidean distance)
* Assign each data point to the nearest centroid

---

### **Step 4: Update centroids**

* Recalculate centroid of each cluster using mean of all points in that cluster

---

### **Step 5: Repeat**

* Repeat Step 3 and Step 4 until centroids do not change (convergence)

---

## **6. Formula Used**

### **Euclidean Distance**

$$
d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}
$$

Used to measure similarity between points.

---

## **7. Example of K-Means Clustering**

### **Given Data Points (2D):**

| Point | X | Y  |
| ----- | - | -- |
| A     | 2 | 10 |
| B     | 2 | 5  |
| C     | 8 | 4  |
| D     | 5 | 8  |
| E     | 7 | 5  |
| F     | 6 | 4  |

---

### **Step 1: Choose K = 2 clusters**

Let initial centroids be:

* C1 = A (2,10)
* C2 = C (8,4)

---

### **Step 2: Assign points to nearest centroid**

We calculate distance and assign:

* Cluster 1 (near C1):

  * A (2,10)
  * B (2,5)
  * D (5,8)

* Cluster 2 (near C2):

  * C (8,4)
  * E (7,5)
  * F (6,4)

---

### **Step 3: Update centroids**

#### New centroid of Cluster 1:

$$
C_1 = \left(\frac{2+2+5}{3}, \frac{10+5+8}{3}\right) = (3, 7.67)
$$

#### New centroid of Cluster 2:

$$
C_2 = \left(\frac{8+7+6}{3}, \frac{4+5+4}{3}\right) = (7, 4.33)
$$

---

### **Step 4: Repeat assignment**

We again assign points based on new centroids.

After repeating steps, clusters stabilize and no changes occur.

---

## **8. Final Clusters**

### **Cluster 1:**

A (2,10), B (2,5), D (5,8)

### **Cluster 2:**

C (8,4), E (7,5), F (6,4)

---

## **9. Advantages of K-Means**

* Simple and easy to implement
* Works well for large datasets
* Fast and efficient
* Easy to interpret results

---

## **10. Disadvantages of K-Means**

* Must choose K in advance (not always known)
* Sensitive to initial centroids
* Not good for non-spherical clusters
* Sensitive to outliers
* May converge to local optimum

---

## **11. Applications**

* Customer segmentation in marketing
* Image segmentation
* Document clustering
* Pattern recognition
* Recommendation systems

---

## **12. Conclusion**

Partitioning clustering, especially K-Means, is one of the most important clustering techniques in data mining. It divides data into K clusters by minimizing the distance between data points and cluster centroids. Despite some limitations, it is widely used due to its simplicity, speed, and effectiveness.

---

If you want next, I can give:
✔ Short 5-mark answer version
✔ K-Means flowchart/diagram explanation
✔ OR comparison: K-Means vs DBSCAN vs Hierarchical clustering (very important exam question)
