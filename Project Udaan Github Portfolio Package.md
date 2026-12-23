# Project UDAAN | GitHub Repository & Career Portfolio Package

---

## 1. GitHub Repository Description (Short Bio)
> End-to-end Bangladeshi FMCG Business Intelligence & Management Strategy project (`Udaan Foods & Beverages Ltd.` — simulated 29,072-row SQLite/Sheets dataset, 47/47 automated checks, PVM bridge, working-capital & FY2027-28 scenarios, management report & 14-slide deck). Built 100% on an Android smartphone.

---

## 2. GitHub `README.md` (Copy-Paste Ready)

```markdown
# Project UDAAN | FMCG Business Intelligence & Management Strategy

**Central Question:** *"How can a mid-sized Bangladeshi FMCG company restore profitable growth and improve cash flow without sacrificing market reach?"*

> **Disclosure:** *Udaan Foods & Beverages Ltd.* is a fictional company. All internal transactions, pricing, inventory, and financial datasets are **simulated** for portfolio demonstration. No real company's confidential data was used.

## Key Highlights (TTM Dec 2025 – Nov 2026)
- **Scale & Scope:** 13 normalized tables | **29,072 exact core rows** | `2024-06` snapshot + 29 completed months (`Jul 2024–Nov 2026`)
- **Data Integrity:** **47/47 PASS** automated SQLite checks (row counts, PK uniqueness, BOM → FG roll-forward, `85/15` credit/COD split, AR/AP/Cash reconciliation, 17-line P&L)
- **Core Findings:**
  - Revenue held flat (`BDT 601.16 cr → 600.32 cr`), while **EBIT fell 60.1%** (`8.69% → 3.47%`) and **FCF fell 66.7%** (`19.18 cr → 6.38 cr`)
  - **Beverages line (`L04_BEVERAGES`) pinned at 100% capacity**, driving stockouts and **-8.55% continuing-SKU volume drop** YTD
  - **30 Weak distributors** = `14.5%` of sales but **`39.2%` of total bad debts** (`BDT 39.43 lakh`) and `74.86%` OTIF
  - **Management Plan scenario** (`+10d` inv, `+5d` DSO) unlocks **BDT 20.09 cr one-time cash** (`+2.71 cr/yr` interest saved), but must be paired with price/mix & capacity actions to rebuild EBIT

## Repository Structure
- `/data/` — `project_udaan_datasets_v1.zip` (13 core CSVs + `assumptions.csv` + `benchmark_public.csv`)
- `/sql/` — `udaan_sql_analysis_library.sql` (SQLite Online compatible)
- `/dashboard/` — `Project_Udaan_Visual_Dashboard_and_Spec.html` (Static visual dashboard + Power BI-ready & Google Sheets interactive build spec)
- `/reports/` — `Project_Udaan_Management_Report.md`
- `/presentation/` — `Project_Udaan_Executive_Presentation.md` (14-slide consulting deck blueprint)

## Tools Used (100% Android Smartphone Workflow)
- **Gemini** (project execution, validation scripting, documentation)
- **SQLite Online (Chrome)** (relational queries, reconciliation, aggregations)
- **Google Sheets** (formulas, pivot summaries, charts, dropdowns)
- **Google Docs / Slides / Canva** (management report & executive deck PDF export)
```

---

## 3. CV Project Entry (Concise, ATS-Ready)

**Project UDAAN — FMCG Business Intelligence & Strategy Case Study** *(Simulated Portfolio Project)*
- Designed and audited a 13-table, **29,072-row** relational FMCG model (`Jul 2024–Nov 2026`, `BDT 600 cr` scale), passing **47/47** SQLite reconciliation checks across BOM, weighted-average inventory, `85/15` credit sales, P&L, and cash flow.
- Performed 5-step Price-Volume-Mix (PVM), distributor-tier, capacity, and working-capital analysis, pinpointing a **100% Beverage line bottleneck**, **60% EBIT decline**, and **30 Weak distributors causing 39.2% of bad debts**.
- Built FY2027-28 scenario projections identifying **BDT 20.09 cr** in potential working-capital cash release (`BDT 2.71 cr/yr` interest savings) plus a 6-pillar implementation roadmap protecting **11,229** active outlets.

---

## 4. LinkedIn Project Description & Launch Post

