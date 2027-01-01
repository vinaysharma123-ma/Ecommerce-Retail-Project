E-Commerce Sales & Profitability Analysis | Excel, SQL, Python & Power BI

This project focuses on analysing an E-Commerce retail dataset to identify business trends, evaluate sales and profitability, understand customer purchasing behaviour, and discover opportunities for business growth.

The project involves an end-to-end data analytics workflow, including data cleaning, exploratory data analysis, SQL querying, Excel Pivot Table analysis, KPI calculation, and interactive Power BI dashboard development.

The primary goal is to transform raw transactional data into meaningful business insights that support data-driven decision-making.

1. Business Problem

The E-Commerce business generates a large volume of transactional data across different regions, markets, product categories, customers, and shipping methods.

However, analysing this data manually makes it difficult to identify important business patterns and performance gaps.

The business needs to understand:

Which regions and markets generate the highest sales and profit?

Which product categories contribute the most to overall profitability?

Which products are generating losses?

How are sales performing over time?

How do discounts affect business profitability?

Which customer segments contribute the most revenue?

Which shipping methods are most frequently used?

Business Challenge: Develop an interactive analytics solution to monitor sales performance, identify profitability issues, understand customer and product performance, and support strategic business decisions.

2. Project Objectives

The main objectives of this project are:

Clean and transform raw E-Commerce transactional data into an analysis-ready dataset.

Calculate important business KPIs, including Total Sales, Total Profit, Total Orders, Quantity, Average Discount, and Profit Margin.

Analyse sales performance across different years, months, regions, markets, and product categories.

Identify top-performing and loss-making products.

Evaluate customer purchasing behaviour and segment-wise sales performance.

Analyse the relationship between discount levels and profitability.

Perform SQL-based business analysis using aggregation, filtering, grouping, and sorting.

Develop interactive Power BI dashboards for business performance monitoring.

Generate actionable recommendations to improve business profitability and operational efficiency.

3. Dataset Overview

The project uses an E-Commerce retail transactional dataset containing 51,271 transaction-level records and 21 columns.

Dataset Information

Parameter

Details

Dataset Type

E-Commerce Retail Transactions

Total Records

51,271

Total Columns

21

Distinct Orders

25,029

Distinct Customers

795

Distinct Product IDs

10,290

Average Discount

14.292%

Total Sales

12,635,222

Total Profit

1,467,497.615

Analysis Period

2011–2014

Note: The currency unit is not explicitly specified in the dataset.

Important Dataset Columns

Column

Description

Order_ID

Unique order identifier

Order_Date

Date when the order was placed

Ship_Date

Date when the order was shipped

Ship_Mode

Shipping method

Customer_Name

Customer name

Segment

Customer segment

State

State or location

Country

Country name

Market

Business market

Region

Geographical region

Product_ID

Product identifier

Category

Product category

Sub_Category

Product sub-category

Product_Name

Product name

Sales

Sales amount

Quantity

Number of units sold

Discount

Discount percentage

Profit

Profit generated

Shipping_Cost

Shipping cost

Order_Priority

Order priority

Year

Transaction year

Data Quality & Cleaning

The following data quality checks and treatments were documented:

Checked missing customer names and handled 79 missing values using NA.

Identified 14 missing Profit values and handled them using NA.

Checked invalid shipping dates; none were detected in the documented check.

Reviewed date and numeric data types.

Standardised column formats for analysis.

Prepared a cleaned dataset for further analysis.

4. Tools & Technologies

Tool / Technology

Purpose

Microsoft Excel

Data inspection, cleaning and Pivot Table analysis

SQL

Business queries, aggregations and performance analysis

Python

Data cleaning, transformation and exploratory analysis

Pandas

Data manipulation and cleaning

NumPy

Numerical operations

Matplotlib

Data visualisation

Seaborn

Statistical visualisation

Power BI

Interactive dashboard development

DAX

KPI calculations and business metrics

Power Query

