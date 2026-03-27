# 🚀 Customer Segmentation & Prediction (Week 11 Project)

## 📌 Overview

This project performs **customer segmentation using clustering algorithms** and builds **segment-wise machine learning models** to predict customer churn.

It combines:

* Unsupervised Learning (Clustering)
* Supervised Learning (Classification)
* Business Intelligence

---

## 🎯 Objectives

* Segment customers based on behavior
* Build predictive models per segment
* Generate business-driven insights

---

## 🧠 Techniques Used

### 🔹 Clustering

* K-Means Clustering
* Hierarchical Clustering (Dendrogram)

### 🔹 Machine Learning

* Random Forest Classifier

### 🔹 Data Processing

* Feature selection
* Scaling (StandardScaler)
* Encoding

---

## 📊 Workflow

### 1. Data Preprocessing

* Removed non-numeric columns (Customer_ID)
* Encoded categorical variables
* Scaled features

---

### 2. Customer Segmentation

#### K-Means Clustering

* Used Elbow Method to find optimal clusters
* Final clusters: **3**

#### Hierarchical Clustering

* Used dendrogram for cluster validation
* Applied truncation for better visualization

---

### 3. Segment Profiles

| Segment   | Description                    |
| --------- | ------------------------------ |
| Segment 0 | High-value customers           |
| Segment 1 | Budget customers               |
| Segment 2 | New / low engagement customers |

---

### 4. Model Building

* Built **Random Forest model per segment**
* Used train-test split
* Evaluated using accuracy

---

### 5. Model Results

Results saved in:

```bash
model_evaluation_results.csv
```

---

## 📈 Key Insights

* Revenue is concentrated in high-value customers
* Budget users are price-sensitive
* New users show highest churn risk

---

## 💼 Business Impact

* Improve retention strategies
* Enable targeted marketing
* Optimize pricing strategies

---

## 📁 Project Structure

```bash
Week11_CustomerSegmentation
│
├── customer_segmentation.ipynb
├── customer_churn.csv
├── segment_profiles.md
├── model_evaluation_results.csv
├── business_recommendations.pdf
├── README.md
└── requirements.txt
```

---

## ⚙️ Tech Stack

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 🧪 Sample Code

```python
from sklearn.cluster import KMeans

kmeans = KMeans(n_clusters=3, random_state=42)
df['Cluster'] = kmeans.fit_predict(X_scaled)
```

---

## 🧠 Key Learning

* Clustering helps identify hidden customer patterns
* Segment-based modeling improves prediction accuracy
* Data-driven strategies improve business outcomes

---

## 🔥 Final Note

This project demonstrates how **data science can directly impact business decisions** through segmentation and predictive modeling.