**LinkedIn Project Description:**
> Built an end-to-end Bangladeshi FMCG business intelligence & management strategy case study (`Udaan Foods & Beverages Ltd.` — fictional, simulated data) covering 40 SKUs, 120 distributors, 8 divisions, and 29 months of P&L, BOM, inventory, AR/AP, and cash-flow data (**29,072 rows, 47/47 automated SQLite checks passed**). Executed entirely on an Android smartphone using Gemini, SQLite Online, Google Sheets, Docs, and Slides/Canva.

**LinkedIn Launch Post:**
> Revenue stayed flat at **BDT 600 crore** — yet operating profit fell **60%** and free cash flow fell **67%**.
>
> Over the past project cycle, I built **Project UDAAN** — an end-to-end business intelligence and management strategy case study for a fictional mid-sized Bangladeshi FMCG company (*Udaan Foods & Beverages Ltd.*, all internal data simulated).
>
> The best part? I planned, audited, and executed the workflow using **only my Android smartphone** (SQLite Online, Google Sheets, Google Docs, Slides/Canva, and Gemini).
>
> Key highlights from the 29,072-row, 13-table relational model (47/47 automated reconciliation checks passed):
> - Headline YTD growth (`+BDT 2.16 cr`) masked an **-8.55% continuing-SKU volume drop in Beverages** driven by a **100% capacity bottleneck**.
> - **30 Weak distributors** generated only **14.5%** of sales but caused **39.2%** of total bad debt write-offs.
> - Tightening inventory by **10 days** and DSO by **5 days** unlocks **BDT 20.09 cr** in one-time cash (`BDT 2.71 cr/yr` interest saved at 13.5%), yet **50% cost pass-through alone won't save EBIT** — requiring pack-price architecture and debottlenecking.
>
> Full management report, SQL library, dataset architecture, and 14-slide executive blueprint are published on GitHub. Always happy to connect with FMCG, Finance, BI, and MTO professionals across Bangladesh! #BusinessIntelligence #FMCG #Bangladesh #Strategy #SQL #DataAnalytics #MTO

---

## 5. Five Likely MTO / Business Analyst Interview Questions & Strong Answers

1. **Q: Walk me through the main problem you uncovered in Project UDAAN.**
   - *Strong Answer:* Flat revenue (`BDT 600.32 cr` TTM) hid severe margin and cash erosion — EBIT dropped from **8.69% to 3.47%** (`1.85%` YTD Jul–Nov 2026) and FCF dropped **66.7%**. Three operational levers drove it: unrecovered material inflation, `L04_BEVERAGES` hitting **100%** capacity (hurting volume `-8.55%`), and **30 Weak distributors** absorbing `39.2%` of bad debts with slower collections.

2. **Q: Why did you separate Price, Volume, and Mix — and how did you handle new/discontinued SKUs?**
   - *Strong Answer:* In inflationary FMCG markets, revenue growth often disguises falling kg/litre volumes. I calculated PVM **per kg (food) and per litre (beverages)** strictly on continuing SKUs using baseline weighted-average price $\bar{p}_0$, and placed **2 new** and **2 discontinued SKUs** outside the formulas as actual net sales lines so the 5-step bridge reconciled to `0.00` variance without divide-by-zero distortion.

3. **Q: Why did you distinguish raw-material inventory from FG material value?**
   - *Strong Answer:* Counting `fact_inventory.closing_mat_val` alongside `fact_materials.closing_value` would double-count raw materials already converted into finished goods. Total company inventory is strictly `SUM(fact_materials.closing_value) + SUM(fact_inventory.closing_fg_value)`, which ties cleanly to indirect Operating Cash Flow.

4. **Q: Your Management Plan released BDT 20.09 cr of cash — so why did EBIT still fall?**
   - *Strong Answer:* Working-capital release is a **one-time balance-sheet cash gain** (saving `BDT 2.71 cr/yr` in interest below EBIT), whereas `50%` pass-through on `+5%` material inflation leaves half the cost increase unrecovered inside **COGS**. That proves cash-cycle discipline buys breathing room, but pricing, mix, and wastage cuts must fix the P&L.

5. **Q: What are the biggest limitations of your model?**
   - *Strong Answer:* First, it is simulated data — built to prove analytical rigor, not to make real-company claims. Second, it excludes VAT/SD from AR/AP (keeping ratios clean while slightly understating real-world BDT working capital). Third, scenarios test independent drivers without econometric price elasticity, and `est_stockout_days_proxy` is a proportional proxy rather than timestamped warehouse logs.
