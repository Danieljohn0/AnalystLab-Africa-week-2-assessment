# AnalystLab-Africa-week-2-assessment
For week 2 analysis, we analyzed the business intelligence of an e-commerce company.
README: E-commerce Performance, Conversion & Customer Insights Analysis
Project Overview
Every online purchase tells a story. Behind each order is a customer who discovered a product, explored a website, made a purchasing decision, and either completed or abandoned the buying journey.
This project explores that story through an e-commerce dataset, using data analytics to understand business performance, customer behaviour, marketing effectiveness, product sales, and refunds.
The goal was not simply to report how much revenue the business generated. It was to understand what contributed to that revenue, how visitors interacted with the website, which products performed well, and where opportunities existed to improve the customer experience.
The analysis was conducted using Microsoft Excel, SQL, and Power BI, with the final findings presented through an interactive, four-page dashboard.
Business Objectives
The project was guided by the following business questions:
1.	How well is the business performing in terms of revenue, orders, and profitability?
2.	Which marketing channels attract the highest number of website visitors?
3.	How do customer conversion patterns differ across marketing channels and devices?
4.	Which products contribute most to sales and gross profit?
5.	How do visitors navigate the website, and where are potential points of abandonment?
6.	What patterns can be identified in customer refunds?
7.	What practical recommendations can improve revenue, conversion, and customer experience?
Dataset Description
The analysis used six datasets:
Dataset	Description
website_sessions.csv	Website session records, including traffic sources and device information.
website_pageviews.csv	Records of pages visited during website sessions.
orders_mav.csv	Customer order records and associated revenue information.
order_item_refunds.csv	Refund transactions and associated order-item information.
products_cleaned.csv	Product catalogue information.
order_items_cleaned.csv	Individual products purchased within customer orders.
These datasets were integrated to provide a broader view of the business, connecting website activity with actual purchasing and refund records.
Tools and Technologies
•	Microsoft Excel: Initial data inspection, cleaning, validation, and preparation.
•	SQL (MySQL): Data extraction, joins, aggregations, and business-question analysis.
•	Microsoft Power BI: Data modelling, DAX calculations, interactive visualisations, and dashboard development.
Analytical Process
1. Data Cleaning and Preparation
The datasets were examined for missing values, duplicate records, inconsistent data types, invalid entries, and other data-quality issues.
Data preparation focused on improving consistency and ensuring that the different datasets could be meaningfully connected.
2. Exploratory Data Analysis
Exploratory analysis was performed to understand the distribution of sales, website activity, customer purchasing patterns, product performance, and refunds.
Key metrics included total revenue, total orders, average order value, gross profit, gross margin, website sessions, conversion rate, and refund value.
3. SQL Analysis
SQL was used to answer business questions through joins, aggregations, filtering, and calculated metrics.
Particular attention was given to selecting the correct level of analysis. For example, product-level sales were examined using order-item records rather than relying solely on the primary product recorded against an order.
4. Data Modelling and Dashboard Development
The datasets were organised into a relational analytical model to support consistent calculations and cross-filtering.
Power BI was used to create an interactive dashboard with four analytical sections.
Key Findings
The analysis produced several notable findings.
Overall Business Performance
•	Total orders: 32,313
•	Total revenue: $1,938,509.75
•	Average order value: $59.99
•	Gross profit: $1,216,139.50
•	Gross margin: 62.74%
•	Total refund value: $85,338.69
The business generated substantial revenue and maintained a healthy gross margin across the analyzed order records.
Marketing and Website Sessions
•	Google search generated the highest website traffic, with 92,561 sessions.
•	Brand traffic converted at 6.38%, compared with 5.21% for non-brand traffic.
•	Desktop sessions recorded a conversion rate of 6.52%, while mobile sessions recorded 2.20%.
These findings suggest that traffic volume alone does not determine marketing effectiveness. The quality of traffic and the experience offered across devices also matter.
Product and Sales Performance
Product 1 accounted for the largest share of primary-product orders and associated order revenue.
However, the product analysis also showed differences in gross margin across products. This highlights the importance of examining both sales volume and profitability when evaluating product performance.
Individual order-item records provide the more reliable basis for determining actual product-level sales.
Customer Journey and Website Experience
Landing page performance varied considerably:
•	Landing page 5 recorded a conversion rate of 9.97%.
•	Landing page 2 recorded 7.72%.
•	Landing page 3 recorded 3.34%.
This variation suggests that landing page design, messaging, product presentation, and the quality of incoming traffic may influence purchasing decisions.
The website pageview analysis also highlighted a decline in the number of sessions reaching successive purchase-related pages. This provides an opportunity to investigate potential friction in the checkout journey.
Refund Analysis
The business recorded:
•	1,731 refund transactions
•	$85,338.69 in total refund value
•	An average refund value of approximately $49.30
Refund activity was particularly noticeable in September 2014, making that period worth further investigation.
The total refund value represented approximately 4.40% of total recorded order revenue. This is a refund-value-to-revenue ratio, not the percentage of orders refunded.
Business Insights and Recommendations
The findings provide several opportunities for business improvement.
1. Improve the mobile purchasing experience
The difference between desktop and mobile conversion rates deserves attention. The business should investigate mobile page speed, navigation, product presentation, form usability, and checkout functionality.
2. Invest in high-performing marketing channels
Google search generated the largest traffic volume, while brand traffic achieved a higher conversion rate than non-brand traffic. Marketing decisions should consider both acquisition volume and conversion efficiency.
3. Learn from high-performing landing pages
Landing page 5 recorded the strongest conversion rate among the pages examined. Its structure, content, messaging, and user experience could provide useful lessons for improving weaker landing pages.
4. Optimize product strategy using profitability
Product decisions should consider revenue, units sold, gross profit, and gross margin together. High sales volume does not automatically mean the highest profitability.
5. Investigate refund patterns
The September 2014 refund spike should be examined to determine whether it was associated with product quality, customer expectations, fulfilment, or another operational issue.
6. Reduce friction in the customer journey
The business should review the transition from product selection through cart, shipping, billing, and order completion. Improving these stages may help reduce abandonment and increase completed purchases.
Dashboard Structure
The final Power BI dashboard is organized into four pages:
Page	Focus	Key Metrics and Visuals
1. Executive Performance Overview	Overall business health	Revenue, orders, AOV, gross profit, gross margin, and refunds
2. Customer Journey & Refund Analysis	Website experience and post-purchase activity	Purchase funnel, pageviews, refund trends, refund value, and refund patterns


