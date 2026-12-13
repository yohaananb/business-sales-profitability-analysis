# Business Sales & Profitability Analysis

**Are customer discounts eroding profit, and how far can the business discount before it loses money?**

An end-to-end analysis in Excel of 1,000 sales transactions from 2023: data cleaning, quality checks, KPI design, PivotTable analysis and business recommendations.

---

## Key results

| KPI | Value |
|---|---|
| Net revenue | €59.7M |
| Total profit | **–€4.16M** |
| Profit margin | **–7.0%** |
| Profitable transactions | 39.6% |
| Average discount | 15.2% |
| Total discounts given | €10.64M |

**Bottom line:** The business sold €59.7M in 2023 but lost €4.16M. Discounts are the main cause: without them, the same sales would have produced an estimated €6.49M profit (+9.2% margin).

---

## Main findings

**1. Discounts turned profit into loss.**
€10.64M was given away in discounts, which moved the margin from +9.2% to –7.0%.

**2. Above roughly 10% discount, sales lose money.**

| Discount level | Profit margin |
|---|---|
| 0–5% | +7.4% |
| 5–10% | +1.9% |
| 10–15% | –2.2% |
| 15–20% | –9.9% |
| 20–25% | –16.8% |
| 25–30% | –24.7% |

![Profit margin by discount level](images/margin_by_discount.png)

**3. The problem is company-wide, not limited to one segment.**
All 4 product categories, all 4 regions, both sales channels and both customer types have negative margins, from –5.6% to –8.1%.

**4. The sales reps who discount most have the worst results.**
David has the highest average discount (16.5%) and the worst margin (–8.9%). Alice has the lowest discount (14.1%) and the best margin (–5.5%).

---

## Recommendations

1. **Cap discounts at 10%.** The break-even average discount is about 9.2%.
2. **Require manager approval** for any discount above 10%.
3. **Stop discounting returning customers by default.** They receive the same average discount as new customers (15.3%) but have a worse margin (–7.8% vs –6.2%).
4. **Review pricing in Furniture and Clothing**, the two categories with the largest losses (–€1.19M and –€1.21M).

---

## Workbook structure

| Sheet | Content |
|---|---|
| `01_RAWDATA` | Original dataset, unchanged |
| `02_CALCULATED_DATA` | Cleaned data with calculated columns: gross sales, discount amount, net revenue, total cost, corrected profit, margin, and time fields |
| `03_DATA_QUALITY` | Formula-based checks for duplicates, missing values, invalid discounts, invalid profit calculations and out-of-range dates, with an overall PASS/CHECK status |
| `04_KPI_CALCULATIONS` | Core business KPIs |
| `05_SALES_ANALYSIS` | Sales by category, region, channel, customer type and month |
| `06_PROFITABILITY` | Profit and margin by category, region, sales rep and month |
| `07_DISCOUNT_ANALYSIS` | Discount by category, a with/without-discount scenario, and profit margin by discount level |
| `08_BUSINESS_INSIGHTS` | Findings, recommendations and limitations |

---

## Dataset

- **Records:** 1,000 sales transactions
- **Period:** January to December 2023
- **Fields:** product, date, sales rep, region, quantity, category, unit cost, unit price, customer type (new/returning), discount, payment method, and sales channel (online/retail)
- **Source:** Kaggle


**Data note:** The `Profit` column in the source data was calculated incorrectly. Profit was recalculated as `Net Revenue – Total Cost` (`Corrected_Profit`) and used throughout the analysis.

---

## Limitations

- A sample of 1,000 transactions from a single year.
- The "without discount" scenario assumes the same volume would have sold at full price. That is unlikely, so the real profit lost to discounts is probably smaller than estimated.

---

## Tools

Excel: formulas, PivotTables, calculated fields, PivotCharts, and data quality checks.

**Coming next:** Python notebooks (data cleaning, EDA, profitability analysis) and a Power BI dashboard.

---

## How to use

Download `business_sales.xlsx` and open it in Excel. The sheets are numbered in reading order, and `08_BUSINESS_INSIGHTS` gives the summary.

---

**Yohana Núñez Benitez** · Data Science & Engineering student
[LinkedIn](https://www.linkedin.com/in/yohana-nunez33) · [GitHub](https://github.com/yohaananb)
