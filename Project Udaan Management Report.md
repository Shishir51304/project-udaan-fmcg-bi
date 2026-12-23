# Project UDAAN | Executive Management Report

**Company:** Udaan Foods & Beverages Ltd. *(fictional Bangladeshi FMCG company; all internal data are simulated)*
**Reporting Baseline:** Trailing 12 Months (`Dec 2025 – Nov 2026`), compared against `FY2024-25`, `FY2025-26`, and `Jul–Nov 2026 vs. Jul–Nov 2025`
**Date:** 23 December 2026

---

## 1. Executive Summary

Udaan Foods & Beverages Ltd. generated **BDT 600.32 crore** in trailing 12-month (TTM) net sales (`Dec 2025–Nov 2026`), maintaining top-line scale near FY2024-25 (`BDT 601.16 crore`). However, profitability and cash generation eroded sharply:

- **EBIT collapsed 60.1%** from **BDT 52.26 crore (8.69%)** in FY2024-25 to **BDT 20.85 crore (3.47%)** in TTM — and slid to **1.85%** (`BDT 4.52 crore`) in `Jul–Nov 2026` vs. **5.72%** (`BDT 13.86 crore`) in `Jul–Nov 2025`.
- **Free Cash Flow fell 66.7%** from **BDT 19.18 crore** (FY2024-25) to **BDT 6.38 crore** (TTM), with `Jul–Nov 2026` FCF down **73.3%** YoY (`BDT 4.59 crore` vs. `17.16 crore`).
- **Four root causes explain the squeeze:** (1) raw & packaging material inflation outpacing net price increases, (2) a **100% capacity ceiling on Line `L04_BEVERAGES`** driving chronic stockouts and **-8.55%** YoY volume drop in continuing Beverage SKUs, (3) **rising trade discounts (`5.86% → 6.50%` of gross sales)** and sluggish working-capital velocity (**CCC `48.6d → 53.8d`**), and (4) **30 Weak-tier distributors** generating only **14.5%** of sales (`BDT 86.75 crore`) while driving **39.2%** of total bad debt write-offs (`BDT 39.43 lakh` out of `100.51 lakh`) and **74.86%** OTIF.
- **Recommended path:** Execute a sequenced FY2027-28 turnaround pairing **targeted price/pack architecture**, **Beverage line debottlenecking**, **10-day inventory reduction + 5-day DSO tightening** (releasing **BDT 20.09 crore** one-time cash and saving **BDT 2.71 crore/year** in borrowing costs at 13.5%), and **credit-term restructuring on Weak distributors** without shrinking active retail reach (**11,229 avg monthly active outlets**).

---

## 2. Company Background & Central Management Problem

- **Structure (simulated):** Head office in Dhaka; single plant in Gazipur with 4 lines (`L01_BISCUITS`, `L02_SNACKS`, `L03_NOODLES`, `L04_BEVERAGES`); 40 SKUs (2 new, 2 discontinued in FY2025-26); 120 distributors across 8 divisions.
- **Fiscal year:** July–June (`FY2024-25`, `FY2025-26`, and 5 completed months `Jul–Nov 2026` of `FY2026-27`). December 2026 is excluded as incomplete.
- **Central Management Question:** *"How can the company restore profitable growth and improve cash flow without sacrificing market reach?"*
- **Macro context (public sources cited in Project Brief v2.2):** High domestic inflation, smaller-pack consumer downtrading, and tight credit conditions (elevated NPLs raising working-capital borrowing costs). Public comparables: **Olympic Industries** (`FY2025-26`: `23.8%` GM, `7.5%` EBIT) and **AMCL (PRAN)** (`FY2024-25`: `19.1%` GM, `7.2%` EBIT, `118` year-end inv days, `14` year-end AR days). *Simulated company data are never mixed into public benchmark tables.*

---

## 3. Data Model, Methodology & Validation Summary

