# **Bayesian Classifiers and Naïve Bayes Classification**

## **Introduction**

Bayesian classifiers are a group of **probabilistic classification techniques** based on **Bayes’ Theorem**. These classifiers predict the class of a given data instance by calculating the probability that it belongs to each possible class and then selecting the class with the highest probability.

They are widely used in data mining and machine learning because they are simple, fast, and effective, especially for large datasets.

---

# **1. Bayesian Classifiers**

## **Definition**

A Bayesian classifier is a statistical classifier that uses **Bayes’ Theorem** to determine the probability of a class given a set of features.

It works on the principle:

> The prediction is based on the probability of each class given the input data.

---

## **Bayes’ Theorem**

[
P(C|X) = \frac{P(X|C),P(C)}{P(X)}
]

Where:

* **P(C|X)** = Posterior probability (probability of class C given data X)
* **P(X|C)** = Likelihood (probability of data given class)
* **P(C)** = Prior probability of class C
* **P(X)** = Probability of data

---

## **Idea of Bayesian Classification**

For a given tuple X, the classifier:

* Computes probability for each class
* Chooses class with **highest posterior probability**

---

# **2. Naïve Bayes Classification**

## **Definition**

Naïve Bayes is a **simplified Bayesian classifier** that assumes:

> All attributes/features are independent of each other given the class label.

This assumption is called the **class conditional independence assumption**, and it makes computation very simple.

---

## **Why “Naïve”?**

It is called “naïve” because in real life, attributes are often dependent, but Naïve Bayes assumes they are independent to simplify calculations.

---

## **Working of Naïve Bayes Classifier**

Given a dataset with features X = (x₁, x₂, x₃…xₙ), we calculate:

[
P(C|X) \propto P(C) \cdot P(x_1|C) \cdot P(x_2|C) \cdot ... \cdot P(x_n|C)
]

Steps:

### **Step 1: Calculate Prior Probability**

[
P(C) = \frac{\text{Number of instances of class C}}{\text{Total instances}}
]

### **Step 2: Calculate Likelihood**

Compute probability of each feature given class:
[
P(x_i|C)
]

### **Step 3: Compute Posterior Probability**

Multiply all probabilities for each class.

### **Step 4: Choose Maximum Probability**

Select class with highest posterior probability.

---

# **3. Example of Naïve Bayes Classification**

## **Problem**

Suppose we want to classify whether a person will play tennis or not based on weather conditions.

| Weather  | Play Tennis |
| -------- | ----------- |
| Sunny    | No          |
| Sunny    | No          |
| Overcast | Yes         |
| Rainy    | Yes         |
| Rainy    | Yes         |
| Sunny    | Yes         |

Now we want to classify:
👉 **Weather = Sunny**

---

## **Step 1: Prior Probability**

* P(Yes) = 3/6 = 0.5
* P(No) = 3/6 = 0.5

---

## **Step 2: Likelihood**

* P(Sunny | Yes) = 1/3
* P(Sunny | No) = 2/3

---

## **Step 3: Posterior Calculation**

### For Yes:

[
P(Yes|Sunny) ∝ 0.5 × \frac{1}{3} = 0.166
]

### For No:

[
P(No|Sunny) ∝ 0.5 × \frac{2}{3} = 0.333
]

---

## **Step 4: Final Decision**

Since:

* P(No|Sunny) > P(Yes|Sunny)

👉 The model predicts: **No (will not play tennis)**

---

# **4. Advantages of Naïve Bayes**

* Simple and easy to implement
* Works well with large datasets
* Fast in training and prediction
* Performs well for text classification (spam filtering, sentiment analysis)

---

# **5. Disadvantages of Naïve Bayes**

* Assumes independence between features (often unrealistic)
* Poor performance if strong feature dependencies exist
* Zero probability problem (solved using Laplace smoothing)

---

# **6. Applications**

* Spam email detection
* Sentiment analysis
* Medical diagnosis
* Document classification
* Recommendation systems

---

## **Conclusion**

Bayesian classifiers are probabilistic models based on Bayes’ Theorem that predict class membership using probability values. Naïve Bayes is a simplified version that assumes independence among attributes, making it computationally efficient and widely used in real-world applications such as text classification and spam filtering.

---

If you want, I can also give:

* **Short 5-mark exam answer**
* **Diagram of Bayes classification flow**
* **Important viva questions from this topic**
