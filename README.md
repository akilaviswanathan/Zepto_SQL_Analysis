Zepto SQL Data Analysis using PostgreSQ

📌 Project Overview:

The Zepto SQL Data Analysis project focuses on analyzing Zepto's product dataset using PostgreSQL. The project demonstrates how SQL can be used for data cleaning, exploratory data analysis (EDA), and extracting meaningful business insights from retail data. Through various SQL queries, the analysis explores product pricing, discounts, inventory status, category-wise distribution, and revenue estimation to support data-driven decision-making.

Dataset:

The dataset contains detailed information about products available on the Zepto platform, including:

Product ID
Product Name
Category
Maximum Retail Price (MRP)
Discount Percentage
Discounted Selling Price
Available Quantity
Product Weight
Stock Availability
Quantity per Pack


🎯 Objectives:

1.Clean and prepare the dataset for analysis.
2.Explore product and category information.
3.Analyze pricing and discount trends.
4.Evaluate inventory availability.
5.Estimate category-wise revenue potential.
6.Generate business insights using SQL queries.
7.Strengthen SQL skills through real-world analytical problems.


🛠️ Tools & Technologies:

1.Database: PostgreSQL
2.Language: SQL
3.Database Management Tool: pgAdmin
4.Dataset Format: CSV

🗄️ Database Schema:

The dataset is stored in a PostgreSQL table containing product-related information such as category, pricing, discounts, stock availability, and product weight. The schema is designed to support efficient querying and business analysis.

🧹 Data Cleaning Process:

Before analysis, the dataset was cleaned using SQL by:

Checking for missing (NULL) values.
Identifying duplicate records.
Validating product information.
Exploring distinct product categories.
Verifying stock availability.
Ensuring data consistency for accurate analysis.

📊 SQL Analysis:

The project answers several important business questions, including:

1.How many products are available?
2.How many unique product categories exist?
3.Which products have the highest discounts?
4.Which products are currently out of stock?
5.Which categories contain the most products?
6.What is the average selling price across categories?
7.Which products have the highest MRP?
8.Which categories generate the highest estimated revenue?
9.How does price vary based on product weight?
10.What are the overall inventory and stock trends?

💡 Key Insights

Identified categories with the highest number of products.
Discovered products offering the largest discounts.
Compared MRP with discounted selling prices to understand pricing strategies.
Analyzed inventory availability across different product categories.
Estimated revenue contribution by category.
Evaluated pricing trends and product weight relationships.

📁 Project Structure

Zepto-SQL-Data-Analysis/
│
├── Dataset/
│   └── zepto_v1.csv
│
├── SQL/
│   └── zepto_SQL_analysis.sql
│
└── README.md

🚀 How to Run

Clone this repository to your local machine.
Open PostgreSQL or pgAdmin.
Create a new database.
Import the provided CSV dataset into PostgreSQL.
Execute the SQL script (zepto_SQL_analysis.sql).
Review the query results and business insights.

