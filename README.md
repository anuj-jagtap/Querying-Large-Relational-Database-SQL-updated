**📘 Querying a Large Relational Database (AdventureWorks SQL Project)**
This project focuses on querying and analyzing data from the AdventureWorks2012 database — a widely used sample OLTP database provided by Microsoft.
Using SQL Server Management Studio (SSMS), the project demonstrates how to extract meaningful business insights through advanced SQL querying techniques.



**🔍 Project Overview**
The goal of this project is to work with a large, normalized relational database and perform real-world business analysis tasks such as:
- Retrieving complete customer contact details
- Filtering and analyzing sales by specific time periods
- Examining product-level sales performance
- Calculating monthly and customer-level revenue
- Understanding purchase behavior and sales patterns

This project reflects practical SQL skills used in analytics, reporting, and business intelligence roles.



**📂 Dataset: AdventureWorks2012**
Microsoft-provided OLTP database
Models a fictional manufacturing company
Includes schemas such as:
- Person – contact details
- Sales – orders, customers, salespeople
- Production – products & inventory
- Purchasing – vendors & purchase orders



**🧠 Key SQL Concepts Used**
- Multi-table JOINs (INNER JOIN)
- Aggregations: SUM(), COUNT(), AVG()
- GROUP BY and ORDER BY
- Date filtering with YEAR(), MONTH(), BETWEEN
- String concatenation for name formatting
- Aliases to improve query readability



**📝 Tasks Performed**
- Retrieve complete person details (name, email, phone, phone type)
- Analyze sales orders from a specific month (May 2011)
- Extract product-level sales details for the same period
- Calculate total sales for the month
- Compute monthly sales for 2011, ordered by total revenue
- Find total sales value for a specific customer (e.g., Gustavo Achong)



**📊 Key Insights**
- Identified revenue performance across months in 2011
- Observed customer-level purchase behavior and order frequency
- Analyzed items most sold during May 2011
- Obtained consolidated customer contact information across multiple tables



**🛠️ Tools Used**
- SQL Server Management Studio (SSMS)
- AdventureWorks2012 Database



**🎯 Learning Outcomes**
- Improved understanding of relational database structures
- Strengthened query-writing skills using joins and aggregations
- Gained experience working with enterprise-style datasets
- Learned to extract actionable business insights with SQL