- **Architecture:** 13 normalized core tables (**29,072 exact rows**) + `assumptions.csv` + `benchmark_public.csv`.
- **Opening baseline:** `2024-06` balance-sheet snapshot rows embedded in `fact_inventory` (40), `fact_materials` (6), `fact_distributor_month` (120), and `fact_finance` (1).
- **Validation result:** Independent SQLite audit executed **47 automated checks** (exact row counts, duplicate PKs, `2024-06` snapshot tie-outs, BOM explosion, raw-material qty/value/AP roll-forwards, FG qty/value roll-forwards, zero capacity breaches, zero negative inventory, SKU↔Distributor reconciliation at `month × region × category`, `85/15` credit/COD split, AR roll-forward, depreciation non-double-counting, tax rule `MAX(0, 0.275 × PBT)`, signed `net_debt`, and cash roll-forward). **Result: 47/47 PASS, 0 FAILED.**

---

## 4. Financial Performance & P&L Bridge (BDT Crore)

| Line Item | FY2024-25 | FY2025-26 | TTM Dec25–Nov26 | YTD Jul–Nov 2025 | YTD Jul–Nov 2026 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Gross Sales | 652.12 | 651.98 | 655.51 | 263.73 | 267.27 |
| Less: Trade Discounts | (38.23) | (41.25) | (42.63) | (16.44) | (17.81) |
| Less: Sales Returns | (12.73) | (12.56) | (12.56) | (5.04) | (5.04) |
| **Net Sales** | **601.16** | **598.16** | **600.32** | **242.26** | **244.42** |
| COGS — Materials & Conversion | (430.79) | (444.05) | (452.89) | (177.98) | (186.82) |
| COGS — Material Wastage & FG Write-offs | (9.98) | (10.54) | (10.78) | (4.13) | (4.36) |
| COGS — Fixed Factory & Depr. | (31.82) | (33.15) | (33.74) | (13.67) | (14.26) |
| **Gross Profit (Full COGS)** | **128.56** | **110.42** | **102.92** | **46.47** | **38.97** |
| Gross Margin % (Full COGS) | 21.39% | 18.46% | 17.14% | 19.18% | 15.94% |
| Gross Margin % (Var. + Losses) | 26.68% | 24.00% | 22.76% | 24.83% | 21.78% |
| Variable S&D (Freight + Incentives) | (29.25) | (31.04) | (32.01) | (12.32) | (13.29) |
| **Contribution Margin** | **141.11** | **123.07** | **115.42** | **51.96** | **44.31** |
| Contribution Margin % | 23.47% | 20.58% | 19.23% | 21.45% | 18.13% |
| Fixed Selling, Admin & Bad Debt | (47.06) | (49.19) | (50.06) | (20.30) | (21.16) |
| **Operating Profit (EBIT)** | **52.26** | **30.19** | **20.85** | **13.86** | **4.52** |
| **Operating Margin %** | **8.69%** | **5.05%** | **3.47%** | **5.72%** | **1.85%** |
| Interest Expense | (3.76) | (2.34) | (2.05) | (1.15) | (0.85) |
| Profit Before Tax (PBT) | 48.50 | 27.85 | 18.80 | 12.71 | 3.67 |
| Tax Expense (27.5% on PBT > 0) | (13.34) | (7.66) | (5.17) | (3.50) | (1.01) |
| **Net Profit** | **35.16** | **20.19** | **13.63** | **9.22** | **2.66** |
| Operating Cash Flow (OCF) | 32.98 | 33.95 | 20.18 | 23.61 | 9.84 |
| Capex | (13.80) | (15.00) | (13.80) | (6.45) | (5.25) |
| **Free Cash Flow (FCF)** | **19.18** | **18.95** | **6.38** | **17.16** | **4.59** |
| **Break-even Net Sales** *(const. mix)* | **378.53** | **451.44** | **491.88** | **177.64** | **219.48** |

**Business meaning:** Break-even net sales rose **BDT 113.35 crore (+29.9%)** since FY2024-25 while net sales stayed flat—shrinking Udaan's margin of safety from **37.0%** (`FY2024-25`) to just **18.1%** (`TTM`).

