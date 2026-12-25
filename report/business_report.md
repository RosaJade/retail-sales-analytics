# Retail Sales Analytics

## Executive Summary

This project looks at two years of retail transaction data from the UCI Online Retail II dataset to understand what actually drives revenue: which customers matter most, which products sell, and when sales happen.

The business brought in roughly **£10.64 million across 20,728 orders from 4,339 customers**. But that revenue isn't spread evenly — far from it. The top 20% of customers account for about **74.66% of total revenue**. That's a strong signal that customer retention isn't just "nice to have" here; it's core to the business staying healthy.

RFM segmentation backs this up. **Champions** — about 21.7% of customers — generate roughly 64.6% of revenue on their own. Meanwhile, there's an **At Risk** group of 178 customers sitting on around £395K in historical spend who haven't bought recently. That's a real, quantifiable reactivation opportunity, not just a hunch.

On top of the customer side, the data also points to clear standout products and a strong seasonal pattern, with sales climbing sharply around November and the holiday period.

Putting it together, the priorities are straightforward: protect the customers who matter most, chip away at how concentrated that revenue is, go after the right inactive customers instead of all of them, and use what we know about products and seasonality to plan better.

---

# 1. Business Context

Knowing how much revenue a business makes only tells half the story. The more useful question is **where that revenue is actually coming from** — which customers, which products, which time of year.

This analysis set out to answer a few practical questions:

* How is revenue spread across the customer base?
* Which customers are worth the most?
* Which customers are we at risk of losing?
* What products are actually driving sales?
* Are there seasonal patterns worth planning around?
* What should the business actually do differently based on all this?

The goal wasn't to produce another dashboard full of numbers — it was to turn the transaction data into recommendations someone could act on.

---

# 2. Data & Methodology

## Dataset

This analysis uses the **UCI Online Retail II dataset**, covering transactions from 2010–2011.

After cleaning, the dataset holds around one million transaction records, with fields including:

* Invoice
* Stock Code
* Product Description
* Quantity
* Invoice Date
* Price
* Customer ID
* Country
* Revenue
* Year
* Month
* Month Name
* Year-Month

## Data Preparation

Before any analysis happened, the data needed cleaning up. That involved:

* Fixing data types
* Converting invoice dates into a usable format
* Calculating revenue per line item
* Building out year and month fields
* Handling invalid quantities and prices
* Removing duplicates
* Rolling the data up into customer- and order-level views

## Analytical Methods

The analysis drew on:

* Descriptive statistics
* Sales trend analysis
* Customer revenue analysis
* Pareto analysis
* RFM customer segmentation
* Product performance analysis
* Seasonal analysis
* Business-focused KPIs

Python and Pandas handled the cleaning and the bulk of the analysis. SQL and Power BI sit on top of that as the implementation and reporting layer.

---

# 3. Overall Business Performance

Here's where things stand at a high level:

| KPI                           |    Result |
| ------------------------------ | --------: |
| Total Revenue                  | ≈ £10.64M |
| Total Orders                   |    20,728 |
| Total Customers                |     4,339 |
| Average Revenue per Customer   |  ≈ £2,048 |
| Median Revenue per Customer    |    ≈ £669 |

Notice the gap between the average (£2,048) and the median (£669) — that gap is the first hint that a small group of high spenders is pulling the average up. The rest of the report digs into exactly who those customers are.

---

# 4. Customer Insights

## 4.1 Customer Revenue Concentration

Breaking revenue down by customer confirms it:

* The top 10% of customers account for about **61.41% of revenue**.
* The top 20% account for about **74.66% of revenue**.

In other words, a relatively small slice of the customer base is carrying most of the business.

### What this means

This is exactly the kind of dependency that should worry a business owner. If even a handful of these top customers leave, the revenue hit would be disproportionate. The priority has to be protecting them — while also working to build up the next tier of customers so the business isn't so exposed.

---

## 4.2 RFM Customer Segmentation

RFM groups customers based on three things:

* **Recency** — how recently they bought something
* **Frequency** — how often they buy
* **Monetary value** — how much they've spent

That gave us these segments:

| Segment              | Customers |  Revenue | Revenue % |
| --------------------- | --------: | -------: | --------: |
| Champions              |       942 | ≈ £5.74M |  ≈ 64.62% |
| Loyal Customers        |       456 |  ≈ £900K |  ≈ 10.13% |
| At Risk                |       178 |  ≈ £395K |   ≈ 4.45% |
| Needs Attention        |       400 |  ≈ £219K |   ≈ 2.46% |
| Hibernating / Lost     |       825 |  ≈ £189K |   ≈ 2.12% |
| Potential Loyalists    |       278 |  ≈ £143K |   ≈ 1.61% |
| Other                  |     1,260 |  ≈£1.29M |   ≈14.61% |

*Revenue figures are rounded.*

---

## 4.3 Champions

Champions make up about **21.7% of the customer base but bring in roughly 64.6% of revenue**. Their profile:

* Recency: ≈ 12 days
* Frequency: ≈ 11.21 purchases
* Monetary value: ≈ £6,096

These are, by a wide margin, the most valuable customers the business has.

### What this means

Keeping Champions happy should be a top priority — arguably the top priority. The energy here should go into engagement and loyalty, not just chasing new customers, since losing even a few Champions would hurt more than losing dozens of low-value ones.

---

## 4.4 At Risk Customers

There are 178 customers in the At Risk segment, together worth roughly **£395K in historical revenue**. Their profile:

* Recency: ≈ 122 days
* Frequency: ≈ 5.48 purchases
* Monetary value: ≈ £2,221

What makes this group interesting is that they clearly used to matter — they just haven't bought anything in a while.

### What this means

