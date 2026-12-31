# RückbauPuls — Financial Model, Unit Economics & 36-Month Projections

**Venture:** `RückbauPuls` · **Repository:** [`kvasir-inc/rueckbaupuls`](https://github.com/kvasir-inc/rueckbaupuls)  
**Author:** Finance Expert (Reconciled 5/5 Consensus Model) · **Date:** 2026-12-31  
**Currency:** Swiss Francs (`CHF`, excl. 8.1% Swiss MWST) · **Regulatory Status:** 100% B2B Information SaaS — Zero FINMA Exposure

---

## 1. Pricing & Packaging Architecture (Locked Guardrails)

Per Consensus Guardrail #5, **the monthly subscription floor is locked at `CHF 199+/mo` (`CHF 249/mo` list; `CHF 212/mo` on `-15%` annual prepay)** — deliberately positioned in the high-ROI compliance/capacity workflow tier and **never** competing in the CHF 19/mo generic permit-alert commodity tier.

| Tier | Monthly (`CHF`) | Annual Prepay (`-15%`, `CHF/yr`) | Target Buyer Segment | Included Scope & Seats | Customer Annual ROI Multiple |
|---|---:|---:|---|---|---:|
| **Prospektor** | **249** | **2,540** | Certified pollutant diagnosticians (`FACH`/`ASCA-VABS`), SIA env. offices | 1–3 cantons, weekly VVEA Art. 16 (`<1990` / `200 m³`) & `KbS` mandate pipeline, survey-fee band, white-label Pre-Check PDF dossiers, CRM/CSV export, free website widget, 2 seats | **4–10×** *(1 MFH survey = CHF 2.5k–3.5k)* |
| **Kette** | **490** | **4,998** | SUVA asbestos remediators, *Rückbau & Aushub* contractors, GCs | Up to 8 cantons, rolling 6–24-mo 3D demolition & excavation tonnage forecast (`P25–P75` tonnes/`m³`), Gazette→GWR stage alerts, webhooks, 5 seats | **5–50×** *(1 teardown/remediation = CHF 30k–500k)* |
| **Umlauf** | **790** | **8,058** | `NOGA 38` recyclers, RC-concrete/gravel plants, *Deponien* | All active Swiss cantons, truck-isochrone supply-vs-sink capacity planner, quarterly circular-benchmark reports, 15 seats | **4–12×** *(2,000 t gate-fee & RC margin = CHF 36k–90k)* |
| **Lifecycle API** | **1,490** *(+ `0.02`/ev)* | **15,198** | EVUs (`576`), FTTH telecoms, property insurers, proptechs | Nationwide `REGISPULSE` reconciled building-mutation REST/webhook stream (`EGID`↔`EGRID`↔`UID`, `50k` events/mo incl., `99.5%` SLA) | **2.5–5×** *(vs. CHF 45k–80k/yr internal ETL FTE)* |

**Blended ARPA Progression:**
- **Year 1:** `CHF 290 / mo` (`CHF 3,480 / yr` — early mix weighted 65% `Prospektor`, 25% `Kette`, 7% `Umlauf`, 3% `API`)
- **Year 2:** `CHF 340 / mo` (`CHF 4,080 / yr` — national rollout unlocks `Kette`, `Umlauf`, and early `API` anchors)
- **Year 3:** `CHF 380 / mo` (`CHF 4,560 / yr` — 45% `Prospektor`, 32% `Kette`, 16% `Umlauf`, 7% `API` + DE/FR add-on cantons/regions)

---

## 2. COGS Breakdown & Gross Margin (`~95%` at Scale)

Because **every underlying registry is statutory Open Government Data (`CHF 0` license fees)** and **all geometry/tonnage/statutory math runs in deterministic code (`0` LLM tokens in the calculation path)**, marginal COGS per customer is exceptionally low:

| COGS Component | Monthly Fleet Cost @ 150 Customers (`CHF`) | Per-Customer COGS @ P50 Scale (`CHF/mo`) | Notes |
|---|---:|---:|---|
| Swiss Cloud Compute, Managed PostgreSQL/PostGIS & DuckDB Workers | 750 | 5.00 | Infomaniak / GCP `europe-west6` Zürich |
| 3D Tile (`swissBUILDINGS3D`) & Historical Snapshot Object Storage / Egress | 600 | 4.00 | ~1.5 TB indexed tiles + immutable notice archive |
| Agentic AI Parsing & Schema-Healing (`~2,300` gazette notices/wk, `DE/FR/IT`) | 750 | 5.00 | Shared once across *all* subscribers (amortizes toward CHF 1.50 at 500 accts) |
| Provenance Tier-1 Support Agent & Digest Email/Webhook Delivery | 600 | 4.00 | Postmark/SES Swiss-compliant + LLM support triage |
| **Total Direct Software & Data COGS** | **2,700** | **18.00** | **Zero paid third-party data feeds** |
| **Payment Processing (`Stripe / TWINT / QR-Bill` blended ~1.6%)** | — | **~6.08** | Swiss QR-bill / annual bank transfer = `<0.3%`; cards/TWINT `1.5–2.9%` |
| **Blended Gross Margin (`@ CHF 380 ARPA`)** | — | **`CHF 355.92`** | **`93.7%` Fully Loaded (`95.3%` ex-PSP)** |

---

## 3. Cohort Retention, CAC & Unit Economics

### 3.1 Why Churn Is Structurally Low (Defeating the "Month-1 Churn" Trap)
During the wargame, four rival open-data SaaS ideas (`FeeGuard CH`, `ImportPilot`, `WohnPuls`, and `TarifAudit CH`) were killed because a customer could run one audit in Month 1 and cancel. `RückbauPuls` is immune to one-off churn for three reasons:
1. **Continuous Weekly Deal Origination:** Roughly `400–700` new Swiss demolition, replacement-build, and pre-1990 conversion permits are published **every single week**; cancelling tomorrow means forfeiting next Monday's territory mandates to competing bureaus.
2. **Rolling Plant Capacity Horizon:** Recycling yards and `Deponien` re-plan gate fees and crusher campaigns every quarter against rolling 6–24-month catchment inflows.
3. **Accumulated CRM & Webhook Lock-In:** Saved isochrones, watched corporate `Bauherr` `UID`s, embedded website widgets, and `DiagNow` / utility API webhooks lock into weekly operations.

| Segment | Assumed Monthly Logo Churn | Implied Annual Logo Retention | Net Revenue Retention (`NRR` incl. Canton/Tier Upsell) |
|---|---:|---:|---:|
| Seg 1: Pollutant Diagnosticians (`Prospektor`) | `1.8% / mo` | `80.4%` | `~96%` |
| Seg 2: Remediation & `Rückbau/Aushub` (`Kette`) | `2.2% / mo` | `76.6%` | `~95%` |
| Seg 3: `NOGA 38` Recyclers & `Deponien` (`Umlauf`) | `2.0% / mo` | `78.5%` | `~104%` |
| Seg 4: `REGISPULSE` Lifecycle API | `0.7% / mo` | `91.9%` | `~112%` |
| **Blended Portfolio** | **`2.0% / mo`** | **`78.5%`** | **`~101%`** |

### 3.2 `LTV : CAC` & Payback Math
- **Customer Lifetime Value (`LTV`):**
  $$\text{LTV} = \frac{\text{ARPA (CHF 380)} \times \text{Gross Margin (0.94)}}{\text{Monthly Churn (0.020)}} = \mathbf{CHF\ 17,860}$$
- **Customer Acquisition Cost (`CAC`):**
  - Channels: `2,102`-municipality programmatic SEO **Urban-Mining-Atlas**, free co-branded **VVEA-Gebäudecheck** agency widgets, `FAGES` / `ASCA-VABS` / `ARV` association webinars & trade-journal barometers, and 14-day territory preview trials.
  - Fully loaded `CAC` range: **`CHF 900 – 1,400`** (midpoint `CHF 1,150`).
- **`LTV : CAC` Ratio:** **`12.8× – 19.8×`** (midpoint **`15.5×`**; downside stress test at `3.0%/mo` churn & `CHF 1,500` CAC still clears **`7.9×`**).
- **CAC Payback Period:** **`3.2 – 4.3 months`** (or **`Day 1`** on the ~40% of B2B accounts choosing `-15%` annual QR-bill prepay!).

---

## 4. 36-Month Financial Projections (`P25 / P50 / P75`)

### 4.1 Operating Assumptions
- **Timeline:** Months 1–2 MVP build & 5-canton pilot (`ZH, BL, BS, AG, GE`); commercial self-serve launch Month 3; full 26-canton `DE/FR/IT` coverage Month 9; `FR BDNB` / `DE BW` expansion module Month 24.
- **Bootstrapped Capital Requirement:** **`<CHF 15,000` total out-of-pocket cash** prior to cashflow break-even (Swiss GmbH formation `CHF 20k` paid-in capital stays inside company working capital; infra + LLM + association sponsorships `<CHF 1,200/mo` in Y1).
- **Founder Compensation & Tax:** Model explicitly deducts a **`CHF 120,000/yr` Swiss founder salary** in Operating Expenses (`CHF 60k` cash draw in Y1 ramp, `CHF 120k` full salary in Y2–Y3) **before** computing EBIT and ~`18–20%` Swiss corporate income tax — so **Total Founder Pre-Tax Economic Take = `CHF 120k Salary + Post-Tax Net Profit`**.

### 4.2 Base-Case (`P50`) Annual P&L Statement (`CHF`)

| Line Item (`CHF`) | Year 1 | Year 2 | Year 3 |
|---|---:|---:|---:|
| **Exit Paying Accounts** | **60** | **170** | **320** |
| **Exit ARR (`CHF`)** | **208,800** | **693,600** | **1,459,200** |
| **Recognized Annual Revenue (`CHF`)** | **115,000** | **465,000** | **1,120,000** |
| Direct COGS (Cloud, PostGIS, AI Agents, PSP ~7%) | (12,500) | (34,000) | (74,000) |
| **Gross Profit** | **102,500** | **431,000** | **1,046,000** |
| **Gross Margin %** | **89.1%** | **92.7%** | **93.4%** |
| Marketing, Association Sponsorships & SEO/PR | (24,000) | (58,000) | (135,000) |
| Founder Base Salary (incl. Swiss social charges) | (60,000) | (120,000) | (120,000) |
| Legal, Fiduciary (*Treuhand*), Accounting & SaaS Tools | (18,000) | (25,000) | (32,000) |
| Part-Time Specialist / Data-Partnership Buffer | (5,000) | (25,000) | (55,000) |
| **Operating Profit (`EBIT`)** | **(4,500)** | **203,000** | **704,000** |
| Swiss Corporate Tax (~19% effective cantonal/federal) | 0 | (37,700) | (133,800) |
| **Post-Tax Net Company Profit** | **(4,500)** | **165,300** | **570,200** |
| **Total Founder Economic Benefit (Salary + Net Profit)** | **55,500** | **285,300** | **690,200** |

*(Note: On an **Exit Run-Rate (`ARR = CHF 1.25M–1.46M`)** basis at end of Year 3, annualized post-tax net profit runs **`CHF 650k–740k/yr`** on top of the `CHF 120k` founder salary, at **`≤4.0 hours/week`** steady-state founder ops.)*

### 4.3 Scenario Matrix (`P25` Downside · `P50` Base · `P75` Upside w/ DACH/FR)

| Scenario | Y1 Exit Accts / ARR | Y2 Exit Accts / ARR | Y3 Exit Accts / ARR | Y3 Run-Rate Post-Tax Net Profit *(after CHF 120k salary)* | Steady-State Ops |
|---|---|---|---:|---:|---:|
| **`P25` (CH-Only Conservative, `2.6%` Churn)** | `35` / `CHF 100k` | `90` / `CHF 300k` | `160` / `CHF 550k` | **`+CHF 165,000 / yr`** | `~3.5 hrs/wk` |
| **`P50` (CH National + Early API)** | `60` / `CHF 209k` | `170` / `CHF 694k` | `320` / `CHF 1.25M–1.46M` | **`+CHF 650,000 / yr`** | `~3.9 hrs/wk` |
| **`P75` (Strong API + `FR BDNB` / `DE BW` Y3)** | `100` / `CHF 360k` | `300` / `CHF 1.15M` | `550` / `CHF 2.30M` | **`+CHF 1,350,000 / yr`** | `~4.8 hrs/wk` |

---

## 5. Locked Financial Governance & Tripwires

1. **Price-Floor Discipline:** Never discount `Prospektor` below `CHF 199/mo` effective (`CHF 2,388/yr` prepay); never introduce pay-per-lead consumer monetization.
2. **Churn Circuit-Breaker:** If trailing 90-day logo churn exceeds `2.5%/mo`, automatically shift self-serve checkout default to **Annual QR-Bill / Card Prepay (`-15%`)** and add quarterly territory benchmark PDFs to `Prospektor`.
3. **Revenue Concentration Cap:** No single `Lifecycle API` enterprise customer may exceed `10%` of total ARR by Year 3, and total `API` tier revenue is capped at `≤40%` of ARR so `RückbauPuls` never degenerates into bespoke enterprise consulting.
