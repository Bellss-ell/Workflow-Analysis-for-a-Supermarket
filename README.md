# Workflow-Analysis-for-a-Supermarket

Supermarket Sales Analysis (Excel Project)

An exploratory analysis of sales transactions from three supermarket branches in Myanmar, built entirely in Microsoft Excel using PivotTables, summary statistics, and charts.

Project Overview

The workbook (Supermarket_Project.xlsx) contains 974 transaction records collected between January 1 and March 30, 2019 across three branches: Yangon, Mandalay, and Naypyitaw. Each record captures the branch and city, customer type, gender, product line, unit price, quantity, sales total, payment method, and customer rating.

The goal of the project was to turn that raw transaction log into a small set of visuals that answer three practical business questions: which branch generates the most revenue, how customers prefer to pay, and how satisfied they are.

Dataset snapshot

MetricValueTotal transactions974Date rangeJan 1 – Mar 30, 2019Branches / CitiesMandalay, Naypyitaw, YangonTotal revenue$313,881.66Average transaction value$322.26Average customer rating6.97 / 10Payment methodsCash, Credit Card, E-wallet

Tools Used


Microsoft Excel — PivotTables, descriptive statistics, and native charting (bar, histogram, pie, scatter)


Visualizations

1. Total Revenue by Branch


<img width="736" height="378" alt="Bar Chart for total revenue of Mandaly, Naypyitaw and Yangon" src="https://github.com/user-attachments/assets/04c4a7fe-e112-4d87-9fbd-307986085461" />


A PivotTable-driven bar chart comparing total revenue across the three branches. Naypyitaw leads with $107,993, ahead of Yangon ($103,013) and Mandalay ($102,875) — Mandalay and Yangon are nearly tied, while Naypyitaw pulls noticeably ahead.

2. Customer Rating Distribution

<img width="660" height="443" alt="Histogram ratings" src="https://github.com/user-attachments/assets/4641441e-c1b2-44e9-8885-91b9ece41a25" />


A histogram grouping all 974 customer ratings into bins of 0.75 points, spanning the full 4–10 scale. Ratings are fairly evenly spread across the range with no strong skew, and the bin from 6.25–7 holds the most responses — consistent with an average rating of 6.97.

3. Payment Method Share

<img width="524" height="425" alt="Pie Chart of cash, credit card and ewallet" src="https://github.com/user-attachments/assets/e2257cdb-20cb-4e28-a980-47369930557c" />


A pie chart breaking down total revenue by how customers paid. E-wallet (35%) and Cash (34%) are nearly tied for the largest share, with Credit Card trailing at 31%.

4. Quantity vs. Total Bill

<img width="605" height="435" alt="Scatter plot of Quantity over Sales" src="https://github.com/user-attachments/assets/ee276246-8105-419a-b06f-49b652a49091" />


A scatter plot of items purchased (Quantity) against the resulting transaction total (Sales), with a linear trendline. The relationship is positively correlated (r ≈ 0.70) — as expected, buying more items tends to produce a larger bill, though unit price differences across product lines create plenty of spread around the trendline.

Key Insight

Naypyitaw is the best branch to target because it generates the highest total revenue. With e-wallet users forming the largest payment share, focusing promotions there will maximize overall revenue impact.

Repository Contents

├── README.md
├── Supermarket_Project.xlsx     # source workbook (data, PivotTables, charts, stats)
└── images/
    ├── 01_total_revenue_by_branch.png
    ├── 02_rating_distribution.png
    ├── 03_payment_method_share.png
    └── 04_quantity_vs_sales.png

The workbook itself also includes a deeper statistical layer beyond these four charts — descriptive statistics (mean, median, mode, standard deviation, standard error) and probability distribution modeling (normal, binomial, Poisson, exponential) — on the Stats Summary and Distributions sheets, for anyone who wants to dig further into the numbers behind the visuals.
