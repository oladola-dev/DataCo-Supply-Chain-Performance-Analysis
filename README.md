# DataCo-Supply-Chain-Performance-Analysis
An end-to-end data analytics project analyzing DataCo's supply chain performance using SQL, Excel, Power Query, and Power BI. It explores sales, profitability, delivery efficiency, shipping delays, product categories, and market trends through data cleaning, transformation, SQL querying, and interactive dashboard visualization.


# DATACO SUPPLY CHAIN PERFORMANCE ANALYSIS
## A Business Intelligence Dashboard Report (2015 – 2018)

**Prepared by:** Olalekan Olayinka Daniel 
**Project Title:** DataCo Supply Chain Performance Analysis 
**Analytical Tool:** Microsoft, SQL (SSMS), Power BI 
**Study Period:** 2015–2018



## ABSTRACT

Effective supply chain management is essential to the success of modern businesses, particularly those involved in the distribution and sale of products across different markets. The ability to monitor orders, sales, profitability, shipping activities and delivery performance provides valuable information for business planning and decision-making.

This project presents an analysis of DataCo's supply chain operations covering the period 2015–2018. This analysis focuses on key performance indicators, including total orders, total sales, total profit, late delivery percentage and average delivery delay. It also examines delivery status, shipping mode performance, market distribution, monthly sales trends and the contribution of different product categories to sales and profitability.

Microsoft Power BI was used to develop an interactive dashboard that presents the major findings through KPI cards, charts, geographical visualization and interactive filters. The dashboard records approximately 65.75 thousand orders, total sales of $36.93 million and total profit of $3.98 million. It also indicates a late delivery percentage of 57.31% and an average delay of 0.57 days.

The findings demonstrate the importance of monitoring delivery performance alongside sales and profitability. Although the business records considerable sales and positive profit, the reported late delivery percentage indicates an area requiring management attention. The report concludes with recommendations aimed at improving delivery reliability, strengthening shipping operations, monitoring product performance and supporting evidence-based business decisions.

**Keywords:** Supply Chain Management, Data Analytics, Business Intelligence, Power BI, Sales Analysis, Profitability, Delivery Performance, Data Visualization.

---

# CHAPTER ONE: INTRODUCTION

## 1.1 Background of the Study

Supply chain management plays a significant role in the operations of modern businesses. It involves the coordination of activities associated with the movement of goods and services from suppliers to customers. These activities include order processing, inventory management, transportation, warehousing, distribution and final delivery.

In an increasingly competitive business environment, organizations must ensure that products reach customers at the appropriate time, in the right quantity and at an acceptable cost. Failure to achieve these objectives may result in customer dissatisfaction, increased operational expenses, loss of revenue and reduced business competitiveness.

The availability of large volumes of business data has created opportunities for organizations to examine their operations more effectively. Through data analytics, businesses can identify patterns, evaluate performance, discover operational weaknesses and make informed decisions.

DataCo provides a useful basis for examining supply chain operations because its dataset contains information relating to orders, customers, products, sales, profits, shipping activities and delivery performance. These variables make it possible to investigate different aspects of business operations and understand how they contribute to overall organizational performance.

This project therefore examines DataCo's supply chain performance between 2015 and 2018 through the application of data preparation, analysis and visualization techniques. Microsoft Power BI was employed to transform the available information into an interactive dashboard that communicates important business indicators in an understandable format.

## 1.2 Statement of the Problem

Businesses may record substantial sales and process numerous customer orders without necessarily achieving satisfactory operational performance. High sales figures alone do not provide sufficient information about the efficiency of a supply chain.

For instance, an organization may generate considerable revenue while experiencing frequent delivery delays. Similarly, some product categories may generate higher sales but contribute less to overall profit than others.

Without proper analysis, management may find it difficult to identify the factors responsible for delivery problems, determine which shipping methods perform poorly, understand product profitability and recognize changes in sales patterns.

The DataCo project addresses these concerns by examining important supply chain indicators and presenting the results through an interactive Power BI dashboard.

