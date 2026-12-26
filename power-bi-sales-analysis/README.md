# Sales Performance & Business Intelligence Dashboard

**Power BI | DAX | Data Modeling | Business Intelligence**

[← Back to Portfolio](../) · [Download Power BI Dashboard](./Sales-Dashboard.pbix?raw=true)

## Project Overview

This project analyzes the historical sales performance of a home
appliance retailer through a four-page interactive Power BI report.

The objective was to transform historical business data into
actionable insights, identify sales opportunities, evaluate
profitability, and understand customer purchasing behavior.

The project covers relational data modeling, custom DAX measures,
time intelligence, interactive visualization, and business
performance analysis.

## Business Problem

The company maintained historical sales records alongside separate
tables containing information about products, customers, stores,
and dates.

However, the lack of centralized reporting made it difficult to
monitor business performance, identify emerging trends, and
evaluate potential growth opportunities.

The analysis focused on answering the following business questions.

- Which products generate the highest and lowest sales?
- Which products contribute the most to profitability?
- How does business performance change over time?
- Which geographic markets contribute the most revenue?
- How do new and returning customers influence sales?
- Are sales fluctuations temporary or part of a sustained trend?

## My Approach

I developed a relational data model by establishing relationships
between the sales table and its corresponding dimension tables.

I then created custom DAX measures to automate KPI calculations,
evaluate business performance, and enable dynamic analysis across
different customer, product, geographic, and time segments.

Finally, I designed four interconnected report pages with
interactive filters, navigation buttons, and custom tooltips.

---
## Dataset Information

This project uses an educational dataset representing a fictional
business scenario. All data cleaning, calculations, analysis, and
dashboard development were performed independently.

# Dashboard Overview

## 01. Executive Summary

![Executive Summary](./screenshots/executive-summary.jpg)

This page provides a consolidated overview of the company's
financial and commercial performance.

### Key Features

- Total sales, costs, profit, and profit margin.
- Year-over-year performance comparisons.
- Average order value and total orders.
- Sales distribution by continent.
- Daily sales trends with a 30-day moving average.
- Dynamic filtering by year, product category, and brand.

### Business Insights

For The Phone Company's cell phone category in 2023, the
dashboard revealed the following results.

| KPI | Result | YoY Change |
|---|---:|---:|
| Total Sales | $352,103.79 | -24.5% |
| Total Costs | $162,906.41 | -24.0% |
| Total Profit | $189,197.38 | -25.0% |
| Profit Margin | 53.73% | — |
| Average Order Value | $994.64 | — |
| Total Orders | 354 | — |

Despite maintaining a profit margin above 50%, the selected
segment experienced a significant decline in sales and profit
compared with the previous year.

Further analysis of order volume, average order value, and
product mix could help identify the main drivers of this decline.

---

## 02. Product Performance

![Product Performance](./screenshots/product-performance.jpg)

This dashboard evaluates individual product performance and
helps identify commercial opportunities across different
categories and brands.

### Key Features

- Dynamic product rankings.
- Best-selling and worst-selling product analysis.
- Average selling price.
- Profit per unit.
- Total units sold.
- Product category and subcategory comparisons.
- Custom product tooltips.

### Business Value

Comparing sales volume with profitability helps determine
whether the most popular products are also the most profitable.

This analysis can support inventory planning, pricing decisions,
product promotions, and commercial strategies.

---

## 03. Customer & Store Analysis

![Customer and Store Analysis](./screenshots/customer-store-analysis.jpg)

This dashboard explores customer behavior, customer acquisition,
and geographic differences in business performance.

### Key Features

- Total customer analysis.
- New and returning customer metrics.
- Average sales per customer.
- Geographic sales distribution.
- Customer acquisition KPIs.
- Interactive customer segmentation.
- Custom customer tooltips.

### Business Insights

For the segment selected in the Executive Summary, North America
represented 61.57% of total sales, followed by Europe and Australia.

| Continent | Sales Contribution |
|---|---:|
| North America | 61.57% |
| Europe | 34.24% |
| Australia | 4.19% |

This concentration of revenue makes North America a priority
for investigating changes in customer acquisition, retention,
and purchasing behavior.

---

## 04. Trend Analysis

![Trend Analysis](./screenshots/trend-Analysis.jpg)

This dashboard examines historical business performance through
time intelligence calculations and trend analysis.

### Key Features

- Rolling 12-month sales.
- Year-to-date growth.
- Historical sales comparisons.
- Profit margin monitoring.
- Monthly performance analysis.
- Dynamic filtering by brand and product subcategory.

### Business Value

Analyzing performance across multiple time periods helps
distinguish short-term fluctuations from sustained changes
in business performance.

These insights can support seasonal planning, performance
monitoring, and future commercial strategies.

---

## Data Modeling

I established relationships between the following tables to
enable consistent analysis across the report.

| Table | Purpose |
|---|---|
| Sales | Historical sales transactions |
| Products | Product information, brands, and categories |
| Customers | Customer information and geographic attributes |
| Stores | Store information |
| Date | Calendar and time intelligence calculations |

## DAX & Technical Implementation

I developed custom DAX measures to automate business metrics
and dynamically recalculate results according to the selected
filter context.

| Calculation | Business Purpose |
|---|---|
| Total Sales | Monitor revenue |
| Total Profit | Evaluate profitability |
| Profit Margin | Measure financial performance |
| Average Order Value | Understand purchasing behavior |
| Profit per Unit | Evaluate product profitability |
| Year-over-Year Growth | Compare annual performance |
| Year-to-Date Growth | Monitor cumulative growth |
| Rolling 12-Month Sales | Evaluate long-term performance |
| 30-Day Moving Average | Reduce short-term fluctuations |
| Dynamic Ranking | Identify leading and underperforming products |

## Technical Skills Demonstrated

- Power BI Desktop
- DAX
- Relational Data Modeling
- Time Intelligence
- KPI Development
- Business Intelligence
- Data Visualization
- Interactive Dashboard Development
- Customer Segmentation
- Sales and Profitability Analysis

## How to Explore the Project

1. Download the Power BI dashboard file.
2. Open it using Power BI Desktop.
3. Navigate between the four report pages.
4. Modify the available filters and slicers.
5. Hover over supported visuals to explore custom tooltips.

[Download Power BI Dashboard](./Sales-Dashboard.pbix?raw=true)

---

## Author

**Daniel Urbina**

Data Analyst | Machine Learning | Web Development

[LinkedIn](https://www.linkedin.com/in/daniel-urbina-6532981aa/) ·
[GitHub](https://github.com/DanielUrbinan)
