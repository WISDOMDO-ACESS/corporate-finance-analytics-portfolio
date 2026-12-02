# Multi-Entity Accounts Receivable, Credit Risk & Cash Collection Analytics

![Executive Overview](screenshots/01_executive_overview.png)

## 1. Executive Summary & Business Problem
Multinational and regional finance teams managing receivables across multiple currencies (`GHS`, `NGN`, `KES`, `ZAR`, `GBP`, `USD`) often struggle with distorted Days Sales Outstanding (DSO), unmonitored credit-limit breaches, and collection teams chasing customers over internal billing disputes rather than true payment delinquency.

This end-to-end Corporate Finance & Treasury solution models multi-currency B2B receivables across regional entities (**Ghana, Nigeria, Kenya, South Africa, the United Kingdom, and the United States**) as of the **November 30, 2026** cut-off date—delivering automated ERP sub-ledger audit controls, dispute root-cause isolation, tiered bad-debt provisioning, and prioritized Monday-morning collector workflows.

---

## 2. Key Findings & Financial Impact
* **Working Capital Exposure:** Identified **$165,920 (`166K`)** in total net open receivables, of which **$122,920 (`123K` / `74.1%`)** is past due, resulting in a consolidated **Actual DSO of `81.98` days** and a **Collection Effectiveness Index (CEI) of `0.40` (`40.0%`)**.
* **Dispute vs. Delinquency Separation:** Isolated **$68,000 (`68K` / `55.3%` of overdue AR)** held up by internal operational disputes (**Pricing Disputes**, **Missing POs**, and **Delivery Disputes**)—preventing premature escalation on contested accounts while prioritizing **$54,920 (`55K`)** in true undisputed delinquency.
* **Credit Control & Bad-Debt Provisioning:** Flagged three customers breaching their `100%` credit limits—**Accra Metro Retail (`133.3%`)**, **Midlands Manufacturing (`119.5%`)**, and **Nairobi Fresh Mart (`111.1%`)**—for immediate credit hold, and quantified **$36,796 (`37K`)** in expected credit loss reserves across standard aging buckets.
* **ERP Sub-Ledger Audit Controls:** Audited **15 invoices** and caught **3 critical ERP posting anomalies** prior to month-end close (`INV-1013` over-collected, `INV-1014` marked Paid with an open balance, and `INV-1015` marked Open despite full settlement).

---

## 3. Data Architecture & Technical Stack
* **Relational Database & SQL Engineering (`SQLite`):** Built a normalized **5-table Star Schema** (`dim_entities`, `dim_customers`, `dim_products`, `fact_invoices`, `fact_payments`) with multi-currency FX conversion to USD and **3 production SQLite views**:
  1. `vw_ar_data_quality_audit`: Automated sub-ledger reconciliation flagging ERP status mismatches and overpayments.
  2. `vw_ar_invoice_aging`: Cut-off date (`2026-11-30`) net open balance calculation, aging bucket classification, dispute separation, and tiered bad-debt reserve modeling.
  3. `vw_ar_customer_collection_priority`: Customer-level credit utilization and rule-based collector action routing.
* **BI & Financial Modeling (`Power BI & DAX`):** Engineered dynamic DAX measures (`Total Net Open AR`, `Total Overdue AR`, `True Delinquent AR`, `Disputed AR`, `Estimated Bad-Debt Reserve`, `Actual DSO`, `CEI %`) across a **3-page executive report**:
  * **Page 1 — Executive Overview:** Consolidated KPI cards, country exposure, and aging bucket risk breakdown.
  * **Page 2 — Collections & Credit Risk:** Credit limit breach visualization (`100%` threshold line) and prioritized collector action table.
  * **Page 3 — ERP Data Quality Audit:** Sub-ledger exception tracking for month-end close reconciliation.

![Collections & Credit Risk](screenshots/02_collections_credit_risk.png)
![ERP Data Quality Audit](screenshots/03_erp_data_quality_audit.png)
