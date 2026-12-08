PLAN – Thabo's Corner Store Sales Insights System

Computational Thinking Plan

Decomposition
The project can be divided into five main tasks: cleaning the raw CSV data, creating a relational database, analysing sales information, generating visual reports, and implementing password security. Each task depends on the successful completion of the previous one.

Pattern Recognition
I expect to find common data quality issues such as missing values, duplicate records, inconsistent category names, invalid product references, and multiple date formats. Identifying these patterns will help me apply the same cleaning rules consistently throughout the dataset.

Abstraction
Only information required for sales analysis will be used. Important fields include product ID, product name, category, unit price, quantity sold, sale date, and payment method. Unnecessary information will be ignored to keep the system simple and focused on generating useful business insights.

Algorithm Design
First, I will load and clean the products and sales data by handling missing values, duplicates, and inconsistent formatting. Next, I will create a SQLite database with products and sales tables and insert the cleaned data. I will then write SQL queries to analyse business performance and use Python functions to calculate additional statistics. After that, I will create visualisations showing revenue and sales trends. Finally, I will add password protection using SHA-256 hashing and document all findings in the README file.

Development Order
1.	data_cleaning.py
2.	database.py
3.	analysis.py
4.	visualize.py
5.	security.py
6.	main.py
7.	README.md

This approach ensures that clean and reliable data is available before analysis, visualisation, and reporting are performed.