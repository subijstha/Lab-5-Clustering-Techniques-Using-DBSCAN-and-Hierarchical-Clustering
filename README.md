# MSCS 634 - Lab 5: Clustering with Hierarchical and DBSCAN

## Objective
The primary objective of this lab is to gain hands-on experience with two powerful unsupervised learning techniques—**Hierarchical Clustering** and **DBSCAN**—using the Wine dataset from the `sklearn.datasets` library. The goal is to explore, apply, visualize, and evaluate clustering performance using appropriate metrics.

---

## Dataset Overview
- **Source:** `sklearn.datasets.load_wine()`
- **Features:** 13 numerical features related to chemical properties of wines.
- **Instances:** 178 wine samples.
- **Target:** Class labels for different wine cultivars (used only for evaluation purposes).

---

## Clustering Techniques Applied

### 🔹 Hierarchical Clustering
- Method: Agglomerative Clustering (bottom-up)
- Linkage: Ward's method
- Tools: Dendrogram for structure analysis and scatter plots for cluster visualization
- Key Insight: Best performance when number of clusters is selected based on dendrogram inspection.

### 🔹 DBSCAN (Density-Based Spatial Clustering)
- Method: Density-based clustering algorithm that can identify noise
- Parameters Tuned:
  - `eps = 2.0`
  - `min_samples = 3`
- Key Insight: Effective for identifying dense groupings and outliers. Sensitive to parameter values.

---

## Evaluation Metrics Used
Metrics applied to evaluate DBSCAN clustering quality (only when ≥2 clusters were formed):
- **Silhouette Score**
- **Homogeneity Score**
- **Completeness Score**

> ⚠️ Note: Metric evaluation was conditionally executed to avoid runtime errors when DBSCAN produced fewer than 2 clusters.

---

## Key Learnings
- Hierarchical clustering is intuitive and great for visual understanding via dendrograms.
- DBSCAN is powerful for discovering arbitrarily shaped clusters and filtering noise.
- Proper parameter tuning is essential, especially for DBSCAN.
- Standardization significantly improves clustering performance.

---

## Challenges Encountered
- DBSCAN initially resulted in only 1 cluster or marked all points as noise.
- Needed to fine-tune `eps` and `min_samples` to achieve valid clusters.
- Visualizing high-dimensional data required feature selection for 2D plotting.

---

## Files Included
- `Lab_5_Wine_Clustering_Fixed.ipynb` – Complete Jupyter Notebook with code, plots, and analysis.
- `README.md` – Overview of the lab, clustering methods, insights, and challenges.

---

## How to Run
1. Open `Lab_5_Wine.ipynb` in Jupyter Notebook.
2. Run all cells sequentially.
3. Review visualizations and metric outputs to understand the clustering behavior.

---

 
