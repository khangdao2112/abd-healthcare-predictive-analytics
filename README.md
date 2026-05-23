# Advanced Big Data - Healthcare predictive analytics

This project applies **unsupervised machine learning clustering techniques** to identify obesity risk patterns based on eating habits and physical conditions. The goal is to support early intervention and personalized healthcare through data-driven insights.

## Dataset

- **Name:** Estimation of Obesity Levels Based On Eating Habits and Physical Condition
- **Source:** UC Irvine Machine Learning Repository
- **Instances:** 2,111
- **Features:** 16 (demographic, eating habits, physical activity, lifestyle)
- **Target:** 7 obesity levels (from Underweight to Obesity Type III)
- **Note:** Contains both real survey data (Mexico, Peru, Colombia) and synthetic samples.
- **Dataset URL:** https://archive.ics.uci.edu/dataset/544/estimation+of+obesity+levels+based+on+eating+habits+and+physical+condition

## Process

### Preprocessing

- Handling categorical variables (One-Hot Encoding)
- Feature scaling (Z-score Standardization)
- Dimensionality reduction using **PCA** (95% variance retained)

### Clustering Algorithms

- **K-Means Clustering**
- **Agglomerative Hierarchical Clustering** (Ward's linkage)
- **DBSCAN** (Density-Based Clustering)

### Evaluation Metrics

- Silhouette Score (internal validation)
- Adjusted Rand Index (ARI) — comparison with ground truth labels

## Results

| Model         | Silhouette Score | Adjusted Rand Index |
| ------------- | ---------------- | ------------------- |
| K-Means       | 0.1352           | 0.1745              |
| Agglomerative | 0.1190           | 0.2567              |

- Agglomerative clustering showed the best alignment with actual obesity levels.
- K-Means provided good, interpretable spherical clusters.
- DBSCAN struggled with high noise due to data characteristics.
