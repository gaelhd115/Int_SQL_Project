# Intermediate SQL - Sales Analysis

## **Overview**
You're a data analyst at an e-commerce company, Contoso. Your stakeholders on marketing and finance teams need insights to improve customer retention and maximize revenue. They have three key questions. Your job is to create a structured analysis using SQL that answers these questions and provides actionable insights for the business.

---
## **Business Questions**
### 1. Customer Segmentation
- Who are our most valuable customers?

### 2. Cohort Analysis
- How do different groups generate revenue?

### 3. Retention Analysis
- Who hasn't purchased recently?
---
## **Analysis Approach**
### 1. Customer Segmentation Analysis
Query: [1_customer_segmentation.sql](1_customer_segmentation.sql)

***Process***

Before any type of analysis was done, I first created a view which contains variables that I want to use later in my analysis. This view called <span style="color:#00b8b8;">cohort_analysis</span> was built using a CTE that joined the sales and customer table, then aggregated the data per customer per <span style="color:#00b8b8;">orderdate</span> to calculate the total net revenue. The SELECT statement below then adds on to the CTE by cleaning the customer's name by concatenating the <span style="color:#00b8b8;">givenname</span> and <span style="color:#00b8b8;">surname</span>, a window function to find the customer's earliest purchase date, and extracting the year from the first purchase date to assign every customer to a cohort. Below is the view.

```sql
-- public.cohort_analysis source

CREATE OR REPLACE VIEW public.cohort_analysis
AS WITH customer_revenue AS (
         SELECT s.customerkey,
            s.orderdate,
            sum(s.quantity::double precision * s.netprice * s.exchangerate) AS total_net_revenue,
            count(s.orderkey) AS num_orders,
            c.countryfull,
            c.age,
            c.givenname,
            c.surname
           FROM sales s
             LEFT JOIN customer c ON c.customerkey = s.customerkey
          GROUP BY s.customerkey, s.orderdate, c.countryfull, c.age, c.givenname, c.surname
        )
 SELECT customerkey,
    orderdate,
    total_net_revenue,
    num_orders,
    countryfull,
    age,
    concat(TRIM(BOTH FROM givenname), ' ', TRIM(BOTH FROM surname)) AS cleaned_name,
    min(orderdate) OVER (PARTITION BY customerkey) AS first_purchase_date,
    EXTRACT(year FROM min(orderdate) OVER (PARTITION BY customerkey)) AS cohort_year
   FROM customer_revenue cr;
```

For the customer segmentation analysis, I am using lifetime value (LTV) to assigns customers to value segments based on percentiles (1 - Low Value, 2 - Mid Value, 3 - High Value). Lifetime value is the total predicted revenue a business can expect to generate from a single customer and we are using this to answer who is our most valuable customer.

The <span style="color:#00b8b8;">customer_ltv</span> CTE starts by aggregating the data by summing total net revenue for each customer in the cohort_analysis table. It groups by <span style="color:#00b8b8;">customerkey</span> and <span style="color:#00b8b8;">cleaned_name</span> to calculate the total lifetime value for each customer. 

The <span style="color:#00b8b8;">customer_segments</span> CTE then calculates the 25th and 75th percentile LTV values for all customers using PERCENTILE_CONT. These values are then used as thresholds to separate customers into low, mid, and high-value segments. The segment_values CTE then assigns each customer to a segment based on a CASE statement. Customers are assigned to segments based on whether their LTV is higher or lower than the 25th or 75th percentile values. This allows all customers to be assigned to a segment. 

The final query then groups customers by segment and summarizes performance data for each segment. It calculates the total LTV, counts the number of customers, and calculates the average LTV per segment, then orders the results by segment from highest to lowest.

***Visualization***

<img src="./images/1_customer_segmentation.png" width="100%">

***Key Findings***

- The High Value segment (25% of customers) drives 66% of revenue at $135.4M. 
- Mid Value segment (50% of customers) generates 32% of revenue at $66.6M
- Low Value segment (25% of customers) only account for 2% of revenue at $4.3M
---
### 2. Cohort Analysis Approach
Query: [2_cohort_analysis.sql](2_cohort_analysis.sql)

***Process***

In the Cohort Analysis Approach, I am pulling from the <span style="color:#00b8b8;">cohort_analysis</span> view where we are filtering for every customer's first purchase. I then group the data by the <span style="color:#00b8b8;">cohort_year</span> to make it easier to visualize when a customer first made their purchase in a specific year. Now I want to find and calculate the three metrics that I am searching for, that being <span style="color:#00b8b8;">total_revenue</span>, <span style="color:#00b8b8;">total_customers</span>, and <span style="color:#00b8b8;">customer_revenue</span>. Total revenue was calculated by calling the variable from the view and using the SUM function. Total customers was found by counting the distinct number of customerkey. The last metric, customer revenue, was found by simply dividing the sum of total net revenue by the count of distinct customerkey.