Particular attention is given to delivery performance because the dashboard records a late delivery percentage of 57.31%. This figure raises an important operational concern and highlights the need to examine the effectiveness of the organization’s shipping and distribution activities.

## 1.3 Aim of the Project

The main aim of this project is to analyze DataCo's supply chain performance between 2015 and 2018 using data analytics and Microsoft Power BI, with particular emphasis on sales performance, profitability, delivery efficiency and shipping operations.

## 1.4 Objectives of the Project

The specific objectives are to:

1. Examine the overall performance of DataCo's supply chain operations.
2. Determine the total number of orders processed during the period under consideration.
3. Evaluate the organization’s total sales and profit.
4. Examine the distribution of orders according to delivery status.
5. Investigate late delivery performance across different shipping modes.
6. Examine the geographical distribution of the organization’s markets.
7. Analyze monthly sales patterns between 2015 and 2018.
8. Identify product categories that contribute significantly to sales.
9. Evaluate the profitability of different product categories.
10. Develop an interactive dashboard that supports business monitoring and decision-making.
11. Provide recommendations for improving supply chain efficiency and business performance.

## 1.5 Scope of the Study

This project covers DataCo's supply chain activities over the four-year period from 2015 to 2018.

The analysis focuses on five major areas:

- **Order performance:** Examination of the volume of orders processed.
- **Financial performance:** Evaluation of total sales and profit.
- **Delivery performance:** Assessment of delivery status, late deliveries and average delay.
- **Shipping performance:** Comparison of late delivery percentages across shipping modes.
- **Product performance:** Examination of sales and profit contributions across product categories.

The dashboard also provides filters for Year, Market, Shipping Mode and Customer Segment. These features allow the displayed results to be examined under different business conditions.

## 1.6 Significance of the Study

This project is relevant to business owners, supply chain managers, logistics personnel, data analysts and other decision-makers.

For management, the dashboard provides a convenient means of monitoring important business indicators without having to examine large volumes of raw records individually.

For logistics personnel, the delivery performance analysis highlights the importance of monitoring shipping methods and identifying areas where delivery processes may require improvement.

For sales and marketing departments, the product category analysis provides information that may support sales planning, product promotion and resource allocation.

From an analytical perspective, this project demonstrates how raw business data can be transformed into meaningful information through data preparation, calculations, visualization and interpretation.



# CHAPTER TWO: DATA DESCRIPTION AND METHODOLOGY

## 2.1 Description of the Dataset

The DataCo supply chain dataset contains business information relating to customer orders, products, sales transactions, shipping activities and delivery performance.

The dataset provides a foundation for examining the relationship between commercial performance and operational efficiency.

The major categories of information relevant to this project include:

Data Category	Description
Order information	Details relating to customer orders and order identification
Customer information	Information relating to customers and customer segments
Product information	Product names and categories
Sales information	Revenue generated from product transactions
Profit information	Profit associated with individual orders
Shipping information	Shipping modes and scheduled shipping periods
Delivery information	Actual shipping duration and delivery status
Geographical information	Market and location-related details
Date information	Dates associated with orders and business transactions

These variables provide the information required to evaluate the organization’s sales, profitability and delivery performance.

## 2.2 Data Preparation and Cleaning

Data preparation is an important stage of any analytical project because the quality of the final results depends largely on the quality of the underlying data.

Before developing the dashboard, attention was given to preparing the dataset for analysis. The preparation process involved examining the available columns, identifying relevant variables, organizing date information and ensuring that the data could be used effectively within Power BI.

The major preparation activities included:

### 2.2.1 Examination of the Dataset

The dataset was examined to understand its structure, identify relevant columns and determine which variables would be required for the proposed analysis.

Particular attention was given to order identification, sales, profit, shipping mode, delivery status, order dates and product categories.

### 2.2.2 Data Cleaning

Data cleaning is necessary to reduce inconsistencies that may affect analytical results.

