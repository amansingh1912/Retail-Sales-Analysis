# Retail Sales Analysis with SQL

Analysis of two years of transactions for **Company X**, an online gift-ware retailer, to find ways to grow sales and retain customers.


## 1. Objective

Company X wants to know:

1. When do sales rise and fall?
2. Which categories and products drive revenue, and which are declining?
3. How much does it depend on repeat customers?
4. What do customers buy together?

The goal is to turn these answers into actions for the business.

## 2. Data

- **Source:** [Online Retail II, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (Chen, D., licence CC BY 4.0)
- **What it is:** real transactions from a UK-based online retailer, 1 Dec 2009 to 9 Dec 2011. Many of its customers are wholesalers. "Company X" is a label used for this project.
- **Size:** 1,067,371 raw rows across two sheets (2009-10 and 2010-11)
- **Currency:** GBP (£)
- **Columns:** Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country

## 3. Data preparation

| Step | What was done |
|---|---|
| Date format | Converted `InvoiceDate` from text to timestamp |
| Combine years | Stacked both sheets with `UNION ALL` |
| Clean | Kept rows with positive quantity and price and a 5-digit stock code; removed cancellation invoices |
| Enrich | Added `category` and `subcategory` from product descriptions |
| Final views | `sales` (clean) and `sales_enriched` (with categories) |

The raw data has no product categories. I built a mapping of 5,360 descriptions into 12 categories and 48 subcategories using AI-assisted keyword rules, spot-checked on samples.

## 4. Data anomalies and how they were handled

| Anomaly | Effect if ignored | Handling |
|---|---|---|
| The two sheets overlap in early December 2010 | Revenue counted twice | Took 2009-10 rows only before the 2010-11 start date |
| Cancellation invoices (`C...`) | Returns mixed with sales | Removed |
| Zero or negative quantity or price | Distorted totals | Removed |
| Non-product codes (postage, fees, adjustments) | Inflated product revenue | Removed by the stock code filter |
| Missing `Customer ID` | Customer behaviour can't be tracked | Kept for sales totals, excluded from customer analysis |
| No category field | No category-level analysis | Created a mapping |
| Data ends on 9 December 2011 | December 2011 looks weak | Excluded from year-on-year comparison |
| Data starts in December 2009 | Every customer looks "new" that month | Month ignored in new vs repeat reading |
| Very large one-off orders | Can inflate a product, category or month | Flagged below, not yet removed |

**The large orders matter.** *PAPER CRAFT , LITTLE BIRDIE* (£168,470) and *MEDIUM CERAMIC TOP STORAGE JAR* (£81,701 in total) rank among the top products. Much of this appears to come from single bulk orders that were later cancelled. Removing cancellation rows does not remove the original order. See the check in [`sql/01_data_checks.sql`](sql/01_data_checks.sql).

## 5. Analysis

## A. Sales trend and seasonality

### Q1. Monthly revenue and month-on-month growth

**SQL concepts:** `DATE_TRUNC`, `LAG`, `NULLIF`

<details>
<summary>View query</summary>

```sql
WITH monthly_revenue AS (
  SELECT DATE_TRUNC('month', invoice_date)::date AS month,
         ROUND(SUM(revenue::numeric), 0) AS revenue
  FROM sales_enriched
  GROUP BY 1
)
SELECT month,
       revenue,
       LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
       ROUND((revenue - LAG(revenue) OVER (ORDER BY month)) * 100.0
             / NULLIF(LAG(revenue) OVER (ORDER BY month), 0), 1) AS growth_pct
FROM monthly_revenue
ORDER BY month;
```
</details>

#### Output
<img width="1286" height="1136" alt="image" src="https://github.com/user-attachments/assets/0b20335e-4421-49a5-8484-df3b08327aa1" />



Shows the actual month-by-month movement across all 25 months.

#### Seasonality by calendar month

This view adds the same month across years.

<details>
<summary>View query</summary>

```sql
WITH monthly_revenue AS (
  SELECT EXTRACT(MONTH FROM invoice_date) AS month_num,
         TO_CHAR(invoice_date, 'Month') AS month,
         ROUND(SUM(revenue::numeric), 0) AS revenue
  FROM sales
  GROUP BY 1, 2
)
SELECT month,
       revenue,
       LAG(revenue) OVER (ORDER BY month_num) AS prev_revenue,
       ROUND((revenue - LAG(revenue) OVER (ORDER BY month_num)) * 100.0
             / NULLIF(LAG(revenue) OVER (ORDER BY month_num), 0), 1) AS growth_pct
FROM monthly_revenue
ORDER BY month_num;
```
</details>

#### Output
<img width="1196" height="592" alt="image" src="https://github.com/user-attachments/assets/bed50005-cfe7-4262-b36a-741649a7a454" />


**Finding:** January to November each combine 2010 and 2011. Within those months, **September to November bring about 40% of revenue**, and November (£2.89M) is about 2.2 times the January to August average.

> ⚠️ December combines three years (one partial), so don't compare it with the other months.

### Q2. 3-month rolling average revenue

**SQL concepts:** Window frame: `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`

<details>
<summary>View query</summary>

```sql
WITH monthly_revenue AS (
  SELECT DATE_TRUNC('month', invoice_date)::date AS month,
         ROUND(SUM(revenue::numeric), 0) AS revenue
  FROM sales_enriched
  GROUP BY 1
)
SELECT month,
       revenue,
       ROUND(AVG(revenue) OVER (
         ORDER BY month
         ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
       ), 1) AS rolling_3_month_avg
FROM monthly_revenue
ORDER BY month;
```
</details>

#### Output
<img width="1006" height="678" alt="image" src="https://github.com/user-attachments/assets/f777eb1a-eab1-4b6e-aabc-cdcc3b597834" />


Smooths monthly spikes to show the underlying direction. The first two months average fewer than 3 months.

## B. Category and product performance

### Q3. Category share of total revenue

**SQL concepts:** `SUM() OVER ()`

<details>
<summary>View query</summary>

```sql
WITH t1 AS (
  SELECT category, ROUND(SUM(revenue::numeric), 0) AS total_revenue
  FROM sales_enriched
  GROUP BY category
)
SELECT category,
       total_revenue,
       SUM(total_revenue) OVER () AS overall_revenue,
       ROUND(total_revenue * 100 / SUM(total_revenue) OVER (), 1) AS revenue_pct
FROM t1
ORDER BY category;
```
</details>

#### Output
<img width="1466" height="682" alt="image" src="https://github.com/user-attachments/assets/4f73e8ba-ad60-475b-af60-64d43938a8c5" />

**Finding:** Home Decor (25.4%), Kitchen & Dining (17.3%) and Bags & Travel (13.5%) make up **56% of revenue**. Garden & Outdoor (1.2%) and Fashion & Accessories (2.0%) are the smallest product categories.

### Q4. Top 2 subcategories in each category

**SQL concepts:** `DENSE_RANK`, `PARTITION BY`

<details>
<summary>View query</summary>

```sql
WITH category_subcategory_agg AS (
  SELECT category, subcategory, SUM(revenue) AS total_revenue
  FROM sales_enriched
  GROUP BY category, subcategory
),
ranked_subcategory AS (
  SELECT category, subcategory, total_revenue,
         DENSE_RANK() OVER (PARTITION BY category ORDER BY total_revenue DESC) AS rnk
  FROM category_subcategory_agg
)
SELECT category, subcategory, ROUND(total_revenue::numeric, 0), rnk
FROM ranked_subcategory
WHERE rnk <= 2
ORDER BY category, rnk;
```
</details>

#### Output
<img width="1364" height="1166" alt="image" src="https://github.com/user-attachments/assets/07c14fd2-59d5-4be3-b100-f046a8b178e6" />



**Finding:** Some categories rest on one subcategory. Bags & Purses is about 84% of Bags & Travel, and Hot Water Bottles about 82% of Fragrance & Bath.

### Q5. Peak month for each category in 2011

**SQL concepts:** `DENSE_RANK` over monthly totals

<details>
<summary>View query</summary>

```sql
WITH category_month_agg AS (
  SELECT category,
         TO_CHAR(invoice_date, 'Month') AS month,
         ROUND(SUM(revenue::numeric), 0) AS total_revenue
  FROM sales_enriched
  WHERE TO_CHAR(invoice_date, 'YYYY') = '2011'
  GROUP BY 1, 2
),
ranked_data AS (
  SELECT category, month, total_revenue,
         DENSE_RANK() OVER (PARTITION BY category ORDER BY total_revenue DESC) AS rnk
  FROM category_month_agg
)
SELECT category, month, total_revenue
FROM ranked_data
WHERE rnk = 1
ORDER BY category;
```
</details>

#### Output
<img width="1114" height="732" alt="image" src="https://github.com/user-attachments/assets/241c8467-b90a-4352-92c8-5bb33ba6fd8a" />



**Finding:** November is the peak for 7 of the 11 product categories.

> ⚠️ Stationery & Craft peaks in a 9-day December, and Storage & Organisation in January. Both are probably caused by the large orders described above.

### Q6. Year-on-year change by category

**SQL concepts:** Conditional aggregation with `CASE`

<details>
<summary>View query</summary>

```sql
WITH yearly AS (
  SELECT category,
         SUM(CASE WHEN invoice_date >= DATE '2009-12-01' AND invoice_date < DATE '2010-12-01'
                  THEN revenue ELSE 0 END)::numeric AS previous_year,
         SUM(CASE WHEN invoice_date >= DATE '2010-12-01' AND invoice_date < DATE '2011-12-01'
                  THEN revenue ELSE 0 END)::numeric AS current_year
  FROM sales_enriched
  WHERE category <> 'Non-Product'
  GROUP BY category
)
SELECT category,
       ROUND(previous_year, 2) AS previous_year,
       ROUND(current_year, 2)  AS current_year,
       ROUND(100 * (current_year - previous_year) / NULLIF(previous_year, 0), 2) AS growth_pct
FROM yearly
ORDER BY growth_pct DESC NULLS LAST;
```
</details>

#### Output
<img width="1346" height="524" alt="image" src="https://github.com/user-attachments/assets/9eb7c6b0-0d1e-419b-be21-4e8f1b8c1b32" />



**Finding** (Dec 2009 to Nov 2010 vs Dec 2010 to Nov 2011): total product revenue grew only about **2.4%**. Storage & Organisation (+36.8%), Bags & Travel (+12.0%) and Party & Seasonal (+10.7%) grew most. Garden & Outdoor (-29.1%), Candles & Lighting (-13.5%) and Toys & Games (-12.3%) declined.

> ⚠️ Part of the Storage & Organisation growth is likely the bulk jar order.

### Q7. What is peak month for each category (Jan to Nov 2011) ?


<details>
<summary>View query</summary>

```sql
WITH category_month_agg AS (
  SELECT category,
         TO_CHAR(invoice_date, 'Month') AS month,
         ROUND(SUM(revenue::numeric), 0) AS total_revenue
  FROM sales_enriched
  WHERE invoice_date >= DATE '2011-01-01' AND invoice_date < DATE '2011-12-01'
    AND category <> 'Non-Product'
  GROUP BY 1, 2
),
ranked_data AS (
  SELECT category, month, total_revenue,
         DENSE_RANK() OVER (PARTITION BY category ORDER BY total_revenue DESC) AS rnk
  FROM category_month_agg
)
SELECT category, month, total_revenue
FROM ranked_data
WHERE rnk = 1
ORDER BY category;
```
</details>

#### Output
<img width="954" height="604" alt="image" src="https://github.com/user-attachments/assets/d3cdb289-4aa5-4e4a-a57d-5fb6b72f12be" />




### Q8. Products making up the first 80% of revenue

**SQL concepts:** Running total with `SUM() OVER (ORDER BY ...)`

<details>
<summary>View query</summary>

```sql
WITH product_revenue AS (
  SELECT stock_code, MAX(description) AS description, SUM(revenue) AS revenue
  FROM sales_enriched
  WHERE category <> 'Non-Product'
  GROUP BY stock_code
),
running AS (
  SELECT stock_code, description, revenue,
         SUM(revenue) OVER (ORDER BY revenue DESC, stock_code) AS running_revenue,
         SUM(revenue) OVER () AS total_revenue
  FROM product_revenue
)
SELECT stock_code,
       description,
       ROUND(revenue::numeric, 2) AS revenue,
       ROUND((100 * running_revenue / total_revenue)::numeric, 2) AS cumulative_pct
FROM running
WHERE running_revenue <= 0.80 * total_revenue
ORDER BY running.revenue DESC, stock_code;
```
</details>

#### Output
(Not the whole screenshot is attached below as rows are a lot here)
<img width="1596" height="938" alt="image" src="https://github.com/user-attachments/assets/4125e149-f1a5-4997-90d6-5bafcfe8c045" />



**Finding:** Revenue is spread over a long tail. The top 10 products give only **8%** and the top 21 about **12%**. The top product is *REGENCY CAKESTAND 3 TIER* (£331K, 1.7%).

*The screenshot shows the first 21 rows of the result.*

## C. Basket analysis

### Q9. Subcategory pairs bought together

**SQL concepts:** Self join, `SELECT DISTINCT`

<details>
<summary>View query</summary>

```sql
WITH invoice_subcat AS (
  SELECT DISTINCT invoice, subcategory
  FROM sales_enriched
  WHERE category <> 'Non-Product'
    AND subcategory <> 'Unclassified'
)
SELECT a.subcategory AS subcategory_1,
       b.subcategory AS subcategory_2,
       COUNT(*) AS order_count
FROM invoice_subcat a
JOIN invoice_subcat b
  ON a.invoice = b.invoice
 AND a.subcategory < b.subcategory
GROUP BY a.subcategory, b.subcategory
ORDER BY order_count DESC
LIMIT 10;
```
</details>

#### Output
<img width="1072" height="494" alt="image" src="https://github.com/user-attachments/assets/377b1bf3-0f2c-46ec-ac8a-12bfdb457931" />



**Finding:** Bags & Purses with Boxes, Baskets & Organisers is the most frequent pair (11,694 orders). Bags, Boxes, Vases & Ornaments and Party Supplies appear repeatedly.

> ⚠️ These are frequency counts. Popular subcategories appear together often partly because they are popular.

## D. Customers

### Q10. Revenue from new vs repeat customers

**SQL concepts:** `MIN`, `CASE`, `SUM() OVER (PARTITION BY ...)`

<details>
<summary>View query</summary>

```sql
WITH first_purchase AS (
  SELECT customer_id, DATE_TRUNC('month', MIN(invoice_date)) AS first_month
  FROM sales_enriched
  WHERE customer_id IS NOT NULL AND category <> 'Non-Product'
  GROUP BY customer_id
),
labelled AS (
  SELECT DATE_TRUNC('month', s.invoice_date) AS month,
         CASE WHEN DATE_TRUNC('month', s.invoice_date) = f.first_month
              THEN 'New' ELSE 'Repeat' END AS customer_type,
         s.revenue
  FROM sales_enriched s
  JOIN first_purchase f ON s.customer_id = f.customer_id
  WHERE s.category <> 'Non-Product'
),
revenue_customer_type AS (
  SELECT month::date AS month, customer_type,
         ROUND(SUM(revenue)::numeric, 0) AS revenue
  FROM labelled
  GROUP BY 1, 2
)
SELECT month,
       customer_type,
       ROUND(revenue * 100 / SUM(revenue) OVER (PARTITION BY month), 2) AS revenue_pct
FROM revenue_customer_type
ORDER BY month, customer_type;
```
</details>

#### Output
<img width="924" height="568" alt="image" src="https://github.com/user-attachments/assets/81a8c7fd-b11a-408a-8ddc-35a1c57fe0b3" />


**Finding:** In at least 9 months of 2011, repeat customers brought **over 91%** of revenue from identified customers.

*"New" means the customer's first purchase month in this data.*

Earlier run, top 10 months by share:

![Top months by share](images/q10_new_repeat_top10.png)

> ⚠️ Repeat share naturally rises as the data gets longer, because more customers have a purchase history.

## 6. Key insights
 
1. Sales are seasonal, with a strong build-up from September to November.
2. Three categories bring more than half of revenue.
3. Product revenue was almost flat year on year (+2.4%), with large differences between categories.
4. No small group of products carries the business.
5. Identified revenue depends heavily on repeat customers.
 
## 7. Recommendations for Company X
 
### 1. Prepare early for the September to November peak
**Why:** these three months bring about 40% of January to November revenue.
 
- Finalise stock for top sellers by August.
- Launch seasonal campaigns in early September.
- **Track:** revenue against last year, and stock-outs.
 
### 2. Keep repeat customers buying
**Why:** repeat customers brought over 91% of identified revenue in at least 9 months of 2011.
 
- Send reminders when a customer is overdue for their next order.
- Offer volume benefits to wholesale buyers.
- **Track:** repeat purchase rate and the gap between orders.
 
### 3. Test cross-selling with an A/B experiment
**Why:** Bags & Purses and Boxes, Baskets & Organisers appear together in 11,694 orders, more than any other pair.
 
A high count does not prove a suggestion will raise sales, so test it first:
 
- **Check the link:** calculate lift for the pair. Above 1 means they are bought together more than chance would suggest.
- **Hypothesis:** suggesting storage boxes to bag buyers increases average order value.
- **Groups:** split customers randomly. A sees the current site, B also sees the box suggestion.
- **Measure:** average order value, and the share of bag orders that include boxes.
- **Safeguards:** conversion rate and cancellations should not get worse.
- **Decide:** roll out only if the gain is statistically significant and worth the effort.
 
*This is a proposed experiment; it cannot be run on historical data.*
 
### 4. Investigate the declining categories
**Why:** Garden & Outdoor (-29.1%), Candles & Lighting (-13.5%) and Toys & Games (-12.3%) fell year on year.
 
- Find the products behind each fall.
- Check price changes, availability and number of buyers.
- **Track:** category revenue each quarter against last year.
 
## 8. Limitations and next steps

- Exact duplicate rows were kept: the data has no line item ID, so a repeated entry on the same invoice may be either a genuine second line or a recording error.
- Large cancelled orders are still in the totals as we removed the invoice containing "C%" from the combined data set of 2009-2011.
-  Exact duplicate rows were kept: the data has no line item ID, so a repeated entry on the same invoice may be either a genuine second line or a recording error.
- Cost data is not available, so this is revenue, not profit.
- Country-level differences were not analysed.
  

