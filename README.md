# Customer Segmentation Analysis via Unsupervised Learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/avinash-chauhan-oss/Customer-Segmentation-Analysis/blob/main/notebooks/01_kmeans_pca_clustering.ipynb)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/Library-Scikit--learn-F7931E.svg)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Completed-success.svg)]()

A small unsupervised learning project that groups 200 mall customers by age, income and spending score, using PCA and K-Means.

![Customer segments](img/cluster_plot.png)

---

## Overview

The [Mall Customers dataset](data/Mall_Customers.csv) has 200 customers with their age, annual income and a spending score from 1 to 100. There are no labels, so the project looks for natural groups with **PCA** and **K-Means**.

---

## Methodology

### 1. Data Preprocessing
- Standardised all numeric features (Annual Income, Spending Score, Age) using `StandardScaler` to ensure uniform distance metrics across dimensions.

### 2. Dimensionality Reduction (PCA)
- Applied PCA to reduce the 3D feature space to 2D principal components.
- The two components keep about **78% of the total variance**.

### 3. Optimal Cluster Selection
- Applied the **Elbow Method** on Within-Cluster Sum of Squares (WCSS) to determine the optimal number of clusters: **k = 5**.

### 4. K-Means Clustering
- Trained K-Means (k=5) on the two components, with 10 random starts.
- Assigned each customer to their nearest centroid.

---

## Results

| Segment | Customers | Average age | Average income (k$) | Average spending score |
|---------|-----------|-------------|---------------------|------------------------|
| Older, lower-middle income, below-average spending | 59 | 53.6 | 43.8 | 38.5 |
| Middle income, average spending | 49 | 30.5 | 61.6 | 52.6 |
| High income, low spending | 34 | 43.3 | 88.5 | 18.6 |
| High income, high spending | 30 | 31.7 | 90.9 | 83.3 |
| Young, low income, high spending | 28 | 24.8 | 27.8 | 73.5 |

The silhouette score for k = 5 is **0.39**. The groups overlap, so they are a rough guide and not sharply separate types of customer. Other values of k give similar scores (0.38 to 0.43).

---

## Tech Stack

`Python` · `Scikit-learn` · `NumPy` · `Pandas` · `Matplotlib` · `Seaborn`

---

## Repository Structure

```
Customer-Segmentation-Analysis/
├── data/
│   └── Mall_Customers.csv                  # Dataset (Mall Customers CSV)
├── img/
│   └── cluster_plot.png                    # Cluster visualisation plot
├── notebooks/
│   └── 01_kmeans_pca_clustering.ipynb      # Full pipeline notebook
├── LICENSE
├── preview.jpg
└── README.md
```

---

## Author

**Avinash Chauhan** — BS-MS Mathematics, IISER Thiruvananthapuram
🌐 [Portfolio](https://avinash-chauhan-oss.github.io)
