# Customer Segmentation — Unsupervised Learning
### DecodeLabs Data Science Internship — Project 3

---

## Project Overview

An unsupervised learning pipeline for customer segmentation using PCA-based dimensionality reduction and K-Means clustering on a marketing campaign dataset. Raw behavioral and demographic features are compressed, clustered, and translated into actionable business personas.

---

## Dataset

![Dataset Head](Screenshots/dataset_head.png)

| Property | Detail |
|---|---|
| **File** | `marketing_campaign.xls` (tab-delimited) |
| **Shape** | 2,240 rows × 29 columns |
| **Granularity** | 1 row = 1 customer |

---

## Tech Stack

| Category | Library |
|---|---|
| Data Manipulation | `pandas`, `numpy` |
| Preprocessing | `sklearn.preprocessing` — `StandardScaler`, `LabelEncoder` |
| Dimensionality Reduction | `sklearn.decomposition` — `PCA` |
| Clustering | `sklearn.cluster` — `KMeans` |
| Evaluation | `sklearn.metrics` — `silhouette_score` |
| Visualization | `matplotlib`, `seaborn` |

---

## Pipeline Architecture

```
Raw TSV
  └── Handle nulls (Income: 24 missing → median fill)
  └── Feature Engineering
        └── Age = current_year - Year_Birth
        └── Customer_Tenure = days since Dt_Customer
        └── Total_Spending = sum of all Mnt columns
        └── Total_Purchases = Web + Catalog + Store
  └── Drop: ID, Dt_Customer
  └── Label Encode: Education, Marital_Status
  └── StandardScaler → scaled_data
  └── PCA (n_components=3) → pca_data
  └── Elbow Method (K=2–10) → optimal K
  └── Silhouette Score (K=2–10) → Best K = 2
  └── KMeans (K=2) → cluster labels
  └── Cluster Summary + Persona Translation
```

---

## Step-by-Step Workflow

### Null Value Check

![Null Values](Screenshots/null_values.png)

> Only `Income` had 24 missing values — filled with median.

---

### Feature Engineering & Scaling

Engineered features added before scaling:

| Feature | Logic |
|---|---|
| `Age` | `current_year - Year_Birth` |
| `Customer_Tenure` | Days since `Dt_Customer` |
| `Total_Spending` | Sum of all 6 `Mnt` columns |
| `Total_Purchases` | `NumWebPurchases + NumCatalogPurchases + NumStorePurchases` |

---

### PCA — Dimensionality Reduction

![PCA Variance](Screenshots/pca_variance.png)

| Component | Explained Variance |
|---|---|
| PC1 | 28.39% |
| PC2 | 8.94% |
| PC3 | 6.78% |
| **Total** | **44.11%** |

![PCA Head](Screenshots/pca_head.png)

---

### Elbow Method

![Elbow Method](Screenshots/elbow_method.png)

---

### Silhouette Scores

![Silhouette Scores](Screenshots/silhouette_scores.png)

| K | Silhouette Score |
|---|---|
| **2** | **0.4570** ✅ |
| 3 | 0.3852 |
| 4 | 0.3740 |
| 5 | 0.3243 |
| 6 | 0.3114 |
| 7 | 0.2984 |
| 8 | 0.3086 |
| 9 | 0.3015 |
| 10 | 0.2984 |

> **Best K = 2** — highest silhouette score at 0.4570.

---

### Cluster Scatter Plot (PCA Space)

![Cluster Scatter](Screenshots/cluster_scatter.png)

---

## Results

### Cluster Summary

![Cluster Summary](Screenshots/cluster_summary.png)

---

### Customer Personas

![Customer Personas](Screenshots/customer_personas.png)

| Cluster | Persona | Avg Income | Avg Age | Avg Spending | Avg Purchases |
|---|---|---|---|---|---|
| 0 | **Budget Segment** | $38,576 | 55.7 | $171.43 | 7.55 |
| 1 | **High-Value Segment** | $71,588 | 59.3 | $1,221.04 | 19.60 |

---

## Business Interpretation

| Cluster | Persona Label | Strategic Action |
|---|---|---|
| 0 | Low-Income, Low-Spend | Value deals, discount campaigns, budget-tier products |
| 1 | High-Income, High-Spend | Premium offerings, loyalty programs, experiential marketing |

---

## Project Structure

```
DecodeLabs_Project_3/
├── DecodeLabs_project_3.ipynb
├── marketing_campaign.xls
├── Screenshots/dataset_head.png
├── Screenshots/null_values.png
├── Screenshots/pca_variance.png
├── Screenshots/pca_head.png
├── Screenshots/elbow_method.png
├── Screenshots/silhouette_scores.png
├── Screenshots/cluster_scatter.png
├── Screenshots/cluster_summary.png
├── Screenshots/customer_personas.png
└── README.md
```

---

## Author

**Rehan Ishfaq		imchrehan@gmail.com**
# decodelabs_task3_customer_segmentation_analysis
# decodelabs_task3_customer_segmentation_analysis
