* Part A: Common Table Expressions (CTEs): This segment isolates high-value VIP customer tiers and calculates regional performance metrics by combining multi-stage data aggregations and dynamic table joins.
* Part B: Advanced SQL Window Functions: This segment performs chronological analysis across data partitions.
It utilizes ranking metrics like ROW NUMBER, RANK, DENSE RANK, and NTILE to determine category leaders, alongside navigation flows like SUM OVER
for running totals, moving averages, and historical shifts using LAG and LEAD.* Part A: Common Table Expressions (CTEs):
This segment isolates high-value VIP customer tiers and calculates regional performance metrics by combining multi-stage data aggregations and dynamic table joins.
* Part B: Advanced SQL Window Functions: This segment performs chronological analysis across data partitions.
It utilizes ranking metrics like ROW NUMBER, RANK, DENSE RANK, and NTILE to determine category leaders, alongside navigation flows like SUM OVER 
for running totals, moving averages, and historical shifts using LAG and LEAD.
* Customers Table: This table manages client demographics, featuring the CustomerID as the Primary Key, alongside CustomerName and geographic Region.
* Products Table: This table tracks the inventory catalog, utilizing ProductID as the Primary Key, with attributes
for ProductName, Category, and unit Price.
* Sales Fact Table: This acts as the central ledger that records every business transaction. It links the architecture together using CustomerID and ProductID as Foreign Keys,
and contains operational metrics including SaleID, SaleDate, Quantity, and TotalAmount.
2. ANALYTICAL PIPELINE AND EXECUTION ARCHITECTURE

The project processes data through a multi-layered Transact-SQL pipeline to convert raw sales logs into structured business intelligence deliverables:

* Part A: Common Table Expressions (CTEs): This segment isolates high-value VIP customer tiers and calculates regional performance metrics by combining 
multi-stage data aggregations and dynamic table joins.
* Part B: Advanced SQL Window Functions: This segment performs chronological analysis across data partitions.
It utilizes ranking metrics like ROW NUMBER, RANK, DENSE RANK, and NTILE to determine category leaders, alongside navigation flows like SUM OVER 
for running totals, moving averages, and historical shifts using LAG and LEAD.
*3. ACADEMIC INTEGRITY STATEMENT

"Whoever is faithful in very little is also faithful in much." — Luke 16:10

I hereby declare that this database programming assignment represents my own original technical efforts. All query logic, relational structures, and documentation elements have been independently generated,
and no part of this project has been duplicated from unauthorized external sources.
