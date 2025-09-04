# Customer Segmentation with Clustering

## 📌 Project Overview

This project applies **unsupervised machine learning** techniques to perform **customer segmentation** using the **Mall Customer Dataset**.
The goal is to group customers into distinct segments based on their **Annual Income** and **Spending Score**, which helps businesses better understand customer behavior and target them with personalized marketing strategies.

We mainly apply **K-Means Clustering** and evaluate the optimal number of clusters using **Elbow Method** and **Silhouette Score**. As a bonus, we also experiment with **DBSCAN** for density-based clustering.

---

## 📂 Dataset

* Source: [Mall Customer Dataset (Kaggle)](https://www.kaggle.com/datasets)
* Features used:

  * `Gender` (Label Encoded)
  * `Annual Income (k$)`
  * `Spending Score (1-100)`

---

## ⚙️ Steps Performed

### 1. Data Preprocessing

* Encoded categorical variable `Gender` using **LabelEncoder**.
* Selected key features: `Annual Income` and `Spending Score`.
* Standardized features using **StandardScaler**.
* Split dataset into **train (80%)** and **test (20%)** sets.

### 2. Optimal Cluster Selection

* Applied **K-Means clustering** with different values of `k` (2–10).
* Used:

  * **Elbow Method** → Measures inertia (SSE).
  * **Silhouette Score** → Measures cluster cohesion & separation.
* Chose the best `k` based on **highest silhouette score**.

### 3. Model Training & Evaluation

* Built a **Pipeline** with scaling + clustering.
* Trained the final **K-Means model** on train data.
* Predicted clusters on both train and test data.
* Visualized clusters and centroids.

### 4. Cluster Analysis

* Analyzed average **Annual Income** and **Spending Score** per cluster.
* Gained insights into customer groups (e.g., high-income high-spending vs. low-income low-spending).

### 5. Bonus: DBSCAN

* Applied **DBSCAN** to identify density-based clusters.
* Compared results with K-Means segmentation.

---

## 📊 Results

* Optimal number of clusters: **k = (determined from silhouette score, usually 5)**
* Clear segmentation of customers into groups (e.g., **low-income low-spending**, **high-income high-spending**, etc.).
* DBSCAN showed flexibility but sometimes marked many points as noise depending on parameters.

Example Visualizations:

* **Elbow Method Curve**
* **Silhouette Score Plot**
* **K-Means Cluster Scatterplots (Train & Test)**
* **DBSCAN Clustering Result**

---

## 🛠️ Tech Stack

* **Python**
* **Pandas, NumPy** for data manipulation
* **Scikit-learn** for preprocessing & clustering
* **Matplotlib, Seaborn** for visualization

---

## 🚀 How to Run

1. Clone this repo

   ```bash
   git clone https://github.com/yourusername/customer-segmentation.git
   cd customer-segmentation
   ```

2. Install requirements

   ```bash
   pip install -r requirements.txt
   ```

3. Run the script / notebook

   ```bash
   python customer_segmentation.py
   # OR open Jupyter notebook
   ```

---

## 📌 Future Improvements

* Try **Gaussian Mixture Models (GMM)** for soft clustering.
* Extend features (e.g., Age, Gender) into multi-dimensional clustering.
* Deploy results into a simple **dashboard** for interactive analysis.

---

## 🏆 Conclusion

This project demonstrates how **unsupervised learning** can provide actionable business insights through customer segmentation.
By identifying unique customer groups, businesses can tailor their strategies for **marketing, retention, and growth**.