Data transformation and preparation

Git & GitHub

Project version control and documentation

5. Project Workflow

The project follows an end-to-end data analytics workflow.

Step 1: Data Collection

Imported the raw E-Commerce transactional dataset.

Reviewed dataset structure, columns, and data types.

Step 2: Data Cleaning & Transformation

Identified missing values and data inconsistencies.

Handled missing customer names and profit values.

Checked date formats and numeric columns.

Prepared the cleaned dataset for analysis.

Step 3: Exploratory Data Analysis (EDA)

Analysed sales and profit distributions.

Examined category-wise and region-wise performance.

Identified top-performing and loss-making products.

Analysed discount patterns and profitability.

Step 4: SQL Analysis

Created SQL queries to answer business questions.

Used GROUP BY, SUM, AVG, COUNT, ORDER BY, and WHERE.

Analysed customers, products, regions, categories, and shipping modes.

Step 5: Excel Analysis

Created Pivot Tables for KPI calculations.

Analysed monthly and regional sales trends.

Performed category-wise and segment-wise analysis.

Identified top-selling and loss-making products.

Step 6: Power BI Dashboard Development

Imported and transformed the cleaned dataset.

Created DAX measures for business KPIs.

Developed interactive dashboard pages.

Added slicers, filters, tooltips, drill-through, and bookmarks.

Step 7: Business Insights & Recommendations

Evaluated sales and profitability.

Identified business performance gaps.

Developed recommendations based on analytical findings.

6. Data Model

Data Structure

The project primarily uses a transaction-level retail dataset named:

DataAnalysis_Retail3

The dataset contains order, customer, product, geographical, sales, discount, profit, and shipping information.

Analytical Structure:

Transaction-level data: Contains individual product and order records.

Customer attributes: Customer name and customer segment.

Product attributes: Product ID, category, sub-category, and product name.

Geographical attributes: Country, market, state, and region.

Sales metrics: Sales, quantity, discount, and profit.

Shipping attributes: Ship mode, shipping cost, and order priority.

The dashboard analyses these attributes using a common transactional dataset.

Note: The current project uses a consolidated transaction table; a separate star-schema relationship model is not documented.
7. Key DAX Measures (Core KPI Formulas)
Developed DAX measures in Power BI to calculate important E-Commerce business KPIs and evaluate overall sales performance, profitability, customer contribution, and product performance.
DAX Measure	Business Purpose	Key Findings Highlights
Total Sales	Calculates the overall revenue generated from sales transactions.	12.64M total sales; increased consistently from 2011 to 2014, reaching approximately 4.29M in 2014.
Total Profit	Calculates the total profit generated across all transactions.	1.47M total profit, with an overall profit margin of approximately 11.61%.
Total Orders	Counts the distinct orders placed by customers.	25,029 unique orders recorded during the analysis period.
Total Quantity	Calculates the total number of product units sold.	178,242 units sold across different product categories.
Total Customers	Counts the distinct customers who purchased products.	795 unique customers identified in the dataset.
Average Order Value (AOV)	Measures the average sales revenue generated per order.	Approximately 504.82 sales value per order.
Average Discount	Calculates the average discount offered across transactions.	Approximately 14.29% average discount across sales transactions.
Profit Margin %	Measures the percentage of sales revenue converted into profit.	Approximately 11.61% overall profit margin.
Loss-Making Products	Counts products with negative cumulative profit.	677 products recorded negative cumulative profitability, highlighting opportunities for pricing and cost optimisation.
Top-Selling Products	Identifies products generating the highest sales revenue.	Apple, Cisco, Motorola and Nokia smartphones were among the leading products by sales.
Category-wise Profit	Evaluates profitability across different product categories.	Technology generated the highest category profit of approximately 663.2K, followed by Office Supplies.
Year-wise Sales Growth	Measures changes in sales performance across years.	Sales increased from approximately 2.26M in 2011 to 4.29M in 2014, indicating strong business growth.

