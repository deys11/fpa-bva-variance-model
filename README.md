
# Budget vs. Actuals (BvA) Variance & EBITDA Bridge Model

A practical FP&A variance analysis and EBITDA waterfall model built in Python (`pandas`, `numpy`, `plotly`).

## Project Scope
1. **12-Month P&L Model:** Budget vs. Actual Revenue, COGS, OpEx, and EBITDA.
2. **Variance Decomposition:** Dollar/percentage variances, automatic Favorable/Unfavorable flags, and Price vs. Volume variance split.
3. **Executive EBITDA Bridge:** Interactive Plotly waterfall chart bridging Budget EBITDA to Actual EBITDA.

---

# 2019 Budget vs. Actuals (BvA) Variance & Margin Root-Cause Analysis

An end-to-end **FP&A P&L variance diagnostic** built in Python (`pandas`, `plotly`) using the AdventureWorks ERP dataset. Rather than replicating standard spreadsheet reporting, this project uses Python where it adds distinct analytical value: automating multi-tab ERP data reconciliation, parameterizing top-down Annual Operating Plan (AOP) scenarios, and scanning **111 product SKUs** simultaneously to isolate unit-level margin erosion.

---

## Executive Summary & Key Findings

* **Portfolio Gross Profit Beat (+$924.7K / +27.6% vs. Plan):** Total 2019 Gross Profit rose from **$3.35M** (Plan) to **$4.28M** (Actual), driven primarily by **Bikes (+$664.5K)** and **Accessories (+$286.4K)**, while **Clothing (+$48.7K)** also outperformed plan.
* **Top-Line Growth Masking Margin Erosion in Components (-$74.9K / -15.3% GP Miss):** Although Components beat its 2019 revenue plan by **+$1.33M**, COGS surged **+$1.41M** above plan—compressing category Gross Margin from **11.8%** planned to **7.6%** actual.
* **SKU-Level Root-Cause Diagnosis (53 of 111 SKUs Missing Plan):** Scanning every Component SKU confirmed **0.0% line-item discounting** across all underperforming items and isolated three operational drivers:
  1. **Unit Margin Compression on Core Road Frames:** Unit volume grew up to **+41%** on flagship frames (*ML Road Frame-W - Yellow, 44*; *HL Road Frame Red/Black*), yet per-unit profit collapsed to under $7/unit—indicating unrecovered standard cost inflation or reseller list-price cuts.
  2. **Wheel Volume Contraction & Unreplaced SKU Discontinuations:** Steep volume declines (30%–77%) across five core wheel SKUs drove **-$56.1K** in unfavorable GP variance, compounded by **-$11.3K** from retiring *HL Mountain Frame - Silver, 48* (`88` $\rightarrow$ `0` units) without an active replacement SKU.
  3. **Negative-Margin 2019 Touring Frame Launches (-$6.5K Direct Loss):** Six newly launched *HL/LL Touring Frame* SKUs with zero 2018 baseline volume sold at **negative gross margins** in 2019 (`-$77` to `-$1,936` per SKU), eroding profit on every unit shipped.

---

## Commercial FP&A Recommendations

1. **Immediate Pricing & Cost Audit:** Freeze below-cost reseller pricing on *HL/LL Touring Frames* and *HL Road Frame 48* SKUs; reconcile 2019 standard cost roll-ups with procurement prior to setting 2020 price lists.
2. **Forecast Re-Baselining & SKU Lifecycle Governance:** Reset 2020 wheel volume assumptions to current run-rates and enforce replacement-SKU mapping before retiring legacy frames.

---

## Methodology & Analytical Design

* **Data Ingestion & Modeling:** Joined `Sales_data` and `Product_data` from `AdventureWorks Sales.xlsx` on `ProductKey` and derived fiscal year/month periods from `OrderDateKey`.
* **Parameterized Plan Baseline (`PLAN_GROWTH = 0.15`):** Because the raw ERP extract lacks a separate budget fact table, 2019 Plan is modeled as a parameterized **+15% top-down growth hurdle** over full-year 2018 actuals—structured as a single global variable to allow instant sensitivity testing across scenarios.
* **Visual & Diagnostic Outputs:**
  * **Category BvA Table:** Revenue, COGS, Gross Profit ($ and %), and favorable/unfavorable variances by product category.
  * **Interactive Waterfall Bridge:** Plotly Gross Profit bridge reconciling **2019 Budget GP ($3.35M)** to **2019 Actual GP ($4.28M)** across category variances.
  * **SKU Variance Screener:** Automated `groupby` / `unstack` diagnostic isolating all 53 underperforming Component SKUs by unit volume shift, discount rate, and plan vs. actual Gross Profit.

---

## Repository Structure

```text
├── bva_variance_analysis.ipynb   # Full Python notebook: ETL, BvA table, Plotly waterfall bridge, and SKU root-cause diagnostic
├── AdventureWorks Sales.xlsx     # Source ERP workbook (Sales_data and Product_data tabs)
└── README.md                     # Executive findings, commercial recommendations, and methodology
