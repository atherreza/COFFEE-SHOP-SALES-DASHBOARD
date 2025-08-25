# COFFEE-SHOP-SALES-DASHBOARD
📊 Coffee Shop Sales Analytics – SQL + Power BI  This project analyzes coffee shop sales data using SQL (MySQL) for data validation and Power BI (DAX) for dashboard visualization.

🚀 Coffee Shop Sales Analytics Project – SQL + Power BI ☕📊

I’m excited to share my latest Sales Dashboard, which I built using SQL for validation & analysis and Power BI for visualization.

🔹 Step 1: SQL for Validation & Analysis
Before finalizing my Power BI dashboard, I wrote SQL queries to validate KPIs such as:
✅ Total Sales, Orders & Quantity (monthly)
✅ Month-on-Month (MoM) Growth & Difference
✅ Sales by Weekday vs Weekend
✅ Sales by Store Location & Product Category
✅ Hourly Sales Trend & Daily Average Sales

Key SQL Queries:

📌 Month-on-Month Orders

WITH cte AS (
    SELECT 
        MONTH(transaction_date) AS Month,
        COUNT(transaction_id) AS Total_Orders
    FROM sales_data
    GROUP BY MONTH(transaction_date)
)
SELECT 
    Month,
    Total_Orders,
    Total_Orders - LAG(Total_Orders) OVER (ORDER BY Month) AS MoM_Diff,
    ROUND(
        ((Total_Orders - LAG(Total_Orders) OVER (ORDER BY Month)) 
        / LAG(Total_Orders) OVER (ORDER BY Month)) * 100, 2
    ) AS MoM_Growth_Percent
FROM cte;


📌 Sales by Store Location

SELECT 
    store_location,
    CONCAT(ROUND(SUM(transaction_qty * unit_price)/1000,1),"K") AS total_sales
FROM sales_data
WHERE MONTH(transaction_date) = 6
GROUP BY store_location
ORDER BY total_sales DESC;


📌 Top 10 Coffee Products by Sales

SELECT 
    ROW_NUMBER() OVER (ORDER BY SUM(transaction_qty * unit_price) DESC) AS Rank,
    product_type,
    CONCAT(ROUND(SUM(transaction_qty * unit_price)/1000,2),'K') AS total_sales
FROM sales_data
WHERE MONTH(transaction_date) = 5 
  AND product_category = "Coffee"
GROUP BY product_type
ORDER BY total_sales DESC
LIMIT 10;


📌 Weekday vs Weekend Sales

SELECT
    CASE 
        WHEN DAYOFWEEK(transaction_date) IN (1,7) THEN "Weekend"
        ELSE "Weekday"
    END AS day_type,
    ROUND(SUM(transaction_qty * unit_price),2) AS total_sales
FROM sales_data
GROUP BY day_type;


🔹 Step 2: Power BI for Visualization
After validating results with SQL, I used DAX to create advanced measures and interactive visuals.

Key DAX Measures:

📌 Total Orders

Total Orders = COUNTROWS(Transactions)


📌 Current Month Orders (CM Orders)

CM Orders = 
VAR selected_month = SELECTEDVALUE(DateTable[Month])
RETURN
    TOTALMTD(
        CALCULATE([Total Orders], DateTable[Month] = selected_month),
        DateTable[Date]
    )


📌 Previous Month Orders (PM Orders)

PM Orders = 
CALCULATE(
    [Total Orders],
    DATEADD(DateTable[Date], -1, MONTH)
)


📌 MoM Growth & Difference – Orders

MoM Growth & Diff Orders = 
VAR month_diff = [CM Orders] - [PM Orders]
VAR Mom = ([CM Orders] - [PM Orders]) / [PM Orders]
VAR _sign = IF(month_diff > 0, "+", "")
VAR _sign_trend = IF(month_diff > 0, "▲", "▼")
RETURN 
    _sign_trend & " " & _sign & FORMAT(Mom, "#0.0%") 
    & " | " & _sign & FORMAT(month_diff/1000, "0.0K") & " vs LM"


📌 MoM Growth & Difference – Quantity

MoM Growth & Diff Quantity = 
VAR month_diff = [CM Quantity] - [PM Quantity]
VAR Mom = ([CM Quantity] - [PM Quantity]) / [PM Quantity]
VAR _sign = IF(month_diff > 0, "+", "")
VAR _sign_trend = IF(month_diff > 0, "▲", "▼")
RETURN 
    _sign_trend & " " & _sign & FORMAT(Mom, "#0.0%") 
    & " | " & _sign & FORMAT(month_diff/1000, "0.0K") & " vs LM"


📌 Weekday vs Weekend

Weekday / Weekend = 
IF(
    DateTable[Day Name] = "Sat" || DateTable[Day Name] = "Sun",
    "Weekend", 
    "Weekday"
)


✨ Key Insights from March 2023:

Total Sales: $99K (⬆ 29.8% vs last month)

Total Orders: 21,229

Peak sales hours: 9 AM – 12 PM (Morning Rush)

Coffee remains the highest-selling category ☕

Weekends outperform weekdays in total revenue 📈

📊 Tools Used:

SQL (MySQL) → Data Validation & KPI Calculations

Power BI (DAX) → Data Visualization & Insights

💡 What I Learned:

Using SQL window functions (LAG, ROW_NUMBER) for trend analysis.

Validating Power BI dashboards with raw SQL queries.

Building Date Table & Time Intelligence functions in Power BI.

Writing custom DAX measures for MoM growth, differences, and KPI breakdowns.

The importance of accuracy validation before visualization.

🔑 Takeaway:
By combining SQL (for validation) and Power BI (for visualization), I built a dashboard that is not only visually appealing but also accurate and reliable ✅
