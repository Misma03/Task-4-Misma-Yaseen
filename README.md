# Project 4: Data Visualization

**Internship:** DecodeLabs Data Analytics Industrial Training (Batch 2026)

##  Objective
Build a set of clear, professional charts from the cleaned dataset to visually communicate business insights — revenue trends, customer behavior, and order patterns — to non-technical stakeholders.

##  Dataset
- **Input file:** `Dataset_for_Analytics_CLEANED.xlsx` (output of Project 1)
- **Rows:** 1,200 orders

##  Tools & Technologies
- Python
- pandas, numpy
- matplotlib, seaborn

##  Charts Created

1. **Bar Chart** > Total Revenue by Product
2. **Bar Chart** > Number of Orders by Product
3. **Pie Chart** > Order Status Distribution
4. **Line Chart** > Monthly Sales Trend
5. **Pie Chart** > Payment Method Distribution
6. **Histogram (with KDE)** > Distribution of Order Values (TotalPrice), with mean/median lines
7. **Boxplot** > Order Value Distribution by Product (outliers visible)
8. **Heatmap** >Correlation Matrix of Numeric Variables
9. **Bar Chart** > Top 10 Customers by Revenue
10. **Bar Chart** > Revenue by Referral Source

All charts were saved to a local `charts/` folder for reuse in reports and presentations.

##  Key Insights

- **Highest revenue product:** Chair — **$195,620.11**
- **Delivered orders:** 19.2% of total
- **Cancelled orders:** 20.8% of total
- **Top revenue-generating referral source:** Instagram
- Order status is fairly evenly split across Delivered, Shipped, Pending, Returned, and Cancelled (~19–21% each), suggesting no single fulfillment stage is disproportionately problematic — though the ~21% cancellation rate is worth monitoring.
- Monthly sales show clear volatility, ranging from ~$28K to ~$68K, without a strong long-term upward or downward trend.
- `UnitPrice` and `TotalPrice` show the strongest correlation (0.72) among numeric variables, as expected.

##  Deliverables
- Visualization notebook containing all 10 charts.
- `charts/` folder with exported chart images.

##  Key Skill Demonstrated
Data visualization design, chart-type selection for different data types (categorical, distribution, trend, relationship), and translating raw statistics into stakeholder-ready visuals.
