# E-Commerce Business Intelligence & Customer Analytics

## Project Overview
This project presents an end-to-end data analytics solution using the UCI Online Retail dataset. It focuses on analysing sales performance, product revenue, geographical sales distribution, customer purchasing behaviour and customer segmentation to generate meaningful business insights.

## Project Objectives
- Analyse overall sales performance and monthly revenue trends.
- Identify top-performing products and countries.
- Understand customer purchasing behaviour.
- Perform RFM-based customer segmentation.
- Use SQL queries to extract business insights.
- Develop interactive Power BI dashboards.

## Tools & Technologies
- **Python:** Pandas, NumPy, Matplotlib, Seaborn
- **SQL:** SQLite
- **Excel:** Data analysis and reporting
- **Power BI:** Interactive dashboards
- **Jupyter Notebook:** Python analysis environment
- **GitHub:** Project documentation and version control

## Dataset
**Source:** [UCI Machine Learning Repository – Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)

The dataset contains 541,909 transaction records from a UK-based online retailer, covering December 2010 to December 2011.

## Project Workflow

### 1. Data Cleaning & Preprocessing
- Inspected the dataset and identified missing values and duplicate records.
- Removed duplicate transactions.
- Identified cancelled invoices and invalid quantity and price records.
- Prepared cleaned datasets for further analysis.

### 2. Python Exploratory Data Analysis
- Monthly revenue analysis
- Top 10 products by revenue
- Country-wise sales analysis
- Customer purchase analysis
- RFM customer segmentation
- Weekday and hourly shopping patterns
- Business KPI analysis

### 3. Excel Analysis
Created an Excel workbook containing analytical tables and business findings, including monthly revenue, product performance, country-wise sales, customer analysis and RFM segmentation.

### 4. SQL Analysis
Used SQLite to perform:
- Data retrieval and filtering
- Aggregate functions
- GROUP BY analysis
- CASE WHEN statements
- Subqueries
- Above-average customer and product analysis

### 5. Power BI Dashboards
Developed two interactive report pages:
- Executive Sales Overview
- Customer Analytics Dashboard

## Key Business Insights
- **Highest Revenue Month:** November 2011 – £1,503,866.78
- **Lowest Revenue Month:** February 2011 – £522,545.56
- **Highest Revenue Product:** DOTCOM POSTAGE – £206,248.77
- **Top Revenue Country:** United Kingdom – £9,001,744.09
- **Highest Revenue Customer:** Customer ID 14646 – £280,206.02
- **Highest Revenue Customer Segment:** Champions – £6,476,424.83
- **Highest Revenue Weekday:** Thursday
- **Peak Shopping Hour:** 12:00 PM–1:00 PM
- **Repeat Customers:** 2,846 out of 4,338 identified customers

## Power BI Dashboard Preview

### Executive Sales Overview
![Executive Sales Overview](08_Screenshots/Executive_Sales_Overview.png)

**Developed an interactive executive dashboard to evaluate overall e-commerce sales performance and monitor key business indicators.**

##Key Highlights:

**Monitors key performance indicators (KPIs), including Total Revenue, Total Transactions, Total Customers and Average Order Value.**

**Evaluates monthly revenue trends to identify sales patterns and performance fluctuations.**

**Analyses top-performing products and countries based on revenue contribution.**

**Provides a consolidated view of business performance to support data-driven decision-making.**

### Customer Analytics
![Customer Analytics](08_Screenshots/Customer_Analytics.png)

**Developed an interactive customer analytics dashboard to examine purchasing behaviour, assess customer value and understand customer segmentation using the RFM model.**

##Key Highlights:

**Tracks customer KPIs, including Total Customers, Average Revenue per Customer, Repeat Customers and Average Orders per Customer.**

**Segments customers into meaningful groups, including Champions, Loyal Customers, At Risk and Recent Customers.**

**Identifies high-value customers based on their revenue contribution.**

**Evaluates customer segments through revenue, purchase frequency, recency and monetary value analysis to support customer retention and engagement strategies.**

## Business Recommendations
- Focus on high-revenue products to improve product availability and sales performance.
- Develop customer retention strategies for loyal and high-value customer segments.
- Investigate low-performing months to identify opportunities for improving sales.
- Use geographical sales patterns to support targeted marketing strategies.
- Monitor customer purchasing behaviour to improve customer engagement and repeat purchases.

## Project Limitations & Future Scope
The analysis is based on historical transaction data from a single retail business. Future improvements could include sales forecasting, additional customer information and more advanced customer behaviour analysis.

## Conclusion
This project demonstrates an end-to-end data analytics workflow involving data cleaning, exploratory data analysis, SQL querying, Excel reporting and Power BI dashboard development. It highlights how data analytics can support business understanding and data-driven decision-making.
