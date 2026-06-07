**Retail Sales EDA**

This project performs an Exploratory Data Analysis (EDA) on a retail sales dataset containing order-level details such as order dates, shipping dates, customer information, product categories, sales amounts, quantities, and profit. The purpose of this project is to understand sales trends, profitability, product performance, and shipping behavior.

**Dataset Overview**

The dataset includes the following columns:

Order ID, Order Date, Ship Date, Customer Name, Country, City, State, Category, Product Name, Sales, Quantity, Profit

**Tools Used**

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

**Project Objectives**

*   Analyze monthly and yearly sales trends
*   Identify top-performing product categories
*   Understand profitability across different products
*   Evaluate shipping time patterns
*   Explore relationships between sales, profit, and quantity
*   Generate business insights to support decision-making

**Key Insights**

*   Most orders contain only 1 to 5 items. Large-quantity orders are rare.
*   Sales are highly right-skewed. Most transactions involve small amounts, while a small number of transactions contribute a large share of total revenue.
*   Profit is also right-skewed. Many orders have low profit, and some orders result in negative profit. This suggests issues with pricing or discounting in certain categories.
*   Sales gradually increase throughout the year and reach their highest point in December. This indicates strong seasonal demand toward the end of the year.
*   The year 2014 recorded the highest sales, followed by 2013. Sales dropped slightly in 2012 but increased again, showing overall year-over-year improvement.
*   Categories such as Chairs, Phones, Storage, Tables, and Accessories generate the highest sales. Categories like Fasteners, Labels, and Envelopes show very low sales.
*   Copiers, Accessories, Binders, Paper, and Phones generate the most profit. Some categories, including Bookcases, Tables, and Fasteners, have low or negative profit. High sales do not always mean high profit.
*   Most orders are delivered within 2 to 5 days, with 4 days being the most common shipping duration. Shipping times are generally consistent.
*   Sales and profit show a strong positive correlation. Quantity has very little correlation with either sales or profit. Selling more quantity does not guarantee higher profit.

**Conclusion**

The analysis highlights seasonal sales patterns, steady yearly growth, and large differences in category performance. Some high-selling categories perform poorly in terms of profit, which suggests opportunities for improving pricing strategies. Shipping performance is stable, and customer purchasing behavior is mostly in small quantities. The dataset reveals several areas where business efficiency and profitability can be improved.