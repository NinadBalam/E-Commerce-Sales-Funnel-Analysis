# E-Commerce Sales Funnel Analysis using SQL & Google BigQuery

## Overview

This analysis explores customer behavior across an e-commerce sales funnel using SQL in Google BigQuery.

The objective was to identify funnel drop-offs, evaluate conversion efficiency, compare traffic source performance, analyze customer journey duration, and measure revenue-related KPIs.

The analysis simulates a real-world business scenario where SQL is used to transform raw event-level data into actionable business insights.

---

# Tools Used

* SQL
* Google BigQuery
* Excel

---

# Dataset Information

The dataset contains e-commerce user event data including:

* User ID
* Event Type
* Event Date
* Product ID
* Amount
* Traffic Source

Funnel stages analyzed:

1. Page View
2. Add to Cart
3. Checkout Start
4. Payment Info
5. Purchase

---

# Analyses Performed

## 1. Funnel Stage Analysis

Measured the number of users progressing through each funnel stage to identify major drop-off points.

### Key Observation

A significant drop-off was observed between the Page View and Add-to-Cart stages.

---

## 2. Conversion Rate Analysis

Calculated:

* View-to-Cart Conversion Rate
* Cart-to-Checkout Conversion Rate
* Checkout-to-Payment Conversion Rate
* Payment-to-Purchase Conversion Rate
* Overall Funnel Conversion Rate

### Key Observation

Payment-to-Purchase conversion remained very strong, indicating an efficient checkout process.

---

## 3. Traffic Source Performance Analysis

Compared:

* Organic
* Paid Ads
* Email
* Social Media

using conversion and purchase metrics.

### Key Observation

Email marketing generated the highest conversion efficiency, while Social Media produced high traffic volume but lower conversion performance.

---

## 4. Customer Journey Time Analysis

Measured:

* Average View-to-Cart Time
* Average Cart-to-Purchase Time
* Total Customer Journey Duration

### Key Observation

Users completed purchases within a relatively short time window, indicating low purchase friction.

---

## 5. Revenue Funnel Analysis

Calculated:

* Total Revenue
* Average Order Value (AOV)
* Revenue per Buyer
* Revenue per Visitor

### Key Observation

Average Order Value remained above $100, supporting healthy monetization performance.

---

# SQL Concepts Used

* CTEs (WITH Clause)
* CASE WHEN
* COUNT DISTINCT
* GROUP BY
* Aggregations
* TIMESTAMP_DIFF

---

# Business Recommendations

## UX & Website Optimization

* Improve product discovery and browsing experience.
* Reduce drop-offs between View and Add-to-Cart stages.
* Maintain the current checkout flow due to strong payment conversion performance.

## Marketing Strategy

* Increase focus on high-converting Email Marketing campaigns.
* Improve Social Media targeting and retargeting strategies.
* Prioritize marketing channels with stronger conversion efficiency.

## Revenue & Profitability

* Compare Customer Acquisition Cost (CAC) against Average Order Value (AOV).
* Monitor acquisition efficiency continuously to improve ROI.

---

# Project Structure

sales-funnel-analysis/
│
├── README.md
├── sales_funnel_analysis.sql
├── screenshots/
└── presentation/

---

# Conclusion

This analysis demonstrates how SQL can be used beyond basic querying to evaluate customer behavior, marketing effectiveness, funnel performance, and revenue efficiency in a business-focused analytics workflow.
