# Customer Segmentation Using Unsupervised Learning

## Project Title

**Task 02: Customer Segmentation Using Unsupervised Learning**

## Repository Name

`Task_02-Customer_Segmentation_Using_Unsupervised_Learning`

## Task Objective

The objective of this project is to segment mall customers based on demographic and spending behavior using unsupervised machine learning. The goal is to identify meaningful customer groups and recommend targeted marketing strategies for each segment.

## Dataset Description

Dataset used: **Mall Customers Dataset**

The dataset contains 200 customer records and the following columns:

| Column | Description |
|---|---|
| `CustomerID` | Unique customer identifier |
| `Gender` | Customer gender |
| `Age` | Customer age in years |
| `Annual Income (k$)` | Annual income in thousands of dollars |
| `Spending Score (1-100)` | Mall-assigned spending behavior score |

## Tools and Libraries Used

- Python
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Methodology / Approach

1. Loaded the dataset using `pd.read_csv("Mall_Customers.csv")`.
2. Performed data inspection using `head()`, `shape`, `columns`, `info()`, and `describe()`.
3. Checked missing values and duplicate rows.
4. Dropped `CustomerID` because it is only an identifier.
5. Encoded `Gender` for optional profiling.
6. Performed EDA using histograms, bar charts, scatter plots, correlation heatmap, and scatter matrix.
7. Applied feature scaling using `StandardScaler`.
8. Used K-Means clustering.
9. Evaluated K values using the Elbow Method and Silhouette Score.
10. Selected **K = 5** for final segmentation.
11. Visualized clusters using a 2D scatter plot, PCA, and t-SNE.
12. Profiled clusters and created marketing strategies for each customer segment.

## Key Results and Findings

- Final selected number of clusters: **5**
- Final clustering features:
  - `Annual Income (k$)`
  - `Spending Score (1-100)`
- The clustering identified clear income-spending based customer segments.
- The most valuable customer segment is **High Income, High Spending Customers**.

## Cluster Descriptions

|   Cluster | Segment_Name                               |   Customer_Count |   Avg_Age |   Avg_Annual_Income_k |   Avg_Spending_Score |   Female_Percent |   Male_Percent |
|----------:|:-------------------------------------------|-----------------:|----------:|----------------------:|---------------------:|-----------------:|---------------:|
|         2 | Low Income, High Spending Customers        |               22 |     25.27 |                 25.73 |                79.36 |             59.1 |           40.9 |
|         4 | Low Income, Low Spending Customers         |               23 |     45.22 |                 26.3  |                20.91 |             60.9 |           39.1 |
|         0 | Average Income, Average Spending Customers |               81 |     42.72 |                 55.3  |                49.52 |             59.3 |           40.7 |
|         1 | High Income, High Spending Customers       |               39 |     32.69 |                 86.54 |                82.13 |             53.8 |           46.2 |
|         3 | High Income, Low Spending Customers        |               35 |     41.11 |                 88.2  |                17.11 |             45.7 |           54.3 |

## Marketing Strategies

| Segment | Recommended Strategy |
|---|---|
| High Income, High Spending Customers | VIP loyalty programs, premium product recommendations, exclusive previews, luxury bundles, and personalized upselling |
| High Income, Low Spending Customers | Re-engagement campaigns, personalized offers, premium trial experiences, concierge services, and targeted incentives |
| Low Income, High Spending Customers | Discount campaigns, loyalty points, cashback offers, student/youth deals, and affordable product bundles |
| Low Income, Low Spending Customers | Budget-friendly promotions, clearance sales, essential product offers, coupons, and value-based campaigns |
| Average Income, Average Spending Customers | Seasonal campaigns, cross-selling, family offers, personalized product suggestions, and membership programs |

## How to Run the Notebook

1. Clone this repository:

```bash
git clone <your-repository-link>
cd Task_02-Customer_Segmentation_Using_Unsupervised_Learning
```

2. Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open and run:

```text
Customer_Segmentation_Using_Unsupervised_Learning.ipynb
```

Make sure `Mall_Customers.csv` is in the same folder as the notebook.

## Final Conclusion

This project successfully applied unsupervised learning to segment mall customers into meaningful business groups. The final K-Means model selected **5 clusters** based on the Elbow Method, Silhouette Score, cluster size distribution, and business interpretability.

The discovered segments can help the mall design targeted campaigns such as VIP offers, discount promotions, re-engagement campaigns, and personalized product recommendations.

## Future Improvements

- Add purchase history data
- Add online behavior data
- Include product categories and visit frequency
- Try DBSCAN or Hierarchical Clustering
- Test UMAP for visualization
- Deploy the segmentation model for real marketing campaigns
