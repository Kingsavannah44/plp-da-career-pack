# Interview Preparation — Brian Kipkemoi

---

## Technical Questions

### 1. Explain a LEFT JOIN

A `LEFT JOIN` returns **all rows from the left table** and the matching rows from the right table. Where there is no match, the result is `NULL` for columns from the right table.

**Example:**

```sql
SELECT students.name, grades.score
FROM students
LEFT JOIN grades ON students.id = grades.student_id;
```

This returns every student — even those with no grade record yet. I used this pattern in my Student Management System to list all enrolled students alongside their grades, ensuring students without graded assessments still appeared in the report rather than being silently excluded.

---

### 2. How do you handle missing data?

My approach depends on the volume and cause of missingness:

1. **Understand why data is missing** — is it random, or is there a pattern (e.g., a field that was never collected for older records)?
2. **Assess the scale** — if fewer than 5% of rows are affected, dropping them is usually safe.
3. **Impute when appropriate** — use the mean or median for numerical columns; use the mode for categorical columns. For time-series data, forward-fill or interpolation is often better.
4. **Flag imputed values** — add a boolean indicator column so downstream analysis can distinguish real from imputed data.
5. **Document decisions** — record what was done and why in the analysis notebook.

In Python I use `pandas`: `df.isna().sum()` to profile gaps, `df.fillna()` to impute, and `df.dropna()` when rows are too sparse to salvage. During my PLP capstone I reduced missing values in a 10,000-row transactions dataset from 18% to under 2% using this process.

---

### 3. Mean vs Median — when do you use each?

| Measure | Use when… |
|---------|-----------|
| **Mean** | The distribution is roughly symmetric with no extreme outliers. Example: average test scores. |
| **Median** | The distribution is skewed or contains outliers. Example: salaries, house prices, transaction amounts. |

A concrete example: in my retail sales analysis, average transaction value was skewed by a handful of bulk orders. The mean suggested a healthy spend per customer, but the median revealed that most customers were spending far less. Using the median gave the business a more accurate picture of typical behaviour.

---

### 4. What does a p-value mean?

A **p-value** is the probability of observing results at least as extreme as those in your sample, *assuming the null hypothesis is true*.

- A small p-value (conventionally < 0.05) suggests the observed result is unlikely under the null hypothesis, providing evidence to reject it.
- It does **not** mean the probability that the null hypothesis is true, and it does not measure the size or practical importance of an effect.
- I always pair p-values with effect sizes and confidence intervals to judge whether a statistically significant result is also practically meaningful for the business.

---

### 5. How would you investigate a sudden drop in sales?

I follow a structured diagnostic approach:

1. **Confirm the signal** — verify the drop in multiple systems (database, BI dashboard) to rule out a reporting error or pipeline failure.
2. **Define the scope** — when did it start exactly? Is it all products, regions, or channels, or just a subset?
3. **Segment and drill down** — break the metric by product category, geography, customer segment, and channel to isolate where the drop lives.
4. **Look for external factors** — public holidays, competitor activity, marketing calendar gaps, or macroeconomic events around the same date.
5. **Inspect internal changes** — deployments, pricing changes, promotional end-dates, inventory issues, or payment-gateway problems.
6. **Quantify and present** — build a summary table showing the before/after change by segment and frame a clear hypothesis with supporting evidence.

I applied this approach in my PLP retail sales analysis when weekend revenue was lower than expected despite higher foot traffic — drilling down revealed the basket size was 22% smaller on weekends, which pointed to a browsing vs. restocking behaviour difference rather than a true sales problem.

---

## Behavioural Questions (STAR Method)

### Story 1 — Dealing with messy, incomplete data

**Situation:** During my PLP capstone project I was analysing a dataset of over 10,000 mobile-money transactions. When I loaded the data I found that roughly 18% of the `customer_age` column was missing and several transaction amounts were recorded as negative numbers due to a data-entry error.

**Task:** I needed clean, reliable data before I could perform any segmentation or build summary statistics for the final report.

**Action:** I ran `df.isna().sum()` and `df.describe()` to profile every column. For the missing ages I cross-referenced a secondary user-registration table using a SQL `LEFT JOIN` to recover about half the missing values. The remaining gaps I imputed with the median age and flagged them with a boolean column `age_imputed`. For negative amounts I investigated the source, confirmed they were refunds coded incorrectly, took their absolute values, and added a `transaction_type = 'refund'` label.

**Result:** The cleaned dataset reduced missing values from 18% to under 2% and eliminated all invalid amounts. The segmentation analysis I built on top of it identified a customer cohort with 40% higher average transaction value, which the product team used as the basis for a targeted loyalty promotion.

---

### Story 2 — Leading under pressure as Student President

**Situation:** In my role as Student President at KISE (2025–2026), a scheduled end-of-semester event for 500+ students fell into crisis two days before the date when the main venue cancelled due to a double-booking.

**Task:** As president I was responsible for either finding an alternative solution within 48 hours or communicating a cancellation to the student body — neither of which was acceptable without exhausting every option first.

**Action:** I immediately convened an emergency meeting with the student council and split responsibilities: one team contacted three alternative venues on campus, another updated the event schedule to work in a smaller space by splitting the programme into two sessions, and I personally liaised with the administration to expedite approval for the backup venue. I kept students informed with a brief, honest update posted on the student noticeboard and WhatsApp group, explaining the situation and confirming we were resolving it.

**Result:** We secured a backup venue within 24 hours, restructured the event into two back-to-back sessions, and ran the programme on schedule. Attendance was 90% of the original target. The experience reinforced the value of delegating clearly and communicating transparently under pressure — skills I bring directly into collaborative engineering and analytics teams.
