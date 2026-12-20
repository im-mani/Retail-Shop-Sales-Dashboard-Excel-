Retail Shop Sales Dashboard (Excel)
An Excel dashboard built on a practice sales dataset of a mobile and electronics shop with 7 branches in Uttar Pradesh and Bihar, covering January to December 2025.
Note: The dataset is dummy data created for practice. It does not belong to any real business.
Project Overview
This project analyses one year of shop sales. I cleaned the raw data, calculated net sales and profit with formulas, and built a dashboard with 2 KPIs and 9 charts. The aim is to show which branches, products, channels and months bring the most sales and profit.
Dataset
• About 3,000 orders after cleaning
• 7 branches: Ballia, Varanasi, Gorakhpur, Lucknow, Prayagraj, Patna and Buxar
• 20 products across 5 categories: Smartphones, Audio, Accessories, Wearables and Home Electronics
• Sales channels: Store, WhatsApp Order, Online (Website) and Phone Call
• Payment modes: UPI, Cash, Debit Card, Credit Card and EMI
Data Cleaning Steps
1.  Removed duplicate orders using Order_ID
2.  Fixed spelling and capital letters in names, branches, categories and payment modes
3.  Converted text dates into proper dates
4.  Replaced blank Salesperson with “Unknown” and blank Discount with 0
5.  Removed rows with a blank Quantity or Unit Price
Calculations
• Cost Price: found with INDEX-MATCH from the Product Master sheet
• Net Sales = Quantity x Unit Price x (1 - Discount%), with returned orders counted as 0
• Cost = Quantity x Cost Price
• Profit = Net Sales - Cost
• Summary tables made with SUMIFS and COUNTIFS
Dashboard Contents
KPIs: Total Net Sales and Total Profit
Charts:
• Monthly Net Sales vs Profit
• Sales Share by Category (pie)
• Sales by Payment Mode (doughnut)
• Branch-wise Net Sales vs Profit
• Sales by Channel
• Top 8 Products by Net Sales
• Top Salespersons by Net Sales
• Sales by Customer Segment
• Customer Ratings
Key Insights
(Add 3 points here from your own dashboard, for example: the best branch, the best month and the top category. Use the numbers you see in your charts.)
Tools Used
• Microsoft Excel
• Formulas: INDEX-MATCH, SUMIFS, COUNTIFS, IF
• Excel charts and dashboard design
Files in This Repository
• Retail_Shop_Dashboard.xlsx: the full Excel file
• dashboard-preview.png: a screenshot of the dashboard
• README.md: this file
What I Learned
• How to clean messy data step by step
• How to link two tables with INDEX-MATCH
• How to summarise data with SUMIFS and COUNTIFS
• How to choose the right chart and design a clean dashboard
Next Steps
• Add GST and shipping to calculate net profit
• Build the same analysis in SQL
• Make an interactive version with slicers