This preparation process considered issues such as duplicate records, missing or inconsistent information, incorrect data types and unusual numerical values. These issues are important when preparing business data for reliable reporting.

### 2.2.3 Date Transformation

Date variables were prepared for time-based analysis. This made it possible to examine sales performance across different periods and organize the information according to years and months.

The date hierarchy available in Power BI was used to support the examination of monthly sales trends between 2015 and 2018.

### 2.2.4 Delivery Delay Calculation

Delivery delay is an important measure of supply chain performance.

The difference between actual shipping duration and scheduled shipping duration provides an indication of whether an order was delivered earlier or later than expected.

The calculation is expressed as:

**Delay Days = Actual Shipping Days − Scheduled Shipping Days**

A positive result indicates that actual shipping took longer than scheduled, while a negative result indicates that actual shipping was shorter than scheduled.

### 2.2.5 Data Loading into Power BI

After preparation, the dataset was loaded into Microsoft Power BI for analysis and visualization.

Power BI provided an environment for creating calculations, developing visual reports and arranging the resulting indicators into a single interactive dashboard.

## 2.3 Analytical Tools Used

This project made use of the following tools:

**Microsoft Excel:** Used during the handling and preparation of the dataset.

**Power Query:** Used for data transformation and preparation before analysis.
**SQL (SSMS):** Used for answering business questions.

**Microsoft Power BI Desktop:** Used to create measures, develop visualizations, organize the dashboard and present the findings.

**Data Analysis Expressions (DAX):** Used to create calculations and performance measures required for the dashboard.

## 2.4 Key Performance Indicators

Key Performance Indicators (KPIs) are measurable values used to evaluate how effectively an organization is achieving its objectives.

Five major KPIs were displayed prominently on the DataCo dashboard.

They are:

1. Total Orders.
2. Total Sales.
3. Total Profit.
4. Late Delivery Percentage.
5. Average Delay Days.

These indicators provide a summary of the organization’s commercial and operational performance.

## 2.5 Analytical Measures

The following expressions describe the principal calculations used in the dashboard.

**Total Orders**

Total Orders = DISTINCTCOUNT(OrderID)

This measure counts unique order identifiers and provides an indication of the volume of business transactions.

**Total Sales**

Total Sales = SUM(Sales)

This measure calculates the total sales revenue recorded in the dataset.

**Total Profit**

Total Profit = SUM(Order Profit Per Order)

This measure calculates the total profit recorded across the relevant order transactions.

**Late Delivery Percentage**

Late Delivery Percentage =

(Late Orders ÷ Total Orders) × 100

This measure indicates the proportion of orders classified as late deliveries.

**Average Delay Days**

Average Delay Days =

Average of the calculated delivery delay values.

This measure provides an indication of the average difference between actual and scheduled shipping durations, subject to the treatment of early and late deliveries in the underlying calculation.


# CHAPTER THREE: DASHBOARD DESIGN AND ANALYSIS

## 3.1 Overview of the Dashboard

The DataCo Supply Chain Performance Dashboard was designed to provide a centralized view of the organization’s major business activities.

The dashboard combines financial indicators, delivery performance charts, geographical information and product category analysis.

It’s design is organized into three major sections.

The first section contains the KPI cards, which provide an immediate summary of the organization’s performance.

The second section contains the delivery-related visualizations, which examine delivery status, late delivery percentages across shipping modes and geographical market information.

The third section contains the sales and profitability visualizations, which provide information about monthly sales trends, top-performing product categories and profit contributions.

The dashboard also includes interactive slicers for Year, Market, Shipping Mode and Customer Segment. These allow users to filter the information and examine specific aspects of the business.

## 3.2 Analysis of Total Orders

The dashboard records approximately 65,750 orders during the period under consideration.

The total number of orders provides an indication of the volume of business transactions handled by the organization.

A relatively high order volume suggests that the organization handles a substantial number of customer transactions. However, order volume should not be considered independently of other performance indicators.

