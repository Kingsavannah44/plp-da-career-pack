# Interview Preparation

---

## Technical Questions

### 1. Explain a LEFT JOIN

A `LEFT JOIN` returns **all rows from the left table** and the matching rows from the right table. Where there is no match, the result is `NULL` for columns from the right table.

**Example:**

```sql
SELECT customers.name, orders.order_id
FROM customers
LEFT JOIN orders ON customers.id = orders.customer_id;
```

This returns every customer — even those who have never placed an order. It is useful when you need to find records in one table that have no corresponding record in another, for example identifying customers who have never purchased.

---

### 2. How do you handle missing data?

My approach depends on the volume and cause of missingness:

1. **Understand why data is missing** — is it random, or is there a pattern (e.g., a sensor that failed for a specific period)?
2. **Assess the scale** — if fewer than 5% of rows are affected, dropping them is usually safe.
3. **Impute when appropriate** — use the mean or median for numerical columns with roughly symmetric distributions; use the mode for categorical columns. For time-series data, forward-fill or interpolation is often better.
4. **Flag imputed values** — add a boolean indicator column so downstream analysis can distinguish real from imputed data.
5. **Document decisions** — record what was done and why in the analysis notebook.

In Python I typically use `pandas` (`df.isna().sum()`, `df.fillna()`, `df.dropna()`) and always check that imputation does not introduce bias.

---

### 3. Mean vs Median — when do you use each?

| Measure | Use when… |
|---------|-----------|
| **Mean** | The distribution is roughly symmetric and has no extreme outliers. Example: average test scores in a class. |
| **Median** | The distribution is skewed or contains outliers. Example: household income, house prices, or response times. |

The classic illustration: if nine people earn KES 30,000/month and one earns KES 3,000,000/month, the mean is ~KES 327,000 — misleading. The median (KES 30,000) accurately describes the typical person.

---

### 4. What does a p-value mean?

A **p-value** is the probability of observing results at least as extreme as those in your sample, *assuming the null hypothesis is true*.

- A small p-value (commonly < 0.05) suggests the observed result is unlikely under the null hypothesis, giving evidence to reject it.
- It does **not** mean the probability that the null hypothesis is true, nor does it measure the size or practical importance of an effect.
- Always pair p-values with effect sizes and confidence intervals to judge practical significance.

---

### 5. How would you investigate a sudden drop in sales?

I follow a structured diagnostic approach:

1. **Confirm the signal** — verify the drop in multiple systems (database, BI tool) to rule out a reporting error or pipeline failure.
2. **Define the scope** — when did it start? Is it all products, regions, or channels, or just a subset?
3. **Segment and drill down** — break the metric by product category, geography, customer segment, and channel to isolate where the drop lives.
4. **Look for external factors** — check for public holidays, competitor activity, marketing calendar gaps, or macroeconomic events around the same time.
5. **Inspect internal changes** — deployments, pricing changes, promotional end-dates, inventory issues, or payment-gateway problems.
6. **Quantify and present** — build a summary table showing the before/after change by segment, and frame a clear hypothesis with supporting evidence for the stakeholder.

---

## Behavioural Questions (STAR Method)

### Story 1 — Dealing with messy, incomplete data

**Situation:** During my capstone project I was analysing a dataset of over 10,000 mobile-money transactions. When I loaded the data I discovered that roughly 18% of the `customer_age` column was missing and several transaction amounts had been recorded as negative numbers due to a data-entry error.

**Task:** I needed clean, reliable data before I could perform any segmentation or build summary statistics for the final report.

**Action:** I first ran `df.isna().sum()` and `df.describe()` to profile every column. For the missing ages I cross-referenced a secondary user-registration table using a `LEFT JOIN` in SQL to recover about half the missing values. The remaining gaps I imputed with the median age and flagged them with a boolean column `age_imputed`. For negative amounts I investigated the source and found they were refunds coded incorrectly; I took their absolute values and added a `transaction_type = 'refund'` label.

**Result:** The cleaned dataset reduced missing values from 18% to under 2% and eliminated all invalid amounts. The segmentation analysis I built on top of it was used to identify a customer cohort with 40% higher average transaction value, which the product team used to design a targeted loyalty promotion.

---

### Story 2 — Communicating a finding to a non-technical stakeholder

**Situation:** During Week 4 of the PLP programme I completed an exploratory analysis of a retail sales dataset. My manager (a non-technical business owner) needed to understand why weekend revenue was consistently lower than weekday revenue despite higher foot traffic.

**Task:** I had to translate a statistical finding — that average basket size on weekends was 22% smaller — into a recommendation the business owner could act on.

**Action:** I built a single-page visual summary in Power BI with two charts: one showing daily revenue vs. foot-traffic side by side, and another showing the distribution of basket sizes by day of week. I removed all jargon from the annotations and wrote a plain-English conclusion: "More people visit on weekends but they buy fewer items per trip — likely because they browse rather than restock." I then proposed two actionable tests: a weekend bundle promotion and repositioning high-margin impulse items near the checkout.

**Result:** The business owner immediately approved a trial bundle promotion for the following weekend. After two weeks, weekend average basket size increased by 9%, a result we tracked in the same Power BI dashboard I had built.
