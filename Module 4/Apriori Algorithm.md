youtube link : https://youtu.be/CcaRfwlHyNw

---

![alt text](image-25.png)
![alt text](image-26.png)
![alt text](image-27.png)
![alt text](image-28.png)
![alt text](image-29.png)
![alt text](image-30.png)
![alt text](image-31.png)
![alt text](image-32.png)
![alt text](image-33.png)
![alt text](image-34.png)
![alt text](image-35.png)
![alt text](image-36.png)
![alt text](image-37.png)
![alt text](image-38.png)
![alt text](image-39.png)
![alt text](image-40.png)
![alt text](image-41.png)
![alt text](image-42.png)
![alt text](image-43.png)

# **Association Rule Mining with Apriori Algorithm**

## **Introduction**

Association Rule Mining is an important technique in **data mining** used to discover interesting relationships or hidden patterns among items in large datasets. It is widely used in **market basket analysis**, where the goal is to find items that frequently co-occur in transactions.

For example, if customers who buy **bread** also tend to buy **butter**, this relationship can be represented as an association rule.

---

## **1. Association Rule Mining**

### **Definition**

Association rule mining is the process of finding **frequent itemsets** and generating rules that describe how items are associated with each other in transaction databases.

A typical rule is of the form:
$$
A \Rightarrow B
$$

Meaning:

> If item A occurs, item B is likely to occur.

---

## **2. Key Measures in Association Rules**

### **(i) Support**

Support indicates how frequently an itemset appears in the dataset.

$$
Support(A \Rightarrow B) = \frac{\text{Transactions containing A and B}}{\text{Total transactions}}
$$

👉 It measures **importance of itemset in dataset**

---

### **(ii) Confidence**

Confidence shows how often rule is found to be true.

$$
Confidence(A \Rightarrow B) = \frac{Support(A \cup B)}{Support(A)}
$$

👉 It measures **reliability of the rule**

---

### **(iii) Lift**

Lift measures how much A and B are related.

$$
Lift = \frac{Confidence(A \Rightarrow B)}{Support(B)}
$$

* Lift > 1 → Positive correlation
* Lift = 1 → Independent
* Lift < 1 → Negative correlation

---

## **3. Apriori Algorithm**

### **Definition**

Apriori is a classic algorithm used for **mining frequent itemsets** and generating association rules. It works on the principle:

> “All subsets of a frequent itemset must also be frequent.”

This is called the **Apriori property**.

---

## **4. Working of Apriori Algorithm**

The algorithm works in two main steps:

### **Step 1: Find Frequent Itemsets**

* Set a minimum support threshold.
* Generate frequent itemsets starting from 1-itemsets.
* Eliminate itemsets that do not satisfy minimum support.

### **Step 2: Generate Association Rules**

* From frequent itemsets, generate rules.
* Select rules that satisfy minimum confidence.

---

## **5. Apriori Algorithm Steps (Detailed)**

### **Step 1: Generate C1 (Candidate 1-itemsets)**

List all single items and count their support.

### **Step 2: Generate L1 (Frequent 1-itemsets)**

Remove items below minimum support.

### **Step 3: Generate C2, C3... (Candidate itemsets)**

Combine frequent itemsets to form larger itemsets.

### **Step 4: Apply Apriori Property**

If any subset is infrequent, discard the candidate itemset.

### **Step 5: Repeat until no more frequent itemsets**

Stop when no new itemsets can be formed.

---

## **6. Example of Apriori Algorithm**

### **Transaction Dataset**

| TID | Items Purchased           |
| --- | ------------------------- |
| T1  | Milk, Bread               |
| T2  | Milk, Diaper, Beer, Eggs  |
| T3  | Milk, Diaper, Beer, Coke  |
| T4  | Bread, Milk, Diaper, Beer |
| T5  | Bread, Milk, Diaper, Coke |

---

### **Step 1: Frequent 1-itemsets**

Assume minimum support = 60%

* Milk → 4/5 = 80% ✔
* Bread → 3/5 = 60% ✔
* Diaper → 4/5 = 80% ✔
* Beer → 3/5 = 60% ✔
* Coke → 2/5 = 40% ✘ (remove)

---

### **Step 2: Frequent 2-itemsets**

* {Milk, Bread}
* {Milk, Diaper}
* {Diaper, Beer}
  (only those meeting support threshold)

---

### **Step 3: Frequent 3-itemsets**

* {Milk, Diaper, Beer} (if meets support)

---

### **Step 4: Generate Rules**

From frequent itemsets:

* Milk → Diaper
* Diaper → Beer
* Milk, Diaper → Beer

Check confidence for each rule and keep only strong rules.

---

## **7. Advantages of Apriori Algorithm**

* Simple and easy to understand
* Works well for small datasets
* Systematic approach to rule generation
* Uses pruning to reduce search space

---

## **8. Disadvantages of Apriori Algorithm**

* Requires multiple database scans
* Computationally expensive for large datasets
* Generates a large number of candidate itemsets
* Slow for dense datasets

---

## **9. Applications**

* Market basket analysis (retail stores)
* Recommendation systems (Amazon, Netflix)
* Fraud detection
* Web usage mining
* Healthcare pattern discovery

---

## **Conclusion**

Association rule mining is a powerful technique used to discover relationships between items in large datasets. The Apriori algorithm is one of the most widely used methods for generating frequent itemsets and association rules using the principle of minimum support and confidence. It plays a key role in business decision-making and recommendation systems.