The effectiveness of an organization’s supply chain also depends on its ability to process and deliver those orders efficiently.

For this reason, the total orders indicator should be examined alongside delivery status, shipping performance, sales and profitability.

## 3.3 Analysis of Total Sales

The dashboard records total sales of approximately $36.93 million.

This represents the total revenue generated from the transactions covered by the analysis.

Sales performance is an important indicator because it provides information about the organization’s ability to generate revenue from its products and customer transactions.

The sales figure indicates substantial commercial activity during the study period.

However, sales revenue alone does not determine the overall success of a business. Expenses, operating costs, transportation costs and other financial commitments must also be considered when evaluating business performance.

Consequently, the total sales figure is interpreted alongside the total profit indicator.

## 3.4 Analysis of Total Profit

The dashboard records total profit of approximately $3.98 million.

This indicates that the transactions represented in the dashboard generated positive aggregate profit.

When compared with total sales of $36.93 million, the approximate profit margin based on the displayed figures is:

Profit Margin = (Total Profit ÷ Total Sales) × 100

= ($3.98 million ÷ $36.93 million) × 100

= Approximately 10.77%.

This calculated figure suggests that approximately 10.77% of the displayed sales value is represented by the displayed profit value.

It should be noted that this is an approximate ratio based on the rounded KPI figures. It should not be interpreted as a fully reconciled net profit margin unless the underlying profit measure includes all relevant business expenses.

The relationship between sales and profit is important because it helps management assess whether the organization is converting its revenue into financial returns effectively.

## 3.5 Analysis of Late Delivery Percentage

One of the most important findings from the dashboard is the late delivery percentage of 57.31%.

This indicates that more than half of the orders represented by the late delivery measure were classified as late.

The figure raises concerns about the efficiency of the organization’s delivery operations.

Late deliveries can affect customer satisfaction, increase operational costs and weaken confidence in the organization’s ability to fulfil orders within scheduled periods.

Several operational factors may contribute to late deliveries, including transportation difficulties, inefficient scheduling, inventory availability, warehouse processing delays and other distribution challenges.

However, the dashboard alone does not establish which of these factors is responsible for the observed result. Further investigation would be necessary to identify the specific causes.

The 57.31% figure therefore represents an important performance indicator requiring management attention.

## 3.6 Analysis of Average Delay Days

The dashboard reports an average delay of 0.57 days.

This indicates an average delay of slightly more than half a day, according to the calculation represented by the KPI.

Although the value may appear relatively small, its importance should not be overlooked.

When a business processes thousands of orders, even a modest average delay can affect a substantial number of customers and create additional pressure on logistics operations.

The average delay measure should therefore be considered alongside the late delivery percentage.

While the average delay indicates the magnitude of the delay measure, the late delivery percentage indicates how frequently orders fall into the late delivery category.

Together, the two indicators provide a more useful understanding of delivery performance.


## 3.7 Delivery Status Split

The Delivery Status Split visualization presents the distribution of orders according to their delivery classifications.

The categories displayed include:

- Advance shipping.
- Late delivery.
- Shipping cancelled.
- Shipping on time.

This visualization is important because it provides a broader view of order fulfilment rather than focusing only on late deliveries.

The inclusion of cancelled orders is particularly relevant because cancelled transactions may indicate issues that require separate investigation.

A business that records a high number of successful deliveries may still experience operational weaknesses if a significant proportion of orders are cancelled or delivered late.

The delivery status visualisation therefore provides a useful starting point for evaluating the effectiveness of the order fulfilment process.

The displayed chart should, however, be checked against the underlying data labels to ensure that the percentage attached to each delivery category is clearly represented. The overall late delivery KPI of 57.31% should not automatically be interpreted as the percentage for every segment of the donut chart.

## 3.8 Late Delivery Percentage by Shipping Mode

The dashboard compares late delivery percentages across four shipping modes:

1. First Class.
2. Same Day.
3. Second Class.
4. Standard Class.

The displayed values are approximately:


Shipping mode	Late delivery percentage
First Class	100.00%
Same Day	48.37%
Second Class	79.99%
Standard Class	39.85%


The results reveal differences in late delivery performance across the shipping methods.

First Class records the highest displayed late delivery percentage at 100.00%. This is a significant observation because a shipping option generally associated with faster service should be examined carefully when its late delivery percentage is this high.

Second Class also records a relatively high late delivery percentage of approximately 79.99%.

Same Day records approximately 48.37%, while Standard Class records the lowest displayed percentage at approximately 39.85%.

These findings suggest that the organization should not assume that a shipping method will automatically deliver better performance simply because of its service classification.

The results require further investigation to determine whether the differences are associated with order volumes, geographical distances, scheduling arrangements, transportation capacity or other operational factors.

It is also important to consider the number of orders handled by each shipping mode. A percentage based on a small number of orders may have a different operational significance from the same percentage based on thousands of transactions.

Management should therefore examine both the late delivery percentage and the corresponding order volume before making decisions about shipping arrangements.

## 3.9 Late Delivery Percentage by Market

The dashboard includes a geographical visualization intended to provide a market-level perspective on delivery performance.

The market categories displayed include:

- Africa.
- Europe.
- LATAM.
- Pacific Asia.
- USCA.

This geographical dimension is important because supply chain operations may differ significantly across regions.

Factors such as transportation infrastructure, distance, customs procedures, local distribution arrangements and access to logistics services may influence delivery performance.

A market-level analysis can help management identify geographical areas that require additional attention.

However, the screenshot does not display clearly readable late delivery percentages for the individual markets. The map also appears to show a United States geographical outline while the legend lists the broader market categories.

Consequently, the map should be treated as a geographical overview rather than conclusive evidence that one market has a higher late delivery percentage than another.

For a stronger market comparison, the visualization should be checked to ensure that the correct market field, geographical location and late delivery measure are being used.

A bar chart showing the actual late delivery percentage for each market would also provide a clearer basis for comparison.

## 3.10 Monthly Sales Trend Analysis (2015 – 2018)

The Monthly Sales Trend visualization presents the movement of sales across the period 2015 – 2018.

The chart shows that sales activity continued throughout the period, with noticeable fluctuations in the monthly figures.

The pattern appears relatively consistent across much of 2015, 2016 and 2017. However, more pronounced fluctuations are visible towards the end of the displayed period in 2018.

These fluctuations may be associated with changes in customer demand, product availability, promotional activities, seasonal purchasing behaviour or other business conditions.

The available chart does not establish the precise cause of these movements. Further investigation would be required to determine the factors responsible.

Nevertheless, the visualization provides useful information for sales planning and business forecasting.

Management can use monthly sales information to identify periods of stronger demand, prepare for changes in purchasing activity and improve inventory planning.

The analysis also demonstrates the importance of time-based reporting in understanding the development of business performance.

## 3.11 Top 10 Categories by Sales

The Top 10 Categories by Sales visualization identifies the product categories that contribute to the organization’s sales performance.

The displayed categories include:

- Fishing.
- Cleats.
- Camping and Hiking.
- Cardio Equipment.
- Women's Apparel.
- Men's Footwear.
- Water Sports.
- Indoor/Outdoor Games.
- Shop By Sport.
- Computers.

This analysis is useful because not all product categories necessarily contribute equally to total revenue.

Identifying the categories with stronger sales performance allows management to understand which products attract significant purchasing activity.

Such information can support inventory management, marketing decisions, product promotion and sales planning.

For example, product categories with strong sales contributions may require closer attention to stock availability to reduce the possibility of lost sales resulting from stock shortages.

Categories with relatively weaker sales may require further investigation to determine whether their performance is influenced by pricing, customer demand, competition or product availability.

The chart provides a useful ranking perspective. However, the numerical labels and percentage formatting should be verified against the underlying sales values before exact category-by-category revenue figures are quoted.

## 3.12 Profitability by Product Category

