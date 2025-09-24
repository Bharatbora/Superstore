# Sales Dashboard – Superstore Dataset

This project focuses on analyzing **sales performance data** using the Superstore dataset. The main objective is to clean the raw dataset, perform exploratory checks, and build an interactive **Power BI dashboard** that highlights key business insights.

## Project Objective

The goal of this project is to:
- Clean and prepare sales data for analysis.
- Explore sales, profit, quantity, and discounts across various dimensions.
- Build a Power BI dashboard to track performance by category, region, and products.
- Provide actionable insights for better business decision-making.

## Dataset Overview

The dataset contains transactional-level details of sales. Key columns include:

- `Row ID`: Unique row identifier.  
- `Order ID`: Unique order identifier.  
- `Order Date`, `Ship Date`: Dates for purchase and shipment.  
- `Ship Mode`: Shipping method used.  
- `Customer ID`, `Customer Name`: Customer details.  
- `Segment`: Customer segment (Consumer, Corporate, Home Office).  
- `Country`, `City`, `State`, `Postal Code`, `Region`: Geographical details.  
- `Product ID`, `Product Name`: Unique product details.  
- `Category`, `Sub-Category`: Product classification.  
- `Sales`: Total sales value.  
- `Quantity`: Units sold.  
- `Discount`: Discount applied.  
- `Profit`: Profit earned.  

## Data Cleaning Process

- Cleaned raw data in **Excel**:
  - Standardized date formats for `Order Date` and `Ship Date`.  
  - Verified consistency of categorical values (`Category`, `Region`, `Segment`).  
  - Handled missing or inconsistent entries.  
  - Checked for duplicates and removed them.  

- Exported the cleaned dataset for use in **Power BI**.

## Tools Used

- **Excel** for initial data cleaning.  
- **Power BI** for dashboard development and visualization.  

## Dashboard Preview

![Dashboard Screenshot](dashboard.png)


## Dashboard Features

The Power BI dashboard includes:

- **KPIs**:  
  - Total Sales: **632.63K**  
  - Total Profit: **85.80K**  
  - Quantity Sold: **10K**  

- **Sales by Month** (line chart): Trends across the year.  
- **Sales by Region** (bar chart): West and East regions dominate in sales.  
- **Sales by Category** (pie chart): Technology (40.53%), Furniture (31.76%), Office Supplies (27.71%).  
- **Top 10 Products** (bar chart): High-revenue products like Canon imageCLASS and Lexmark MX611 lead sales.  
- **Filters**: City, State, Year for dynamic exploration.  

## Key Insights

- The **West** region shows the highest sales contribution.  
- **Technology** category contributes the most to revenue.  
- A few top products generate a disproportionately high share of sales.  
- Sales dip significantly in the last quarter of the year.  
- Profit margins vary significantly across product categories and discounts.  

## Future Improvements

- Add trend analysis for **profitability vs discount levels**.  
- Explore **customer-level insights** (loyalty, repeat purchases).  
- Automate refresh for continuous updates in Power BI.  
- Create drill-through pages for deeper product and customer analysis.  