This is a genuine reactivation opportunity, and it's a more targeted one than "win back everyone who's gone quiet." The business should prioritize these customers specifically, based on what they were once worth, rather than treating every inactive customer the same way.

---

## 4.5 Hibernating / Lost Customers

This is the largest inactive group — about 825 customers — but they only account for around **2.12% of revenue**. Their average spend is far below what we see in the At Risk group.

### What this means

It's probably not worth spending much on trying to win these customers back individually. A low-cost, automated approach makes more sense here, saving the higher-touch, targeted effort for the At Risk group where the potential payoff is bigger.

---

# 5. Product Insights

Looking at products, the pattern is familiar: a relatively small set of products accounts for a meaningful chunk of total sales. Performance isn't spread evenly across the catalog.

### What this means

A few practical takeaways from this:

* Lean into the products that are already performing well when planning promotions
* Keep an eye on products with consistently strong demand
* Let actual demand — not guesswork — drive inventory decisions
* Use strong products as anchors for cross-selling and retention efforts
* Look at product performance alongside customer value, not in isolation

Revenue and unit volume don't always tell the same story, so it's worth judging products on both, not just whichever number looks more impressive.

---

# 6. Sales & Seasonal Insights

The sales trend analysis covered:

* Monthly revenue
* Monthly orders
* Units sold
* Average order value
* Year-over-year patterns
* Peak trading periods
* Seasonal behavior

The standout pattern here is November and the holiday period — sales climb noticeably during this window.

### What this means

Seasonality clearly plays a real role in performance, so the business should plan around it rather than react to it:

* Start promotional planning earlier
* Prepare inventory ahead of the peak
* Run targeted campaigns aimed at high-value customers before the rush
* Prioritize products that are known to perform well
* Track order volume and AOV closely during peak weeks

It's also worth comparing performance year-over-year going forward, to tell the difference between genuine growth and just the usual seasonal bump.

---

# 7. Business Recommendations

## Recommendation 1 — Protect High-Value Customers

Focus retention efforts on Champions and the higher-value customers in the At Risk group — personalized outreach, loyalty perks, targeted win-back offers.

**Why:** Champions alone drive about 64.6% of revenue, and At Risk customers still carry meaningful historical value.

**Who:** Champions, and higher-value At Risk customers.

**How to measure it:**

* Customer retention rate
* Repeat purchase rate
* At Risk → Active conversion
* Revenue retention

---

## Recommendation 2 — Reduce Customer Concentration Risk

Invest in growing Loyal Customers and Potential Loyalists so the business isn't so reliant on one small group.

**Why:** The top 20% of customers already account for about 74.66% of revenue — that's a lot of eggs in one basket.

**Who:** Loyal Customers and Potential Loyalists.

**How to measure it:**

* Revenue share coming from non-Champion customers
* Repeat purchase rate
* Movement between segments over time
* Revenue per customer

---

## Recommendation 3 — Prioritize Reactivation by Customer Value

Go after commercially valuable inactive customers first, rather than running one blanket win-back campaign for everyone who's gone quiet.

**Why:** At Risk customers are worth considerably more, historically, than the broader Hibernating/Lost group — treating them the same wastes effort.

**Who:** High-value At Risk customers first, then a more selective approach to the rest.

**How to measure it:**

* Reactivation rate
* Revenue recovered
* Repeat purchases after reactivation
* Campaign ROI

---

## Recommendation 4 — Use Product and Seasonal Insights for Commercial Planning

Line up promotions, inventory, and campaigns with the products and time periods that already show strong performance.

**Why:** The data shows clear differences in how products perform and a strong seasonal pattern around the holidays — both are predictable enough to plan around.

**Who:** High-performing products, high-value customers, peak trading periods.

**How to measure it:**

* Product revenue
* Units sold
* Average order value
* Seasonal revenue
* Product contribution

---

# 8. Dashboard

To make this analysis usable day-to-day, it's backed by an interactive Power BI dashboard, connected directly to the PostgreSQL database built during the SQL stage of this project.

It's organized into four pages:

### Executive Overview

![Executive Overview](../powerbi/screenshots/executive_overview.png)

A quick snapshot of overall performance — total revenue, orders, customers, average order value, and the monthly revenue trend, with that November/holiday spike clearly visible.

### Customer Analytics

![Customer Analytics](../powerbi/screenshots/customer_analytics.png)

Shows customer concentration and RFM segments side by side — revenue and customer counts by segment, plus a closer look at At Risk customers for anyone planning a reactivation push.

### Product Performance

![Product Performance](../powerbi/screenshots/product_performance.png)

Top products by revenue and by units sold, plus a total count of distinct products for context on how big the catalog actually is.

### Sales & Trends

![Sales & Trends](../powerbi/screenshots/sales_trends.png)

Monthly revenue and order volume together in one view, making it easy to track performance and seasonality across the full 2010–2011 period.

The idea is that anyone using the dashboard can start at the big picture and drill down into customers, products, or sales trends as needed — supporting the recommendations laid out in Section 7.

---

# 9. Conclusion

The headline finding here is simple: this business has strong revenue, but it's leaning heavily on a small group of customers. Champions alone account for roughly 64.6% of revenue, which makes retention less of a "nice to have" and more of a core priority.

At the same time, the At Risk segment is a genuine opportunity sitting in plain sight — customers who clearly used to matter and just haven't come back yet.

Four things stand out as worth doing next:

1. **Protect the customers who already matter most**
2. **Grow the next tier of valuable customers**
3. **Go after reactivation strategically, not everyone at once**
4. **Let product and seasonal patterns guide planning**

More than anything, this project shows what's possible when you push past basic reporting and actually dig into who's buying, what they're buying, and when — turning raw transaction data into decisions someone could actually act on.