The Profit by Categories visualization provides information about the profit generated by individual product categories.

The visible results include:

Product category	Displayed profit
Fishing	$756,220.77
Cleats	$496,265.55
Clamping & Hiking	$427,951.11
Cardio Equipment	$384,729.70
Women’s Apparel	$352,050.62
Water Sports	$325,146.96
Indoor/Outdoor Games	$318,451.43
Men's Footwear	$313,249.88
Shop By Sport	$313,152.60


Fishing records the highest displayed profit among the categories visible in the chart, with approximately $756,220.77.

Cleats follows with approximately $496,265.55, while Camping and Hiking records approximately $427,951.11.

These figures indicate that the listed categories make meaningful contributions to the organization’s recorded profit.

The results are important because sales performance and profit performance do not always produce identical rankings.

A product category may generate high sales but contribute relatively less profit due to costs associated with purchasing, distribution, transportation or other operational activities.

For this reason, examining profitability separately from sales provides a more complete understanding of product performance.

The organization should continue monitoring categories that contribute significantly to profit while also examining the costs associated with maintaining their performance.

It is important to note that the figures above represent the categories visible in the dashboard screenshot. They should not be treated as a complete ranking of every category unless the full visual has been inspected.


# CHAPTER FOUR: INTERACTIVE FEATURES AND BUSINESS INTELLIGENCE

## 4.1 Use of Interactive Slicers

One of the major strengths of the dashboard is its interactive filtering functionality.

Four slicers are provided:

- Year.
- Market.
- Shipping Mode.
- Customer Segment.

These slicers allow users to examine the dashboard under different conditions.

For example, selecting a particular year allows the user to examine the corresponding sales, profit and delivery performance for that year.

Selecting a market allows the user to focus on the relevant geographical segment of the business.

The Shipping Mode slicer provides an opportunity to examine the performance of individual delivery methods, while the Customer Segment slicer makes it possible to investigate differences in performance across customer groups.

These features make the dashboard more flexible than a static report because users can explore the information based on their specific analytical interests.

## 4.2 Importance of the Dashboard

The dashboard provides several benefits to the organization.

First, it brings multiple business indicators together in a single reporting environment.

Second, it makes important performance information easier to understand through charts, KPI cards and other visual elements.

Third, it supports comparisons across years, markets, shipping methods and customer segments.

Fourth, it provides a foundation for identifying areas that may require management intervention.

Finally, it reduces the need to examine individual records manually whenever an overview of business performance is required.

## 4.3 Role of Power BI in the Project

Microsoft Power BI played a central role in the development of this project.

The software provided the facilities required to load and transform data, create calculations, develop visualizations and arrange the results into an interactive dashboard.

The use of DAX made it possible to calculate important indicators such as total orders, sales, profit and late delivery percentage.

The visualization features made it possible to communicate the findings in a format that is accessible to both technical and non-technical users.

The project demonstrates the value of Power BI as a business intelligence tool for transforming raw business information into meaningful insights.

# CHAPTER FIVE: MAJOR FINDINGS AND BUSINESS IMPLICATIONS

## 5.1 Summary of Major Findings

The analysis produced several important findings.

**1. Considerable order activity**

The dashboard records approximately 65.75 thousand orders, indicating a substantial volume of business transactions during the study period.

**2. Strong revenue generation**

Total sales amount to approximately $36.93 million, demonstrating considerable commercial activity.

**3. Positive aggregate profitability**

The organization records approximately $3.98 million in total profit. Based on the displayed figures, the approximate profit-to-sales ratio is 10.77%.

**4. Late delivery remains a major concern**

The dashboard reports a late delivery percentage of 57.31%. This is one of the most important operational findings because it indicates that late deliveries represent a substantial proportion of the orders covered by the measure.

**5. Shipping modes demonstrate different delivery outcomes**

First Class records the highest displayed late delivery percentage, while Standard Class records the lowest. Same Day and Second Class fall between these two categories.

