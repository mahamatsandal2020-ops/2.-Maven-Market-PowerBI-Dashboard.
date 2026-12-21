📊 Maven Market – Power BI Topline Performance Dashboard


🎯 Project Overview

An end-to-end Business Intelligence solution built in Power BI Desktop to analyze sales performance, profitability, and product return rates for Maven Market across its international stores in Canada, Mexico, and the USA for the year 1998.

📸 Dashboard Preview & Walkthrough

<img width="1129" height="777" alt="dashboard_overview" src="https://github.com/user-attachments/assets/a7087329-c4fe-4fc3-92a8-6d96a38a7504" />


🎥 Interactive Video Demo

https://github.com/user-attachments/assets/b0963beb-a0ac-4a3c-a0eb-825041678287



📂 Data Source

• Dataset: Maven Market Dataset — available on Kaggle via the Maven Market Kaggle Dataset (originally created by Maven Analytics).
• Scope: Multi-table relational dataset covering 1997–1998 transactions, product returns, product catalog, customer demographics, store locations, and calendar dimensions.

🛠️ Technical Stack & Key Skills

• Data Preparation (Power Query / ETL):
	• Combined multiple transaction CSV files and cleaned raw columns.
	• Extracted geographic attributes (store_city, store_country) from full store addresses.
	• Enforced proper data types and optimized query refresh settings.
• Data Modeling:
	• Designed a clean Star & Snowflake Schema connecting fact tables (Transaction_Data, Return_Data) to dimension tables (Calendar, Products, Customers, Stores, Regions).
	• Configured active and inactive date relationships with proper one-to-many cardinalities and unidirectional filtering.
• Data Visualization & UX Design:
	• KPI Cards: Current Month Transactions, Profit, and Returns vs. prior month targets, featuring trend axes and inverted conditional logic (Low is Good) for returns.
	• Top 30 Brands Matrix: Ranked by transaction volume with data bars and gradient conditional formatting for profit margin and return rate.
	• Geospatial & Market Analysis: Interactive map by store location, country & quarter slicers (Q1–Q4), and small-multiples bar chart comparing brand performance across countries.
	• Weekly Trends & Target Gauge: Dual-axis combo chart tracking weekly revenue alongside return rate, paired with a monthly revenue target gauge.
	• Interactive Storytelling: Configured visual interactions and Bookmarks linked to a dedicated Notes page for one-click executive insights.

📐 DAX Measures Architecture

Over 20 custom DAX measures were developed and organized into dedicated display folders to keep the model clean and scalable:
• Core Aggregations: Total Transactions, Total Revenue, Total Cost, Total Profit, and Total Returns.
• Financial & Quality Ratios: Profit Margin (%) and Return Rate (%) using safe division (DIVIDE).
• Time Intelligence (MoM & YTD): Year-to-Date revenue (TOTALYTD), Previous Month comparisons (DATEADD / PREVIOUSMONTH), and dynamic monthly targets (+5% growth).
Sample DAX Formula (Monthly Revenue Target):
dax
Revenue Target = 
CALCULATE(
    [Total Revenue],
    DATEADD('Calendar'[Date], -1, MONTH)
) * 1.05
Utilisez le code avec précaution.

💡 Key Business Insights (1998)

• Top-Performing Brands: Hermanos leads global volume with 5,342 transactions ($21,753 profit), closely followed by Ebony (5,238 transactions) and Tell Tale (5,112 transactions).
• Highest Profitability: Plato achieves the strongest profit margin among the Top 30 brands at 63.55% (3,352 transactions).
• Local Market Highlight: In Portland (USA), Tell Tale and Ebony lead store transactions while keeping return rates exceptionally low (< 0.7%).
• Q4 Seasonality: Weekly revenue peaks in December 1998, surpassing the monthly revenue target while maintaining a steady ~1% return rate.

🚀 How to Use This Repository

1. Download the MavenMarket_Rapport.pbix file from this repository.
2. Open it using Power BI Desktop (free download from Microsoft).
3. Use the Country and Quarter (Q1–Q4) slicers on the Topline Performance page, or navigate to the Notes tab and Ctrl + Click the bookmark buttons to explore key findings.
