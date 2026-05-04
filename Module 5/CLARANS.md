# **CLARANS (Clustering Large Applications based on RANdomized Search) – Detailed Explanation**

---

## **1. Introduction**

CLARANS is an improved clustering algorithm designed for **large datasets**. It is an extension of **PAM (Partitioning Around Medoids)** and **CLARA**, developed to overcome their limitations.

While PAM is accurate but slow, and CLARA is faster but depends on sampling, CLARANS provides a **balance between efficiency and accuracy** using a randomized search strategy.

---

## **2. Definition**

> CLARANS (Clustering Large Applications based on RANdomized Search) is a clustering algorithm that performs a randomized search in the space of possible medoids to find better clustering solutions efficiently for large datasets.

---

## **3. Basic Idea**

* CLARANS searches for good medoids **randomly instead of checking all possibilities**
* It improves clustering by exploring different configurations of medoids
* It avoids exhaustive search like PAM

👉 Simple idea:

> “Instead of checking all options, CLARANS checks random options to find a good solution quickly.”

---

## **4. Why CLARANS is Needed?**

### **Problems with existing methods:**

* PAM → Accurate but very slow (checks all swaps)
* CLARA → Faster but depends on sampling (may miss good clusters)

### **Solution (CLARANS):**

✔ Uses random search
✔ Works on full dataset (no fixed sampling)
✔ Faster than PAM, more accurate than CLARA

---

## **5. Working of CLARANS Algorithm**

CLARANS works like a **randomized version of PAM**.

---

### **Step 1: Initialize parameters**

* Choose:

  * k = number of clusters
  * max neighbors (numlocal, maxneighbor)

---

### **Step 2: Random selection of medoids**

* Randomly select k data points as initial medoids

---

### **Step 3: Evaluate neighbors**

* A “neighbor” means replacing one medoid with a non-medoid point
* Randomly check a limited number of such swaps

---

### **Step 4: Improvement check**

* If a swap reduces cost → accept it
* If no improvement after checking neighbors → stop local search

---

### **Step 5: Restart search**

* Start again from a new random solution
* Repeat process multiple times

---

### **Step 6: Choose best solution**

* Final clustering is the one with minimum cost

---

## **6. Key Concept**

CLARANS uses:

👉 **Randomized local search**

* Not full search (like PAM)
* Not fixed sampling (like CLARA)
* Instead, random exploration of solution space

---

## **7. Example (Simple Understanding)**

Suppose:

* Dataset = large customer database
* k = 3 clusters

Process:

1. Randomly pick 3 customers as medoids
2. Try swapping with random other customers
3. If clustering improves → keep change
4. Repeat several times
5. Choose best clustering result

---

## **8. Advantages of CLARANS**

* Faster than PAM
* More accurate than CLARA
* Works directly on large datasets
* Avoids full exhaustive search
* Flexible and scalable

---

## **9. Disadvantages of CLARANS**

* Still computationally expensive for very large datasets
* Randomness may lead to different results each run
* Requires parameter tuning (numlocal, maxneighbor)
* Not fully deterministic

---

## **10. Difference Between PAM, CLARA, and CLARANS**

| Feature      | PAM               | CLARA          | CLARANS                                          |
| ------------ | ----------------- | -------------- | ------------------------------------------------ |
| Approach     | Exhaustive search | Sampling-based | Randomized search                                |
| Dataset size | Small             | Large          | Large                                            |
| Speed        | Slow              | Fast           | Faster than PAM, slower than CLARA in some cases |
| Accuracy     | High              | Moderate       | High                                             |
| Method       | Try all swaps     | Sample + PAM   | Random neighbor search                           |

---

## **11. Applications of CLARANS**

* Customer segmentation in large databases
* GIS (Geographic Information Systems)
* Image clustering
* Market analysis
* Data mining in big datasets

---

## **12. Conclusion**

CLARANS is an advanced clustering algorithm designed for large datasets that improves upon PAM and CLARA. It uses a randomized search strategy to find good medoids efficiently, providing a good balance between accuracy and computational efficiency. It is widely used in real-world applications where data size is large and full search is not feasible.

---

If you want next, I can give:
✔ CLARANS vs CLARA vs PAM (very important exam question)
✔ OR short 5-mark revision notes
✔ OR full clustering methods summary sheet (exam-ready)
