# Task 02 . Customer Segmentation

**Internship:** Thiranex Data Analytics Internship  
**Task:** Segment customers based on behavior and demographics using clustering techniques

---

## Objective

Analyze customer data to identify distinct segments using clustering algorithms, uncover purchase patterns and preferences, and visualize the segments with actionable insights.

## Features

- Load and preprocess customer data (CSV / Excel)
- Exploratory Data Analysis (EDA) on demographics and purchase behavior
- Customer segmentation using K-Means clustering (scikit-learn)
- Elbow method to determine optimal number of clusters
- Segment profiling: average spend, frequency, demographics per cluster
- Visualizations: scatter plots, bar charts, cluster heatmaps
- Summary of targeted insights per segment

## Tech Stack

- Language: Python 3
- Libraries: pandas, numpy, scikit-learn, matplotlib, seaborn
- Notebook: Jupyter Notebook
- Optional: Power BI for dashboard-style visualization

## Project Structure

```
Task-02-Customer-Segmentation/
├── notebooks/
│   └── customer_segmentation.ipynb   # Main analysis notebook
├── data/
│   └── customers.csv                 # Customer dataset (add your data here)
├── outputs/
│   └── (cluster plots and exports go here)
└── README.md
```

## How to Run

1. Clone / open the project folder
2. Install dependencies:
   ```
   pip install pandas numpy scikit-learn matplotlib seaborn jupyter
   ```
3. Place your dataset in `data/customers.csv`
4. Launch Jupyter:
   ```
   jupyter notebook notebooks/customer_segmentation.ipynb
   ```
5. Run all cells top to bottom

## Analysis Steps

| Step | Description |
|---|---|
| Data Loading | Import CSV and inspect shape, dtypes, nulls |
| EDA | Distribution plots, correlation heatmap |
| Preprocessing | Scale features, encode categoricals |
| Clustering | K-Means with elbow method for optimal K |
| Profiling | Describe each cluster by key metrics |
| Visualization | 2D scatter (PCA), cluster bar charts |
| Insights | Targeted recommendations per segment |

## Expected Segments (Example)

- **High-Value Loyalists** — frequent buyers, high spend
- **Occasional Shoppers** — low frequency, moderate spend
- **Bargain Seekers** — high frequency, low avg order value
- **At-Risk Customers** — previously active, now dormant

## Key Learnings

- Customer analytics and RFM-style feature engineering
- Unsupervised learning with K-Means clustering
- Dimensionality reduction with PCA for visualization
- Translating data segments into business recommendations
# thiranex-task02
