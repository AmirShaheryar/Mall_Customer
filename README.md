# 🛍️ Mall Customer Segmentation

This project explores **unsupervised machine learning** techniques to segment mall customers based on their **Annual Income** and **Spending Score**. The goal is to identify distinct customer groups that can help businesses understand consumer behavior and tailor marketing strategies.

---

## 📁 Dataset Overview

- **File**: `Mall_Customers.csv`
- **Key Features Used**:
  - `Annual Income (k$)`
  - `Spending Score (1-100)`

These features are selected to represent purchasing power and spending habits.

---

## 🧠 Clustering Techniques

### 🔹 DBSCAN (Density-Based Spatial Clustering)
- Identifies clusters of varying shapes and densities
- Automatically detects outliers
- Useful for discovering non-linear patterns in customer behavior

### 🔹 K-Means Clustering
- Partitions data into a predefined number of clusters
- Uses the **Elbow Method** to determine optimal cluster count
- Provides clear and interpretable segmentation
- Visualizes cluster centroids for better understanding

---

## 📊 Evaluation Metrics

- **Silhouette Score**: Measures how well-separated the clusters are
- **Cluster Summary**: Shows average income and spending score per cluster

---

## 📈 Visualizations

- Scatter plots of clusters (DBSCAN & K-Means)
- Elbow curve for optimal K-Means clusters
- Bar plots showing average metrics per cluster

---

## 🎯 Project Purpose

- Understand customer segments based on financial and behavioral traits
- Enable data-driven marketing and personalized customer experiences
- Demonstrate the power of clustering algorithms in real-world applications

---

## 🔮 Possible Extensions

- Incorporate demographic features like Age and Gender
- Apply hierarchical clustering or Gaussian Mixture Models
- Use dimensionality reduction (e.g., PCA) for enhanced visualization

---

## 📄 License

This project is open-source and available under the MIT License.