**6. Sales activity changes over time**

The monthly sales chart shows fluctuations across 2015–2018, with more pronounced movements towards the end of the displayed period.

**7. Product categories contribute differently to profitability**

Fishing records the highest displayed category profit, followed by Cleats and Camping & Hiking.

**8. Interactive filtering improves analytical flexibility**

The Year, Market, Shipping Mode and Customer Segment slicers provide opportunities for more focused examination of the business data.

## 5.2 Business Implications

The findings have several implications for DataCo's management.

The high late delivery percentage suggests that delivery reliability deserves greater attention.

The differences across shipping modes indicate that management should examine the actual performance of each delivery option rather than relying solely on the classification of the shipping service.

The sales and profit results show the importance of monitoring financial performance at both aggregate and product-category levels.

The monthly sales trend also highlights the value of maintaining accurate historical records to support business planning.

Overall, the findings suggest that supply chain performance should be evaluated through a combination of financial and operational indicators rather than through sales figures alone.


# CHAPTER SIX: RECOMMENDATIONS

Based on the findings from the dashboard, the following recommendations are proposed.

## 6.1 Improve Delivery Management

The late delivery percentage of 57.31% indicates the need for stronger delivery monitoring.

Management should examine the stages of the order fulfilment process to identify where delays occur.

Attention should be given to order processing, warehouse operations, transportation arrangements and final delivery.

Clear delivery targets should also be established to encourage improvements in delivery reliability.

## 6.2 Review Shipping Mode Performance

The differences in late delivery percentages across shipping modes suggest that each shipping option should be examined individually.

Particular attention should be given to First Class and Second Class because they record relatively high late delivery percentages in the dashboard.

Management should investigate the factors responsible for these outcomes before making changes to shipping arrangements.

The number of orders associated with each shipping mode should also be considered when evaluating performance.

## 6.3 Strengthen Delivery Monitoring Systems

The organization should maintain a consistent process for comparing scheduled delivery dates with actual delivery dates.

This would make it easier to identify recurring delivery problems and monitor whether corrective measures are producing improvements.

Regular delivery performance reports should be made available to relevant departments.

## 6.4 Improve Inventory Planning

Sales information should be used to support inventory management.

Product categories with strong sales contributions should receive appropriate attention to ensure that sufficient stock is available to meet customer demand.

Improved inventory planning may help reduce delays associated with product unavailability and order fulfilment difficulties.

## 6.5 Monitor Product Profitability

Management should continue examining the profit generated by individual product categories.

Categories that contribute significantly to profit should be monitored to ensure that their performance is maintained.

Categories with relatively weak profitability should be investigated to determine whether their costs, pricing arrangements or sales volumes require attention.

## 6.6 Strengthen Monthly Sales Planning

The monthly sales trend should be used to support planning and forecasting activities.

Historical sales information can help management identify periods of changing demand and make more informed decisions concerning inventory, marketing and distribution.

Further analysis may also be carried out to investigate seasonal patterns and unusual changes in sales activity.

## 6.7 Improve Market-Level Analysis

The organization should examine delivery performance across individual markets using clearly defined geographical indicators.

This would make it easier to identify locations where delivery operations require additional support.

A market-level comparison should display actual delivery percentages and relevant order volumes to provide a stronger basis for decision-making.

## 6.8 Encourage Regular Dashboard Updates

The dashboard should be updated regularly as new business transactions become available.

A consistent reporting schedule would help management monitor changes in performance and identify emerging operational challenges.

The use of Power BI can support this process by providing a centralized reporting environment.

## 6.9 Establish Performance Targets

The organization should consider establishing measurable targets for important supply chain indicators.

Examples include:

- Reducing the percentage of late deliveries.
- Improving on-time delivery performance.
- Maintaining or improving profit margins.
- Monitoring average delivery delay.
- Improving the consistency of monthly sales performance.

These targets should be realistic and reviewed periodically.

---

# CHAPTER SEVEN: LIMITATIONS AND AREAS FOR FURTHER ANALYSIS

