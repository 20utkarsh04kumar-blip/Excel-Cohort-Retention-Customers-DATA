# Customer Cohort Retention & Churn Analysis (Excel, Power Query & Data Model)

## Project Overview
An end-to-end **Customer Cohort Retention & Churn Analysis** built in Microsoft Excel using **Power Query (ETL)**, the **Excel Data Model (Distinct Count)**, dynamic retention matrices, and an interactive **Executive Dashboard**. This project analyzes **325,739 clean e-commerce transactions** across **4,322 unique customers** to identify customer drop-off rates, repeat purchase behavior, and seasonal revenue drivers.

![Executive Dashboard Preview](dashboard_preview.png)

---

## Key Business Metrics & Findings
* **Total Net Revenue:** `$8,110,003.94` across `18,324` orders and `4,322` unique customers.
* **Month-1 Retention vs. Churn:** Average Month-1 customer retention is **`20.69%`** (`79.31%` Month-1 churn), highlighting the first 30 days post-purchase as the highest-leverage window for onboarding and win-back campaigns.
* **Long-Term Loyalty Stabilization:** Customers who survive past Month 1 stabilize at an average monthly retention rate of **`23%–26%`** through Month 12, with a seasonal holiday spike reaching **`50.2%`** in Month 11 for the December cohort.
* **Acquisition vs. Repeat Revenue:** First-time orders (`Cohort_Index = 0`) generate **`$2,026,141`** (`25.0%` of total revenue), while repeat cohorts (`Months 1–12`) drive **`$6,083,863`** (`75.0%` of total revenue).
* **Geographic Concentration:** The **United Kingdom** accounts for **`$6,667,778`** (`82.2%` of total revenue), followed by **Netherlands** (`$253,196`), **EIRE** (`$242,834`), and **Germany** (`$206,667`).

---

## Technical Architecture & Workflow
1. **ETL & Data Cleaning (`Power Query`):**
   * Filtered out null `CustomerID` records, cancelled invoices (`InvoiceNo` starting with `"C"`), and non-positive quantities/unit prices (`325,739` validated rows loaded).
   * Engineered `Order_Month`, `Cohort_Month` (first purchase month per `CustomerID`), and `Cohort_Index` (months elapsed since acquisition).
2. **Cohort Matrix & Heatmap (`Cohort_Matrix`):**
   * Built a Data Model Pivot Table using **`Distinct Count of CustomerID`** across `Cohort_Month` × `Cohort_Index` (`0–12`).
   * Constructed a dynamic **Retention Rate (%) Matrix** with conditional formatting color scales and automated `Avg Retention %` and `Avg Monthly Churn %` rows.
3. **Interactive Dashboard (`Executive_Dashboard`):**
   * Linked KPI cards, Retention Decay Curve, Monthly Revenue & Volume trend, Lifecycle Revenue distribution, Top 10 Markets chart, and a multi-pivot **Country Slicer**.
