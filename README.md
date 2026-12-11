# Olist E-commerce SQL Analysis

SQL analysis of the [Olist Brazilian e-commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) using MySQL. The project answers 13 business questions about revenue, customer behavior, delivery performance, reviews, and sellers, using joins, subqueries, CTEs, and window functions (`LAG`, `RANK`, `SUM() OVER`).

## Tools and Techniques

- MySQL
- Joins across 7 tables (`orders`, `order_items`, `order_payments`, `order_reviews`, `customers`, `products`, `product_category_name_translation`)
- CTEs and subqueries
- Window functions: `LAG()`, `RANK() OVER (PARTITION BY ...)`, running totals with `SUM() OVER (ORDER BY ...)`
- Pearson correlation computed manually, since MySQL has no native `CORR()`
- Power BI dashboard (5 pages) built on the same dataset

## Repository Structure

```
├── olist_analysis.sql      # All queries, one section per question
├── olist_dashboard1.pbix   # Power BI dashboard (open with Power BI Desktop)
├── images/                 # Screenshots of query results and the dashboard
└── README.md
```

## Data

The raw dataset is not included in this repository. Download it from [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), load it into a MySQL schema named `olist`, and run `olist_analysis.sql`.

## Key Findings

- **Top categories:** `health_beauty` leads in revenue (about 1.26M), followed by `watches_gifts` and `bed_bath_table`. `bed_bath_table` has the highest sales volume (11,115 items).
- **Order value:** the overall average order value is 160.99. Paraíba (PB) has the highest AOV by state (264.08).
- **Customer retention:** 96.88% of customers bought only once. One-time customers account for 94.38% of revenue, while repeat customers spend more on average (262.02 vs. 138.65 per customer).
- **Delivery and satisfaction:** orders with a 1-star review took 21.3 days to arrive on average, versus 10.6 days for 5-star orders. The correlation between delivery time and review score is -0.33.
- **Late deliveries hurt:** late orders average a 2.57 review score, compared with 4.29 for on-time or early orders (delivered orders only).
- **Payments:** credit card is the dominant method (73.92% of payments), followed by boleto (19.04%).
- **Growth:** revenue peaked in November 2017 (+52.06% vs. October), then fell 26.07% in December. Cumulative revenue passes the 50% mark in January 2018.
- **Geography:** São Paulo (SP) concentrates most orders (40,492) and has the fastest delivery (8.7 days), while remote states such as AP and RR average 28.2 days.

## Questions and Results

### Q1. Top 5 product categories by revenue and sales volume
![Q1](images/q01_top_categories.png)

### Q2a. Overall average order value (AOV)
![Q2a](images/q02a_overall_aov.png)

### Q2b. Top 5 states by AOV
![Q2b](images/q02b_aov_by_state.png)

### Q2c. Average spend per order, by category
Note: an order can contain several categories, so this measures category-level spend, not full order value.

![Q2c](images/q02c_spend_per_order_by_category.png)

### Q3. Repeat purchases vs. one-time customers
`customer_id` is unique per order in this dataset, so customers are identified with `customer_unique_id`.

![Q3](images/q03_repeat_vs_onetime.png)

### Q4a. Delivery time vs. review score
Only delivered orders are included.

![Q4a](images/q04a_delivery_time_vs_review.png)

### Q4b. Pearson correlation (delivery time vs. review score)
![Q4b](images/q04b_correlation.png)

### Q5. Top sellers by revenue, with review scores
Reviews are given per order, not per seller, so in multi-seller orders the score is attributed to every seller involved.

![Q5](images/q05_top_sellers.png)

### Q6. Most used payment methods
![Q6](images/q06_payment_methods.png)

### Q7a. Impact of delivery delay on review scores
Only delivered orders are included; undelivered orders (canceled, shipped, etc.) would otherwise be counted as on time.

![Q7a](images/q07a_delay_vs_review.png)

### Q7b. Categories with the lowest average review scores
Only categories with at least 30 reviews are included.

![Q7b](images/q07b_lowest_rated_categories.png)

### Q7c. Price range vs. review scores
![Q7c](images/q07c_price_range_vs_review.png)

### Q8. Month-over-month revenue growth
Uses `LAG()`. Months with only 1-2 residual orders (2016-09, 2016-12, 2018-09) are excluded because they distort growth percentages.

![Q8](images/q08_mom_revenue_growth.png)

### Q9. Top 3 products by revenue within each category
Uses `RANK() OVER (PARTITION BY category ...)`.

![Q9](images/q09_top3_products_per_category.png)

### Q10. Sales volume and delivery time by state (top 10 by revenue)
Only delivered orders are included.

![Q10](images/q10_state_sales_delivery.png)

### Q11. Revenue share: repeat vs. one-time customers
![Q11](images/q11_revenue_share_customers.png)

### Q12. Cumulative revenue and the 50% milestone
Uses a running total with `SUM() OVER (ORDER BY month)`.

![Q12](images/q12_cumulative_revenue.png)

### Q13. Products priced above their category average
![Q13](images/q13_products_above_category_avg.png)


## Power BI Dashboard

Interactive five-page dashboard built on the same Olist dataset, with Year and State filters on every page. To explore it, download [`olist_dashboard1.pbix`](olist_dashboard1.pbix) and open it with Power BI Desktop.

Note: dashboard figures can differ from the SQL results because of different definitions. Dashboard revenue (R$ 13.59M) is the sum of item prices, as in the SQL revenue queries, while the SQL average order value (160.99, Q2a) is based on total payment value per order, which also includes freight. Likewise, the 73.92% credit card share (Q6) counts payments, while the dashboard donut shows each method's share of payment value (78.34%).

### Overview
![Overview](images/1.Overview_olist.png)

### Customers & Geography
![Customers and Geography](images/2.Customers_and_Geography_olist.png)

### Delivery
![Delivery](images/3.Delivery_olist.png)

### Sellers
![Sellers](images/4.Sellers_olist.png)

### Payments & Reviews
![Payments and Reviews](images/5.Payments_and_Reviews_olist.png)
