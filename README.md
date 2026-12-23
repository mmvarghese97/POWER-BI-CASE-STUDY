# POWER-BI-CASE-STUDY
Retail Company Sales: Power BI Case Study

A Power BI report for a bicycle retailer, built as the final project of a Power BI course. It turns four yearly sales files and an Excel workbook into a report designed around what different teams need to know. The data covers 121,253 sales lines from July 2017 to June 2020.

Tools: Power BI, Power Query, DAX, Excel

Report pages
Page	What it shows
CEO requirements	Revenue over time, and profit by country, product, category and sub-category
Marketing requirements	Profit compared with the previous year, and year-to-date performance
Customer analysis	Revenue by customer and average profit over time
Revenue and Profits	Revenue by category, quantity by product, and profit margin trends
Details	Drill-through page with the sales lines behind a number
Power BI skills used
Data preparation: combining CSV files for 2017 to 2020 with Excel product, customer, reseller and territory data
Data modelling: a sales fact table with lookup tables and a dedicated date table
DAX measures: revenue, profit, profit margin, average profit, previous year and year to date, kept in a separate measure table
Interactivity: a drill-through page and a custom tooltip showing profit over time
Files
File	Description
final project.pbix	Power BI report
Data/Sales2017.csv to Data/Sales2020.csv	Yearly sales data
Data/Retail Company Data.xlsx	Customer, product, reseller and territory data
How to view

Download final project.pbix and open it in Power BI Desktop. The data is already loaded in the file. To refresh it, download the Data folder and update the file paths under Transform data > Data source settings.
