# Blinkit_Sales_Analysis
Python EDA project analyzing 8,500+ Blinkit sales records using Pandas, NumPy, Matplotlib, and Seaborn. Includes data cleaning, KPI calculation (total sales, average sales, ratings), and visualizations of sales by item type, fat content, outlet size, location tier, and establishment year to uncover top-performing products and outlets.

# Project Overview
This project analyzes 8,523 sales records across 12 columns, covering product details, outlet details, sales, and customer ratings. The goal is to turn raw sales data into clear, decision-ready insights.

# Tools and Technologies
1.Python

2.Pandas (data manipulation)

3.NumPy (numerical operations)

4.Matplotlib (charts)

5.Seaborn (statistical visualization)

6.Jupyter Notebook

# Project Workflow
1.Import libraries and raw data

2.Inspect data (head, tail, shape, columns, dtypes)

3.Clean inconsistent values

4.Calculate business KPIs

5.Build visualizations

6.Extract insights and recommendations

# KPIs

1.total_sales = df['Sales'].sum()

2.avg_sales = df['Sales'].mean()

3.no_of_items_sold = df['Sales'].count()

4.avg_ratings = df['Rating'].mean()

# Sample Charts

1.TOTAL SALES BY FAT CONTENTS


sales_by_fat = df.groupby('Item Fat Content')['Sales'].sum()

plt.pie(sales_by_fat, labels = sales_by_fat.index,
                        autopct = '%.1f%%',
                        startangle = 90)

plt.title('Sales by Fat Content')
plt.axis('equal')
plt.show()