---

## 5. Price-Volume-Mix (PVM) Decomposition (`YTD Jul–Nov 2025 → Jul–Nov 2026`, BDT Crore)

| Category | Period 0 | Price | Volume | Mix | New SKUs | Discont. SKUs | Period 1 | Cont. Vol % | Bridge Var. |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Biscuits (`kg`) | 86.41 | +3.87 | +0.77 | +0.30 | 0.00 | (5.93) | 85.43 | +0.96% | 0.00 |
| Snacks (`kg`) | 56.78 | +2.41 | +1.15 | +0.44 | 0.00 | (2.69) | 58.10 | +2.13% | 0.00 |
| Noodles (`kg`) | 51.52 | +1.94 | (2.52) | +0.28 | 0.00 | 0.00 | 51.22 | **-4.90%** | 0.00 |
| Beverages (`litre`) | 47.54 | +1.61 | (4.06) | +0.34 | +4.24 | 0.00 | 49.67 | **-8.55%** | 0.00 |

**Management implication:** Headline YTD growth (`+2.16 cr`) is **purely price and new-SKU driven** (`+9.83 cr` price, `+4.24 cr` new Beverage SKU `BEV09`). Core continuing-SKU volume **fell sharply in Beverages (`-8.55%`) and Noodles (`-4.90%`)**—masking underlying demand/capacity trouble.

---

## 6. Operational, Distributor & Working-Capital Analysis

- **Line Capacity Bottleneck (`TTM`):**
  - `L04_BEVERAGES`: **100.0% avg / 100.0% peak** *(severe structural bottleneck causing unfulfilled orders & stockouts)*
  - `L03_NOODLES`: **79.3% avg / 89.6% peak**
  - `L02_SNACKS`: **74.3% avg / 90.7% peak**
  - `L01_BISCUITS`: **59.6% avg / 77.3% peak** *(excess spare capacity)*
- **Service & Logistics (`TTM`):** **OTIF 81.79%**, **avg monthly active outlets 11,229**, **outbound delivery cost BDT 24.32/case**.
- **Distributor Tier Economics (`TTM`):**

| Tier | Count | Net Sales (Cr) | Share | DSO (days) | Bad Debt (Lakh) | Bad Debt % Credit | OTIF % | Avg Outlets/Mo |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Strong | 37 | 257.35 | 42.9% | 21.5 | 21.88 | 0.10% | 83.42% | 5,045 |
| Avg | 53 | 256.22 | 42.7% | 23.4 | 39.20 | 0.18% | 83.33% | 4,671 |
| **Weak** | **30** | **86.75** | **14.5%** | **26.4** | **39.43** | **0.53%** | **74.86%** | **1,513** |

- **Working Capital & Public Benchmark Alignment:**
  - `FY2024-25`: DSO `22.5d` | DIO(var) `51.2d` | DPO `25.0d` | **CCC `48.6d`**
  - `TTM Dec25–Nov26`: DSO `23.0d` | DIO(var) `54.3d` | DPO `23.5d` | **CCC `53.8d`** (`+5.2d` deterioration)
  - *Benchmark comparison (year-end full-cost definition matching statutory reports):* Udaan `49.7` inventory days vs. AMCL (PRAN) `118` days; Udaan `19.7` receivable days vs. AMCL `14` days *(Olympic working-capital days remain marked `"to be collected"` from audited annual reports).*

---

## 7. FY2027-28 Illustrative Scenario Projections *(On TTM Baseline — Not Actual Results)*

| Scenario | Infl. | Vol. | Pass-Thru | Inv Days Imp. | DSO Days Imp. | Net Sales (Cr) | EBIT (Cr) | EBIT % | One-Time Cash Released (Cr) | Annual Int. Saving (Cr) | Net Profit (Cr) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Base | 0% | 0% | 0% | 0 | 0 | 600.32 | 20.85 | 3.47% | 0.00 | 0.00 | 13.63 |
| Downside | +10% | -5% | 50% | 0 | -5 | 590.14 | (5.76) | -0.98% | (6.87) | (0.93) | (8.73) |
| **Management Plan** | **+5%** | **0%** | **50%** | **+10** | **+5** | **610.76** | **10.41** | **1.70%** | **20.09** | **2.71** | **8.03** |
| Stress | +15% | -10% | 0% | 0 | -5 | 540.29 | (48.89) | -9.05% | (6.29) | (0.85) | (51.79) |

