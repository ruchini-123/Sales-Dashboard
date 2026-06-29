#  Global Superstore Sales Performance Dashboard 📊

## Project Overview
This project presents an interactive **Sales Performance Dashboard** built using **Microsoft Power BI** to analyze the Global Superstore dataset. The dashboard provides business insights into sales, profit, orders, customer segments, product categories, and regional performance.

The goal of this project is to transform raw sales data into meaningful visual insights that support better business decision-making.

---

## Dashboard Preview
<img width="1000" alt="Dashboard Preview" src="https://github.com/ruchini-123/Sales-Dashboard/blob/main/Screenshot%202026-06-29%20134052.png">


---

## Problem Statement
Businesses generate large volumes of sales data, but raw data alone does not help decision-making.

This project aims to answer key business questions such as:

- What is the total sales performance?
- Which regions generate the highest sales?
- Which product categories are most profitable?
- Which products contribute the most revenue?
- How does profit vary across countries?

---

## Objectives
- Analyze global sales performance
- Measure profitability across categories and regions
- Identify top-performing products
- Visualize sales trends over time
- Build an interactive dashboard for business intelligence

---

## Dataset
Dataset used: **Global Superstore Dataset**

Dataset includes:
- Order ID
- Order Date
- Region
- Country
- Product Name
- Category
- Segment
- Sales
- Profit
- Quantity

Source: Kaggle

---

## Tools & Technologies Used
- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Cleaning
- Data Visualization
- Business Intelligence

---

## Data Preparation
The following preprocessing steps were performed:

- Imported raw dataset into Power BI
- Removed null and duplicate values
- Corrected data types
- Formatted date columns
- Validated country and regional fields
- Created calculated measures using DAX

---

## DAX Measures Used

### Total Sales
```DAX
Total Sales = SUM(Orders[Sales])
```

### Total Profit
```DAX
Total Profit = SUM(Orders[Profit])
```

### Total Orders
```DAX
Total Orders = DISTINCTCOUNT(Orders[Order ID])
```

### Profit Margin
```DAX
Profit Margin = DIVIDE([Total Profit],[Total Sales])*100
```

---

## Dashboard Features
The dashboard includes:

### KPI Cards
- Total Sales
- Total Profit
- Total Orders
- Profit Margin

### Visualizations
- Sales by Region (Bar Chart)
- Sales by Segment (Donut Chart)
- Profit by Category (Column Chart)
- Top 10 Products (Bar Chart)
- Profit by Country (Map)

### Filters / Slicers
- Year
- Category
- Region

---

## Key Insights
### Sales Performance
- Total sales reached approximately **3 Million**
- Total profit exceeded **408K**
- Profit margin remained around **12%**

### Regional Analysis
- Central region generated the highest sales
- Canada showed the lowest sales contribution

### Product Analysis
- Technology category produced highest profit
- Several products significantly outperformed others in revenue generation

### Customer Segment
- Consumer segment contributed the highest share of sales

---

## Business Impact
This dashboard helps business stakeholders to:

- Monitor performance quickly
- Identify profitable regions
- Optimize product strategy
- Improve sales planning
- Support data-driven decisions

---

## Project Deliverables
Repository contains:

- Power BI dashboard file (.pbix)
- Dashboard screenshots
- Project documentation
- README file

---

## Future Improvements
Potential future enhancements:

- Sales forecasting using machine learning
- Customer segmentation analysis
- Advanced drill-through reports
- Real-time dashboard integration

---

## Author
### Ruchini Wijeratne
Aspiring Data Analyst | Power BI Enthusiast | Business Intelligence Learner

---

## Connect With Me
Feel free to connect with me on LinkedIn and share feedback on this project.

#PowerBI #DataAnalytics #BusinessIntelligence #Dashboard