3. Product & Sales Performance	Product contribution and profitability	Product revenue, units sold, gross profit, gross margin, and product rankings
4. Customer Journey & Refund Analysis	Website experience and post-purchase activity	Purchase funnel, pageviews, refund trends, refund value, and refund patterns


4. Website Sessions & Marketing Performance	Traffic acquisition and conversion	Sessions by channel, device, traffic trends, landing page performance, and conversion rates
Limitations and Considerations
A few data limitations should be considered when interpreting the findings:
•	The website pageview dataset contains 1,048,575 records, which is the maximum number of rows supported by an Excel worksheet. The source may therefore be truncated.
•	Website sessions and order records do not necessarily cover identical periods. Conversion comparisons should use a common date range and matched session identifiers.
•	The refund-to-revenue ratio is not equivalent to an order refund rate.
•	Page presence in a session does not necessarily establish the chronological order of visits. The funnel should therefore be interpreted as page reach unless event sequences have been verified.
•	Some annual revenue figures represent partial years and should not be interpreted as full-year performance.
•	Product-level analysis should use order-item records for accurate product attribution.
These limitations are important because reliable business decisions depend not only on the results produced but also on understanding the quality and scope of the underlying data.
Conclusion
This project demonstrates how multiple business datasets can be transformed into meaningful insights that support commercial decision-making.
Beyond measuring revenue and order volume, the analysis highlights the relationship between marketing acquisition, website experience, product performance, and customer purchasing behaviour.
One of the most important lessons from the project is that attracting visitors is only one part of e-commerce success. Businesses must also understand what makes visitors convert, what keeps customers satisfied, which products generate sustainable returns, and what causes customers to request refunds.
The resulting dashboard provides a practical foundation for monitoring business performance, identifying operational weaknesses, and making more informed decisions.
The ultimate objective is simple: turn business data into better decisions.
________________________________________
Skills Demonstrated
•	Data cleaning and preparation
•	Exploratory data analysis (EDA)
•	SQL querying and relational joins
•	Data modelling and relationship management
•	DAX measures and calculated metrics
•	Business intelligence and dashboard development
•	KPI design and performance measurement
•	Customer behaviour and conversion analysis
•	Data storytelling and business recommendations
Project Deliverable
Interactive Power BI Dashboard: E-commerce Performance, Conversion & Customer Insights Analysis.
This project was developed as part of my practical data analytics portfolio to demonstrate how data can be used to understand business performance and uncover opportunities for improvement.