**Key strategic takeaway:** Even the **Management Plan** (`+10` inv days, `+5` DSO days) unlocks **BDT 20.09 crore** of cash, *but* `50%` inflation pass-through still leaves EBIT down **BDT 10.44 crore** (`20.85 → 10.41 cr`). Protecting profitability requires **combining working-capital release with pricing discipline, waste reduction, and Beverage debottlenecking**.

---

## 8. Strategic Recommendations & 12-Month Implementation Roadmap (FY2027-28)

| # | Problem & Evidence | Proposed Action | Target Impact | Timeline | Owner | KPI |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `L04_BEVERAGES` pinned at **100%** utilisation; `-8.55%` continuing vol | Add shift capacity / toll-bottling during Mar–Jun peak & prioritize top-margin Beverage SKUs | Recover lost summer sales; lift fill rate >95% | Q1–Q2 | Operations & Supply Chain | Line Util. %, Fill Rate |
| 2 | Material inflation outpacing price; GM down `4.25pp` (`21.39%→17.14%`) | Execute **pack-price architecture** (target **75–85%** cost pass-through on inelastic small/core packs); cut `MAT_PRIMARY_PKG` waste | Restore **+1.5–2.5pp** gross margin (`~BDT 9–15 cr` EBIT) | Q1–Q3 | Commercial & Finance | Net Price/kg, GM% |
| 3 | **30 Weak distributors** = `14.5%` sales, **`39.2%` bad debt**, `26.4d` DSO | Shift chronic overdue accounts to **partial COD / bank-guarantee credit** while keeping retail outlets covered via nearby Strong/Avg sub-distributors | Cut bad debt by ~40% (`~BDT 16 lakh`); protect **1,513** outlets | Q1–Q2 | Sales & Credit Control | Tier DSO, Bad Debt %, Active Outlets |
| 4 | Inventory & DSO lock-up (`CCC 53.8d`; `BDT 73.68 cr` TWC) | Trim slow/large-pack safety buffers by **10 days**; enforce **5-day faster DSO** via early-pay slab rebates | **BDT 20.09 cr** cash release; **BDT 2.71 cr/yr** interest saved | Q1–Q4 | Finance & Planning | DIO, DSO, CCC, OCF |
| 5 | `BDT 10.78 cr` TTM loss (`4.95 cr` material wastage + `5.83 cr` FG write-offs) | Tighten FEFO dispatch, humid-storage controls, and cut expiry/damage write-offs by 25% | **~BDT 2.7 cr/yr** direct EBIT lift | Q1–Q4 | Plant & Warehouse | Wastage %, Expiry % |
| 6 | Trade discounts rose `5.86% → 6.50%` of gross sales | Tie distributor incentives to **volume growth + timely collection** instead of unconditional flat rebates | Reclaim `0.5%` of gross sales (`~BDT 3.3 cr/yr`) | Q2–Q4 | Trade Marketing | Discount %, Incentive ROI |

---

## 9. Risks, Limitations & Simulated-Data Disclosure

- **Simulated data disclaimer:** Udaan Foods & Beverages Ltd. is a fictional company. All internal transactions, prices, costs, and distributor records are simulated for portfolio demonstration.
- **Methodological simplifications:** VAT/SD excluded from AR/AP/sales; fixed factory overhead expensed monthly (statutory full-cost DIO computed separately only for benchmarking); no dynamic price elasticity in scenarios; `est_stockout_days_proxy` is an estimated ratio proxy, not warehouse log timestamps; Olympic Industries' working-capital days remain pending annual report verification.