## 7.1 Limitations of this Current Analysis

Although the dashboard provides useful information about DataCo's supply chain performance, certain limitations should be recognized.

First, the dashboard presents an overview of business performance, but it does not establish the underlying causes of every observed result.

For example, the late delivery percentage identifies a delivery problem but does not independently determine whether the problem originates from transportation, warehouse processing, scheduling or another operational factor.

Second, the geographical visualization requires further validation to ensure that the displayed map accurately represents the intended market-level delivery measure.

Third, the category sales chart should be checked to ensure that its numerical values and axis formatting communicate the intended sales figures correctly.

Fourth, the dashboard provides aggregate performance indicators. More detailed analysis would be required to examine individual customers, specific products, individual orders and the precise locations where delivery challenges occur.

Finally, the findings are based on the available dataset and the period 2015 – 2018. They should not automatically be treated as a description of the organization’s current performance.

## 7.2 Areas for Further Analysis

Further work could examine:

1. Delivery performance by individual customer.
2. Late delivery patterns by geographical location.
3. Profitability by market and customer segment.
4. Relationship between shipping mode and order volume.
5. Monthly and yearly profit trends.
6. Product-level sales and profit comparisons.
7. Cancellation patterns and their possible causes.
8. The relationship between actual delivery time and customer satisfaction, where suitable customer feedback data is available.
9. Delivery performance forecasting.
10. The use of predictive analytics to identify orders at risk of late delivery.

These additional investigations could provide a deeper understanding of the factors influencing the organization’s supply chain performance.

---

# CHAPTER EIGHT: CONCLUSION

This project examined DataCo's supply chain performance between 2015 and 2018 through the application of data analytics and Microsoft Power BI.

The analysis focused on important business indicators, including total orders, total sales, total profit, late delivery percentage, average delay days, delivery status, shipping mode performance, market distribution, monthly sales trends and product category profitability.

The dashboard recorded approximately 65.75 thousand orders, $36.93 million in sales and $3.98 million in profit. It also reported a late delivery percentage of 57.31% and an average delay of 0.57 days.

These findings demonstrate that the evaluation of supply chain performance requires more than an examination of financial results. Although the organization recorded substantial sales and positive aggregate profit, the late delivery percentage highlights an important operational challenge.

The comparison of shipping modes also revealed differences in delivery performance, indicating the importance of examining individual shipping arrangements.

Furthermore, the sales and profitability visualizations demonstrated that product categories make different contributions to the organization’s financial performance. Such information can support decisions concerning inventory management, product promotion and resource allocation.

The development of the interactive dashboard provided a convenient means of presenting the results and examining the information through different filters.

Overall, the project demonstrates the practical value of data analytics and business intelligence in supply chain management. By transforming business records into meaningful performance indicators, organization’s can develop a clearer understanding of their operations and make more informed decisions.

The findings emphasize the need for continuous monitoring, effective delivery management, appropriate inventory planning and regular evaluation of financial and operational performance.

The successful development of the DataCo Supply Chain Performance Dashboard therefore provides a useful foundation for improved business reporting and evidence-based decision-making.

# REFERENCES

The following references provide background support for the concepts and tools applied in this project except number one (1) which is the original source of the data used. 

1. https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis/data
2. Microsoft. *Power BI Documentation*. Microsoft Learn. https://learn.microsoft.com/power-bi/

3. Microsoft. *Data Analysis Expressions (DAX) Reference*. Microsoft Learn. https://learn.microsoft.com/dax/

4. Microsoft. *Power Query Documentation*. Microsoft Learn. https://learn.microsoft.com/power-query/

5. Chopra, S. (2019). *Supply Chain Management: Strategy, Planning, and Operation*. Pearson.

6. Christopher, M. (2016). *Logistics and Supply Chain Management*. Pearson.

7. Hugos, M. H. (2018). *Essentials of Supply Chain Management*. Wiley.


**END OF REPORT**
