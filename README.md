# 🛒 Looker E-Commerce: Comprehensive Performance Analysis

### **Optimizing Conversion, Category Profitability, and Global Fulfillment**

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Tools](https://img.shields.io/badge/Tools-SQL_(DuckDB)_%7C_Tableau-blue)

## 📖 Executive Summary
This project analyzes comprehensive e-commerce data to identify bottlenecks in the customer journey, isolate high-value product categories, and evaluate supply chain health. Using DuckDB for rapid data modeling and Tableau for visualization, the analysis reveals a massive growth trajectory yielding **$8.1M in total revenue** at a **51.9% profit margin**. 

**Key Insight:** While the product mix is highly profitable, there is a severe operational bottleneck. There is a 1:1 ratio between orders currently "In Transit/Processing" and total historical "Delivered" orders, highlighting intense warehouse strain that threatens future scaling.

---

## ⚙️ The Six-Step Analysis Framework

### 1️⃣ Phase 1: ASK
**The Scenario:**
Acting as a Data Analyst for an expanding e-commerce platform, executive leadership requires a top-down view of business performance. The primary goal is to map the user journey from site visit to delivery, identifying areas of friction and opportunities for revenue optimization.

**Business Questions:**
* Where is the primary drop-off point in the customer purchasing funnel?
* Which product categories drive the highest volume versus the highest profit margin?
* Is the logistics network operating efficiently enough to handle current order volumes?

### 2️⃣ Phase 2: PREPARE
**Data Sources & Architecture:**
* **Source:** [Looker E-Commerce Dataset](https://www.kaggle.com/datasets/mustafakeser4/looker-ecommerce-bigquery-dataset/data) (BigQuery public data, exported locally).
* **Tools Used:** **SQL (DuckDB)** for local, high-speed ETL processing, and **Tableau** for interactive dashboarding.
* **Tables Analyzed:** `distribution_centers`, `events`, `inventory_items`, `order_items`, `orders`,  `products`, `users`.

### 3️⃣ Phase 3: PROCESS
Data extraction, transformation, and loading (ETL) were executed entirely in DuckDB to create flattened, analysis-ready fact tables. Financial metrics were engineered to calculate net realization (excluding returns and cancellations), and time-delta functions were applied to track logistics speed.

**Complete SQL Processing Script:**

```sql
-- ==========================================
-- 1. LOAD RAW DATA
-- ==========================================
CREATE OR REPLACE TABLE distribution_centers AS SELECT * FROM read_csv_auto('distribution_centers.csv');
CREATE OR REPLACE TABLE events AS SELECT * FROM read_csv_auto('events.csv');
CREATE OR REPLACE TABLE inventory_items AS SELECT * FROM read_csv_auto('inventory_items.csv');
CREATE OR REPLACE TABLE order_items AS SELECT * FROM read_csv_auto('order_items.csv');
CREATE OR REPLACE TABLE orders AS SELECT * FROM read_csv_auto('orders.csv', types={'gender': 'VARCHAR'});
CREATE OR REPLACE TABLE products AS SELECT * FROM read_csv_auto('products.csv');
CREATE OR REPLACE TABLE users AS SELECT * FROM read_csv_auto('users.csv');

-- ==========================================
-- 2. CREATE ENRICHED FACT TABLE 
-- (Integrating Demographics, Financials, and Geospatial Data)
-- ==========================================
CREATE OR REPLACE TABLE fact_orders_enriched AS
SELECT
    oi.order_id,
    oi.user_id,
    oi.product_id,
    u.age,            -- ADDED AGE
    u.gender,         -- ADDED GENDER
    u.country AS user_country,
    u.city AS user_city,
    u.latitude AS user_lat,
    u.longitude AS user_long,
    u.traffic_source,
    
    -- Timestamps
    CAST(o.created_at AS TIMESTAMP) AS order_ts,
    CAST(o.shipped_at AS TIMESTAMP) AS shipped_ts,
    CAST(o.delivered_at AS TIMESTAMP) AS delivered_ts,
    
    -- Financial Metrics (Gross)
    oi.sale_price AS gross_revenue,
    p.cost AS product_cost,
    
    -- Status Flags
    CASE WHEN o.status = 'Returned' THEN 1 ELSE 0 END AS is_returned,
    CASE WHEN o.status = 'Complete' THEN 1 ELSE 0 END AS is_completed,
    CASE WHEN o.status = 'Cancelled' THEN 1 ELSE 0 END AS is_cancelled,

    -- Financial Metrics (Net - The "Real" Money)
    CASE WHEN o.status IN ('Returned', 'Cancelled') THEN 0 ELSE oi.sale_price END AS net_revenue,
    CASE WHEN o.status IN ('Returned', 'Cancelled') THEN 0 ELSE (oi.sale_price - p.cost) END AS net_profit,
    
    -- Margin Calculation
    ROUND(
        (CASE WHEN o.status IN ('Returned', 'Cancelled') THEN 0 ELSE (oi.sale_price - p.cost) END) / 
        NULLIF((CASE WHEN o.status IN ('Returned', 'Cancelled') THEN 0 ELSE oi.sale_price END), 0) * 100, 
    2) AS net_margin_pct,

    -- Logistics Metrics
    CASE WHEN o.shipped_at IS NOT NULL THEN date_diff('day', CAST(o.created_at AS TIMESTAMP), CAST(o.shipped_at AS TIMESTAMP)) ELSE NULL END AS time_to_ship,
    CASE WHEN o.delivered_at IS NOT NULL THEN date_diff('day', CAST(o.shipped_at AS TIMESTAMP), CAST(o.delivered_at AS TIMESTAMP)) ELSE NULL END AS transit_time,
    CASE WHEN o.delivered_at IS NOT NULL THEN date_diff('day', CAST(o.created_at AS TIMESTAMP), CAST(o.delivered_at AS TIMESTAMP)) ELSE NULL END AS total_delivery_time,
    
    -- Product Context
    p.category,
    p.brand,
    p.department,

    -- Distribution Center Context 
    dc.name AS dist_center_name,
    dc.latitude AS dist_lat,
    dc.longitude AS dist_long

FROM order_items oi
JOIN orders o ON oi.order_id = o.order_id
JOIN products p ON oi.product_id = p.id
JOIN users u ON oi.user_id = u.id
LEFT JOIN inventory_items ii ON oi.inventory_item_id = ii.id
LEFT JOIN distribution_centers dc ON ii.product_distribution_center_id = dc.id;

-- ==========================================
-- 3. EXPORT MAIN FILE
-- ==========================================
COPY fact_orders_enriched TO 'looker_analysis_final.csv' (HEADER, DELIMITER ',');

-- ==========================================
-- 4. BUILD & EXPORT FUNNEL FILE
-- ==========================================
CREATE OR REPLACE TABLE fact_user_events AS
SELECT 
    session_id,
    user_id,
    traffic_source,
    MIN(CAST(created_at AS TIMESTAMP)) as session_start,
    MAX(CASE WHEN event_type = 'home' THEN 1 ELSE 0 END) as visited_home,
    MAX(CASE WHEN event_type = 'department' THEN 1 ELSE 0 END) as visited_department,
    MAX(CASE WHEN event_type = 'product' THEN 1 ELSE 0 END) as viewed_product,
    MAX(CASE WHEN event_type = 'cart' THEN 1 ELSE 0 END) as added_to_cart,
    MAX(CASE WHEN event_type = 'purchase' THEN 1 ELSE 0 END) as made_purchase
FROM events
GROUP BY session_id, user_id, traffic_source;

COPY fact_user_events TO 'looker_events_funnel.csv' (HEADER, DELIMITER ','); 
```

### 4️⃣ Phase 4: ANALYZE
**1. Customer Journey & Audience**

The granular event tracking highlights the largest friction point in the customer journey: cart abandonment. While product views translate into cart additions at a high rate (48.4%), fewer than half of those carts result in a completed checkout.

```sql
-- Conversion Funnel Drop-off
SELECT 
    SUM(viewed_product) AS total_product_views,
    SUM(added_to_cart) AS total_cart_adds,
    SUM(made_purchase) AS total_purchases,
    ROUND(SUM(added_to_cart) * 100.0 / NULLIF(SUM(viewed_product), 0), 2) AS view_to_cart_pct,
    ROUND(SUM(made_purchase) * 100.0 / NULLIF(SUM(added_to_cart), 0), 2) AS cart_to_purchase_pct
FROM fact_user_events;
```

**2. Category Profitability**

Plotting total orders against net profit reveals clear "Star Performers." Categories like Jeans generate disproportionately high profit relative to their order volume. The business model is highly resilient, maintaining an average margin of ~50%.

```sql
-- Top Performing Categories by Net Profit and Margin
SELECT 
    category,
    COUNT(*) AS total_items_sold,
    SUM(net_revenue) AS total_net_revenue, 
    SUM(net_profit) AS total_net_profit,   
    ROUND(AVG(net_margin_pct), 2) AS avg_margin_pct, 
    ROUND(SUM(is_returned) * 100.0 / COUNT(*), 2) AS return_rate_pct
FROM fact_orders_enriched
GROUP BY category
ORDER BY total_net_profit DESC
LIMIT 15;
```
**3. Logistics & Fulfillment Health**

A critical operational hazard was identified in the status breakdown. The volume of active, unprocessed orders is nearly identical to the total volume of all-time completed deliveries, indicating severe warehouse strain.

```sql
-- Order Status Bottleneck Check
SELECT 
    status,
    COUNT(order_id) AS total_orders,
    ROUND(COUNT(order_id) * 100.0 / (SELECT COUNT(*) FROM orders), 2) AS pct_of_total
FROM orders
GROUP BY status
ORDER BY total_orders DESC;
```

### 5️⃣ Phase 5: SHARE
A comprehensive Tableau dashboard was developed to monitor the KPIs continuously. 

![Performance Dashboard](images/Performance_Analysis.png)

🔴 **[Click Here to View Interactive Dashboard on Tableau Public](https://public.tableau.com/views/DiagnosingEmptyCalorieGrowthLookerFashionProfitabilityAnalysis/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

**Insights:**

**1. Customer Journey & Audience**
* **The Funnel:** The overall conversion rate sits at **20.6%**. The largest point of friction is cart abandonment; while 45.6% of product views result in a cart addition, only 45.2% of those carts make it through checkout. 
* **Purchasing Power:** Average Order Value (AOV) is incredibly consistent across all age groups and genders, hovering tightly between **$64.00 - $65.00**.

**2. Category Profitability**
* **Star Performers:** A scatter plot analysis of volume vs. profit reveals that *Jeans, Sweaters, and Pants* are the ideal core products (High Volume, High Profit).
* **Untapped Potential:** *Outerwear & Coats* yield massive margins but have lower relative order volumes, presenting a prime target for promotional campaigns. 
* **Stability:** Profit margins have remained steady at ~50%, and return rates are stable at ~10%, despite massive revenue scaling from 2019 to 2024.

**3. Logistics & Fulfillment Health**
* **Warehouse Strain:** A critical operational red flag was identified. There are **81,342** orders currently "In Transit/Processing", which is nearly identical to the total number of historically "Delivered" orders (81,354). 
* **Delivery Times:** For orders that do ship, the delivery time follows a healthy normal distribution, peaking at 3 to 5 days. 

### 6️⃣ Phase 6: ACT
**Strategic Recommendations:**
1. **Deploy Cart Recovery Campaigns:** With significant drop-off from 'Cart Adds' to 'Purchases', implementing automated re-targeting emails or time-sensitive SMS discounts could significantly lift the checkout conversion rate.
2. **Optimize Marketing Spend by Category:** Shift ad spend towards "Star Performer" categories. Specifically, promoting Outerwear & Coats and Suits & Sport Coats will yield the highest margin returns per dollar spent on acquisition. 
3. **Urgent Supply Chain Audit:** The massive backlog of "Processing" orders must be addressed immediately. Executive leadership should audit distribution center staffing, evaluate 3PL (third-party logistics) partnerships, or consider halting aggressive top-of-funnel marketing until the warehouse network can comfortably support the current order volume. 

---

## 👤 Author
**Author:** Nadzeya Kuccuk  
**Connect on LinkedIn:** **[Click Here](https://www.linkedin.com/in/nadzeya-kuccuk)**