# Project UDAAN | 14-Slide Executive Presentation Script & Layout Guide

*Ready to copy directly into **Google Slides** or **Canva** on Android (16:9 widescreen). Keep one message per slide, max 3–4 short bullets, and insert the corresponding chart from `Project_Udaan_Visual_Dashboard_and_Spec.html`.*

---

### Slide 1 — Title Slide
- **Title:** Project UDAAN: Restoring Profitable Growth & Cash Flow
- **Subtitle:** Business Intelligence & Management Strategy Assessment | Udaan Foods & Beverages Ltd.
- **Footer:** *Fictional company — all internal data simulated | Historical window: Jul 2024–Nov 2026 | Prepared Dec 2026*

### Slide 2 — Executive Summary (Answer First)
- **Action title:** Revenue held steady at BDT 600 cr, but EBIT fell 60% and FCF fell 67%
- **3 KPI callouts:** `BDT 600.32 cr` TTM Net Sales | `3.47%` TTM EBIT (`down from 8.69%`) | `BDT 6.38 cr` TTM FCF (`down from 19.18 cr`)
- **Core takeaway:** Working-capital release unlocks **BDT 20.09 cr** cash, but pricing discipline + Beverage debottlenecking are essential to save margins.

### Slide 3 — Business Context & Central Question
- **Action title:** One plant, 40 SKUs, 120 distributors across 8 divisions
- **Visual:** Simple 4-box overview (Dhaka HQ / Gazipur Plant / 4 Categories / 11,229 Avg Monthly Outlets)
- **Central question:** *"How can Udaan restore profitable growth and improve cash flow without sacrificing market reach?"*

### Slide 4 — Data Architecture & Validation Rigor
- **Action title:** 13 normalized tables, 29,072 rows, 47/47 automated checks passed
- **Bullets:**
  - `2024-06` opening snapshots + 29 completed months (`Jul 2024–Nov 2026`)
  - Exact SQLite reconciliations: Sales, BOM, Material/FG roll-forwards, AR/AP, Cash, and 17-line P&L
  - Zero phantom deliveries, zero capacity breaches, zero double-counting

### Slide 5 — Financial Performance Trend
- **Action title:** Margin compression drove a 67% YoY EBIT drop in Jul–Nov 2026
- **Visual:** Table/chart comparing `FY2024-25` (`8.69%` EBIT) → `FY2025-26` (`5.05%`) → `TTM` (`3.47%`) → `YTD Jul–Nov 2026` (`1.85%`)
- **Note:** Break-even net sales jumped `+29.9%` (`378.5 → 491.9 cr`).

### Slide 6 — Price-Volume-Mix (PVM) Reality Check
- **Action title:** Headline YTD growth (+BDT 2.16 cr) masked sharp Beverage & Noodle volume drops
- **Visual:** 5-step waterfall / table (`YTD Jul–Nov 2025 → 2026`)
- **Key stats:** Price `+9.83 cr` & New SKU `BEV09 +4.24 cr` offset **-8.55%** continuing Beverage vol (`-4.06 cr`) and **-4.90%** Noodles vol (`-2.52 cr`).

### Slide 7 — Public Market Benchmarking (Plausibility Check)
- **Action title:** Udaan's compressed margin now trails both listed Bangladeshi peers
- **Visual:** Compact table — **Olympic Industries** (`FY25-26`: `23.8%` GM, `7.5%` EBIT) | **AMCL PRAN** (`FY24-25`: `19.1%` GM, `7.2%` EBIT, `118` inv days, `14` AR days) | **Udaan TTM** (`17.1%` full GM, `3.47%` EBIT, `49.7` YE full inv days, `19.7` YE AR days).
- *Footnote: Third-party public figures kept strictly separate from simulated data.*

### Slide 8 — Operational Bottleneck: Gazipur Plant
- **Action title:** Beverages ran at 100% capacity while Biscuits had 40% idle headroom
- **Visual:** Horizontal bar chart of TTM avg vs peak utilisation (`L04_BEVERAGES 100.0%`, `L03_NOODLES 79.3%`, `L02_SNACKS 74.3%`, `L01_BISCUITS 59.6%`)
- **KPIs:** `81.79%` OTIF | `BDT 24.32/case` outbound freight | `BDT 10.78 cr` wastage + FG write-offs.

### Slide 9 — Distributor Tier Economics (The 30-Account Drag)
- **Action title:** 30 Weak distributors drive 39% of bad debts on just 14.5% of sales
- **Visual:** 3-tier comparison table (`Strong`: 37 dist., `42.9%` sales, `21.5d` DSO, `0.10%` BD | `Avg`: 53 dist., `42.7%`, `23.4d`, `0.18%` | `Weak`: 30 dist., `14.5%`, `26.4d`, **`0.53%` BD**, `74.86%` OTIF).

### Slide 10 — Working Capital & Cash Conversion Cycle
- **Action title:** CCC widened +5.2 days as inventory cover expanded to 54.3 days
- **Visual:** CCC bridge (`FY24-25: 48.6d` → `TTM: 53.8d` = DSO `23.0d` + DIO `54.3d` − DPO `23.5d`)
- **TWC Snapshot (`Nov 2026`):** `BDT 73.68 cr` tied up; Closing cash `BDT 35.07 cr`.

### Slide 11 — Strategic Options & FY2027-28 Scenarios
- **Action title:** Working capital unlocks BDT 20.1 cr, but 50% pass-through still hurts EBIT
- **Visual:** 4-scenario matrix (`Base`, `Downside`, `Management Plan`, `Stress`)
- **Insight:** Management Plan (`+5%` infl, `50%` pass-thru, `+10d` inv, `+5d` DSO) releases **BDT 20.09 cr** cash (`+2.71 cr/yr` interest saved), yet leaves EBIT at `10.41 cr` (`1.70%`).

### Slide 12 — Six-Pillar Turnaround Strategy
- **Action title:** Targeted actions restore profit & cash without losing active outlets
- **Visual:** 6 crisp cards: (1) Beverage Debottlenecking, (2) Pack-Price Pass-Through, (3) Weak-Tier Credit Reform, (4) 10d Inventory / 5d DSO Sprint, (5) Wastage/Expiry Cut (-25%), (6) Pay-for-Growth Trade Rebates.

### Slide 13 — 12-Month FY2027-28 Implementation Roadmap
- **Action title:** Sequenced execution with clear owners and monthly KPI gates
- **Visual:** Q1–Q4 timeline with Owners (`Operations`, `Commercial`, `Sales/Credit`, `Finance`, `Plant`, `Trade Mktg`) and core KPIs (`Fill Rate >95%`, `GM%`, `DSO`, `DIO`, `OTIF`, `Active Outlets >=11,229`).

### Slide 14 — Risks, Limitations & Next Steps
- **Action title:** Honest caveats keep the strategy defensible under scrutiny
- **Bullets:** Simulated data disclosure | No dynamic price elasticity | VAT/SD excluded from AR/AP | Fixed-mix break-even | Verify Olympic WC days against audited annual reports before final corporate publication.