***Visualization***

| Cohort Year | Total Revenue | Total Customers |
|-------------|---------------|-----------------|
| 2015 | $7,245,612.98 | 2,825 |
| 2016 | $9,839,134.34 | 3,397 |
| 2017 | $11,771,496.31 | 4,068 |
| 2018 | $19,773,770.56 | 7,446 |
| 2019 | $22,245,058.22 | 7,755 |
| 2020 | $7,058,614.52 | 3,031 |
| 2021 | $11,974,082.36 | 4,663 |
| 2022 | $21,507,554.55 | 9,010 |
| 2023 | $12,890,580.84 | 5,890 |
| 2024 | $2,764,779.66 | 1,402 |

<img src="./images/2_cohort_analysis.png" width="100%">

***Key Findings***

* 2019 Peak: The revenue that was generated peaked during 2019 at $22.2 million with a correlated total number of customers at 7,755. 
* COVID-19 Decline: Looking at the graph, it is easy to spot the first massive decline in revenue which can be correlated to the COVID-19 lock down. People aren't able to go outside or feared going outside which resulted in less customers buying that year in 2020. A 68.3% drop in revenue from the previous year and a 60.9% drop in total customers.
* Second Decline: This second drop in revenue could be a result of missing data from 2024 as the numbers do not match up at all which leads me to believe that the data captured was during 2024. However, the drop started in 2023 after a successful recovery after COVID. This could be for a multitude of reasons such as poor advertising of products or a bad review of a product became popular and resulted in mass reports.
---
### 3. Retention Analysis
Query: [3_retention_analysis.sql](3_retention_analysis.sql)

***Process***

In this section, I am looking for who hasn't made a purchase in the last six months and categorizing them by active users and churned users. The first CTE, <span style="color:#00b8b8;">customer_last_purchase</span>, pulls data from the cohort analysis view which helps me use the ROW_NUMBER() window function to assign a ranking to every purchase per customer. This was done by partitioning by <span style="color:#00b8b8;">customer_key</span> and ordering it by <span style="color:#00b8b8;">orderdate</span> descending. The result is <span style="color:#00b8b8;">rn = 1</span> which makes it easier to pull the customer's most recent activity later in the future.

The second step was to label customers who hadn't made a recent purchase, the way that I defined 'recent' was 6 months as a loyal customer would shop more frequently than that. In this CTE, <span style="color:#00b8b8;">churned_customers</span>, we are filtering where the rows are <span style="color:#00b8b8;">rn = 1</span> meaning that each customer is represented by a single row that corresponds with their last purchase. There is one thing that I had to look out for which was what if a customer made their first purchase? There wouldn't be enough data to accurately label them so I filtered them out. I then created a CASE WHEN statement to where a customer is labeled 'Churned' if the customer hadn't purchased anything within the last six months or they would be labeled 'Active.'

In the last query, I aggregated the processed data to produce insights into each year. I grouped the customers by their <span style="color:#00b8b8;">cohort_year</span> and their <span style="color:#00b8b8;">customer_status</span> and for each group it will count the amount of customers from each category. For example, 2015 had 237 active customers while having 2,588 churned customers. The query also uses window functions to calculate the total number of customers within each cohort regardless of status. With the group count and the cohort total available, I was able to compute the percentage of customers in each status by dividing the count by the total, rounding to the nearest two decimal points.

***Visualization***

<img src="./images/3_retention_analysis1.png" width="100%">


<img src="./images/3_retention_analysis2.png" width="100%">

***Key Findings***

* Active vs Churned: Across every cohort year there is about a 8-10% amount of active users while churned is about 90-92%. Customers aren't sticking around in the long term, this could mean that many of the customers are only searching for one item that they need for a specific occasion.

* No Growth in Retention: Similarly with the data from the revenue, the active number of customers grows until 2020 and then increases back in 2022. However, there doesn't seem to be that much improvement across the years.

* 2020 Insights: Considering that most people spent their time indoors, I would have expected the amount of churned customers to not have a drastic decrease or maybe even an increase from the year before since customers would have been spending more time online.
---
## Tools Used

* PostgreSQL - Used the open source relational database system to extend SQL by storing, managing, and querying structured data securely

* DBeaver - Used for database management, SQL development, and editing data

* Visual Studio Code - Used to create the README.md file and explain the project in its entirety

* Excel - Used to create pivot tables from the data and visualize the data using clustered columns

* Google Sheets - Used to create pie chart visualization

* Github - Where the project is stored 
---
## Conclusion

This is a project where I wanted to show new skills that I learned in an Intermediate SQL course, in particular, window functions.