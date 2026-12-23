# Project UDAAN | FMCG Business Intelligence & Management Strategy

**Central Question:** *"How can a mid-sized Bangladeshi FMCG company restore profitable growth and improve cash flow without sacrificing market reach?"*

> **Disclosure:** *Udaan Foods & Beverages Ltd.* is a fictional company. All internal transactions, pricing, inventory, and financial datasets are **simulated** for portfolio demonstration. No real company's confidential data was used.

## Key Highlights (TTM Dec 2025 – Nov 2026)
- **Scale & Scope:** 13 normalized tables | **29,072 exact core rows** | `2024-06` snapshot + 29 completed months (`Jul 2024–Nov 2026`)
- **Data Integrity:** **47/47 PASS** automated SQLite checks (row counts, PK uniqueness, BOM to FG roll-forward, `85/15` credit/COD split, AR/AP/Cash reconciliation, 17-line P&L)
- **Core Findings:**
  - Revenue held flat (`BDT 601.16 cr → 600.32 cr`), while **EBIT fell 60.1%** (`8.69% → 3.47%`) and **FCF fell 66.7%** (`19.18 cr → 6.38 cr`)
  - **Beverages line (`L04_BEVERAGES`) pinned at 100% capacity**, driving stockouts and **-8.55% continuing-SKU volume drop** YTD
  - **30 Weak distributors** = `14.5%` of sales but **`39.2%` of total bad debts** (`BDT 39.43 lakh`) and `74.86%` OTIF
  - **Management Plan scenario** (`+10d` inv, `+5d` DSO) unlocks **BDT 20.09 cr one-time cash** (`+2.71 cr/yr` interest saved), but must be paired with price/mix & capacity actions to rebuild EBIT

## Files in This Repository
- `project_udaan_datasets_v1.zip` — 13 core CSVs + `assumptions.csv` + `benchmark_public.csv`
- `udaan_sql_analysis_library.sql` — SQLite Online-compatible SQL query library
- `Project_Udaan_Visual_Dashboard_and_Spec.html` — Static visual dashboard + Sheets & Power BI-ready spec
- `Project_Udaan_Management_Report.md` — Full executive management report
- `Project_Udaan_Executive_Presentation.md` — 14-slide consulting deck blueprint

## Tools Used (100% Android Smartphone Workflow)
Gemini • SQLite Online (Chrome) • Google Sheets • Google Docs • Google Slides / Canva
