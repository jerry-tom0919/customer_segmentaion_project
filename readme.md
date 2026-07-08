# Customer Segmentation using RFM Analysis & K-Means Clustering

Segmenting e-commerce customers into actionable groups using RFM (Recency, Frequency, Monetary) analysis and K-Means clustering — turning raw transaction data into targeted marketing strategy.

## 📌 Overview

This project analyzes over 1 million e-commerce transactions to identify distinct customer segments based on their purchasing behavior. Instead of treating all customers the same, businesses can use these segments to prioritize retention efforts, target win-back campaigns, and reward high-value customers.

## 📊 Dataset

**Online Retail II (UCI)** — real transactional data from a UK-based online retailer, covering invoices, products, quantities, prices, customer IDs, and countries.

- Source: [Kaggle - Online Retail II UCI](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci)
- Raw size: ~1.06 million transactions
- After cleaning: ~805,000 valid transactions across 5,878 unique customers

## 🛠️ Tools & Libraries

- **Python 3.11**
- `pandas`, `numpy` — data cleaning & manipulation
- `scikit-learn` — K-Means clustering, feature scaling
- `matplotlib`, `seaborn` — data visualization

## 🔍 Project Workflow

1. **Data Cleaning** — removed missing Customer IDs, cancelled orders, and invalid quantity/price entries
2. **RFM Feature Engineering** — calculated Recency, Frequency, and Monetary value per customer
3. **Outlier Handling** — capped extreme values using the IQR method to prevent distortion in clustering
4. **Feature Scaling** — standardized RFM values using `StandardScaler` for fair distance calculation
5. **Optimal K Selection** — used the Elbow Method to determine the ideal number of clusters (K=4)
6. **K-Means Clustering** — segmented customers into 4 distinct groups
7. **Cluster Profiling** — translated cluster numbers into business-readable segments
8. **Visualization** — bar charts and 3D scatter plot to visualize segment distribution and characteristics

## 🎯 Customer Segments Identified

| Segment | Customers | Avg Recency | Avg Frequency | Avg Monetary | Description |
|---|---|---|---|---|---|
| 🏆 **Champions** | 828 | 43 days | 14.3 orders | ₹4,880 | Best customers — recent, frequent, high spend |
| 💚 **Loyal Customers** | 1,048 | 76 days | 7.4 orders | ₹2,698 | Consistent buyers, close to Champion status |
| ⚠️ **At Risk** | 2,216 | 94 days | 2.6 orders | ₹709 | Largest segment, disengaging — highest re-engagement opportunity |
| 💤 **Lost** | 1,786 | 482 days | 1.9 orders | ₹581 | Inactive for 1.3+ years, low priority for campaigns |

## 💡 Key Business Insight

While **Champions** drive the highest revenue per customer, the **At Risk** segment is the largest group (2,216 customers) and represents the highest-ROI opportunity — a targeted win-back campaign here could recover significant revenue before these customers slip into the Lost category entirely.

## 📷 Visualizations

*(Add screenshots of your bar charts and 3D scatter plot here — drag them into this section on GitHub, or reference an `images/` folder)*

```
![Segment Distribution](images/segment_distribution.png)
![3D Cluster Plot](images/3d_clusters.png)
```

## 🚀 How to Run

1. Clone this repository
2. Download the dataset from the Kaggle link above and place it in a `data/` folder
3. Install dependencies:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
4. Open `customer_segmentation.ipynb` in Jupyter or VS Code and run all cells

## 👤 Author

**Sanju**
Final-year B.Tech, AI & Data Science
[GitHub Portfolio](https://github.com/jerry-tom0919)