# RückbauPuls — *Every pre-1990 Swiss renovation or teardown triggers a legal mandate. We compute it from Open Data before the excavators roll.*

> **Statutory building end-of-life, VVEA Art. 16 pollutant-triage, and 3D circular material-tonnage intelligence SaaS — powered 100% by Swiss & European Open Government Data (`opendata.swiss`, `BFS MADD GWR`, `swisstopo swissBUILDINGS3D 3.0`, `Amtsblattportal`, `KbS Altlasten`, `ZEFIX/SHAB`, and `KAR-Modell`).**

`kvasir-inc/rueckbaupuls` · **5/5 Unanimous Kvasir Open-Data Wargame Winner (`111.2 / 140.0`)** · 🇨🇭 Swiss-Hosted (`revDSG`) · Quadrilingual (`DE / FR / IT / EN`) · Deterministic Statutory & 3D Core + 7 Autonomous AI Agents (`≤4 hrs/wk` Founder Ops)

---

## 1. Executive Summary: Why `RückbauPuls` Exists

In Switzerland, **approximately 60% of the ~1.8 million residential and commercial buildings were built before 1990** (prior to the Swiss asbestos ban of 1 March 1990). Under **Article 16 of the Federal Waste Ordinance (`VVEA`, SR 814.600)** and the **BAFU Enforcement Aid (*Vollzugshilfe Bauabfälle*)**, **every demolition, conversion, or major renovation** of a pre-1990 building — or any project generating `>200 m³` of construction waste (`>100 m³` in Basel-Stadt) — legally requires:
1. A **mandatory pre-work pollutant investigation (`Schadstoffermittlung`)** for asbestos, PCB, PAH, and lead by a qualified specialist (`FACH` / `ASCA-VABS` / `FAGES`), and
2. A **formal waste & circular-disposal concept (`Entsorgungskonzept`)** submitted inside the building-permit procedure, followed by **SUVA-recognized remediation** and **segregated mineral/material recovery** (~15–17 million tonnes of Swiss construction & excavation waste per year).

Yet today, the **~2,550 core regulated Swiss firms** executing this law (**227 FACH diagnostic bureaus, 262 SUVA-recognized remediation firms, 865 NOGA-38 recyclers/landfills, and ~1,200+ specialist demolition/excavation contractors**) hunt for mandates and plan plant capacity **blindly**:
- Official gazettes (`Amtsblätter`) publish raw text notices **without construction year (`Baujahr`), without building volume (`m³`), and without contaminated-site (`KbS`) status**.
- Generic permit-alert tools (`Baublatt`, `Olmero`, `Kranli`) resell raw permit text to general trades at CHF 19–49/mo, computing **zero VVEA triggers, zero 3D material tonnages, and zero GWR completion reconciliation**.
- Cantonal material-flow studies (`KAR-Modell`) publish static canton-wide PDFs every two years — **useless for weekly mandate acquisition or 6–24-month plant catchment planning**.
- Field-inspection apps (`DiagNow`, `PolluScan`, `Polludoc`) digitize the lab report *after* an order is won — **none generates inbound pipeline**.

**`RückbauPuls` bridges six public open-data registries into a single deterministic, continuously updated SaaS platform and webhook API** — delivering weekly VVEA-qualified project pipelines in `<90 seconds` of self-serve setup and 6–24-month regional material-tonnage forecasts (`P25–P75` bands).

---

## 2. Four Value Pillars Built on Verified Open Data

| Pillar | Open-Data Synthesis | Customer Outcome & Moat |
|---|---|---|
| **1. Statutory VVEA Pre-1990 & `KbS` Mandate Pipeline** | Joins daily `amtsblattportal.ch` & cantonal `Baugesuche` OGD (`Abbruch`, `Ersatzneubau`, `Umbau`, `Kernsanierung`) ↔ `BFS MADD GWR` (`GBAUJ < 1990` / `GBAUP`) ↔ Cantonal `KbS Altlasten` WFS ↔ `ZEFIX UID` corporate entities. | Instant weekly territory digest + white-label **VVEA Pre-Check PDF Dossier** for pollutant diagnosticians (`CHF 1.7k–8k`/survey) and SUVA remediators (`CHF 30k–500k`/job). **1 won mandate pays 1–20 years of SaaS.** |
| **2. Deterministic 3D Material & Excavation Tonnage Engine** | Intersects `swisstopo swissBUILDINGS3D 3.0` envelope geometry (`m³`) × `GWR` era/category (`GBAUP × GKAT`) × `KAR-Modell` (14 cantons + BAFU) calibrated material-intensity priors. | Rolling **6–24-month regional material forecast** (`Betonabbruch`, `Mischabbruch`, brick, timber, reclaimed asphalt, `Aushub` in `P25–P75` tonnes/`m³`) for `NOGA 38` recyclers, gravel/concrete plants, and landfills. |
| **3. Gazette-to-GWR Outcome Reconciler ("Promised vs. Demolished")** | Tracks projects from gazette filing (*Signal*) → `Auflagefrist` countdown → approval → daily/hourly `GWR GSTAT` mutation ground truth (*Confirmed*). | Eliminates ghost projects and register-deletion lag; builds a **proprietary longitudinal end-of-life archive** that government portals overwrite every day and raw LLMs cannot query. |
| **4. `REGISPULSE` Lifecycle Webhook API** | Exposes clean, entity-resolved (`EGID`↔`EGRID`↔`UID`) nationwide building-lifecycle events (new builds, conversions, demolitions) via REST/webhooks (`99.5%` SLA). | High-margin (`~98% GM`), low-churn (`~0.7%/mo`) embedded data rail for Swiss grid operators (`576 EVUs`), FTTH telecoms, insurers, and proptech platforms. |

---

## 3. System, Business & Data Schemas

*(Target renderer: GitHub Markdown using the conservative **Mermaid v12.3.0 baseline** checked 2026-12-22; preview on GitHub to confirm rendering.)*

### 3.1 High-Level Logical & Agentic Architecture

<!-- GitHub Mermaid target: v12.3.0 (checked 2026-12-22; baseline) -->
```mermaid
flowchart TB
    subgraph OpenData["Swiss Open Government Data Sources (100% Commercial Reuse Verified)"]
        Gazette["Amtsblattportal API & Cantonal Baugesuche OGD (#terms_open)"]
        GWR["BFS MADD Daily GWR & Hourly kGWR (#terms_by / VGWR Art. 16)"]
        Swisstopo["swisstopo swissBUILDINGS3D 3.0 STAC (#terms_by)"]
        KbS["Cantonal KbS Altlasten & OEREB WFS (#terms_open / #terms_by)"]
        Zefix["ZEFIX PublicREST & SHAB Open API (#terms_open / #terms_by)"]
        KAR["14-Canton + BAFU KAR-Modell & BFS Waste Priors (Public Calibration)"]
    end

    subgraph AgentShell["7 Autonomous Background AI Agents (<=4 hrs/wk Founder Toil)"]
        Watchdog["1. Freshness & Drift Watchdog"]
        SchemaHeal["2. 26-Canton Gazette Parser & Schema Healer (>=90% F1 Gate)"]
        EntityAgent["3. Corporate UID Resolver & Private-Name Scrubber"]
        CalibAgent["4. KAR Tonnage Calibration & Outlier QA Agent"]
        L10nSupport["5-7. DE/FR/IT/EN L10n, SEO Atlas & Provenance Support Agents"]
    end

    subgraph DetCore["100% Deterministic Core (Zero LLM in Statutory or Volume Math)"]
        GeoJoin["Spatial & Registry Join Engine (Address -> EGRID -> EGID -> UID)"]
        VVEARules["Statutory VVEA Art. 16 Rule Engine (GBAUJ < 1990 & Cantonal m3 Thresholds)"]
        VolEngine["3D Envelope & Material Tonnage Matrix (P25-P75 Tonnes by Fraction)"]
        Reconciler["Bitemporal Gazette-to-GWR Outcome Reconciler (Signal vs Confirmed)"]
        AttrLint["Hard Attribution & Legal Disclaimer Export Lint"]
    end

    subgraph Surfaces["Self-Serve SaaS & Embedded API Surfaces (Swiss revDSG Hosted)"]
        PLG["Free VVEA-Triage Widget & 2,102-Commune Urban-Mining Atlas"]
        SaaS["Web Workspace: Weekly Territory Digest, Forecast & Branded PDF Dossier"]
        WebhookAPI["REGISPULSE Lifecycle Webhook & CRM Push (DiagNow / HubSpot / REST)"]
    end

    Gazette --> Watchdog
    GWR --> Watchdog
    Swisstopo --> GeoJoin
    KbS --> GeoJoin
    Zefix --> EntityAgent
    KAR --> CalibAgent

    Watchdog --> SchemaHeal
    SchemaHeal --> GeoJoin
    EntityAgent --> GeoJoin
    GeoJoin --> VVEARules
    GeoJoin --> VolEngine
    CalibAgent -.->|"Validated Priors"| VolEngine
    VVEARules --> Reconciler
    VolEngine --> Reconciler
    Reconciler --> AttrLint
    L10nSupport -.->|"Quadrilingual Copy & Support"| SaaS
    AttrLint --> PLG
    AttrLint --> SaaS
    AttrLint --> WebhookAPI
```

### 3.2 End-to-End Customer & Revenue Process

<!-- GitHub Mermaid target: v12.3.0 (checked 2026-12-22; baseline) -->
```mermaid
flowchart LR
    subgraph Acq["1. Zero-Sales PLG Acquisition"]
        SEO(["2,102 Commune Urban-Mining Pages & Embeddable VVEA Widget"]) --> FreeCheck["Instant Free EGID VVEA Pre-1990 & Tonnage Band Check"]
        FreeCheck -->|"90-Second Setup: Territory + Trade"| Trial["Self-Serve Checkout (Stripe / TWINT / QR-Bill)"]
    end

    subgraph Pipe["2. Weekly Statutory Pipeline"]
        Trial --> Sub["Active Tier: CHF 249 / 490 / 790 / 1,490 per mo"]
        Sub --> Digest["Monday 06:30 DE/FR/IT/EN VVEA Mandate & KbS Digest"]
        Digest --> Dossier["1-Click White-Label VVEA Pre-Check PDF Dossier"]
        Digest --> Forecast["Rolling 6-24 Month Catchment Material Forecast (t / m3)"]
    end

    subgraph Win["3. Customer ROI & Compounding Retention"]
        Dossier -->|"Diagnostician / Sanierer Outreach"| Mandate["Won Survey (CHF 1.7k-8k) or Teardown (CHF 30k-500k)"]
        Forecast -->|"Recycler / Deponie Planning"| CapPlan["Optimized Secondary-Aggregate Intake & Sink Quota"]
        Mandate -->|"5x-80x Annual Subscription Payback"| Retain(["Continuous Statutory Renewal & Longitudinal Archive Lock-In"])
        CapPlan --> Retain
    end

    Retain -.->|"Weekly New Permits & GWR Diffs"| Digest
```

### 3.3 Core Cross-Registry Entity-Relationship Schema

<!-- GitHub Mermaid target: v12.3.0 (checked 2026-12-22; baseline) -->
```mermaid
erDiagram
    PARCEL ||--o{ BUILDING : "contains"
    PARCEL ||--o{ KBS_RECORD : "has_contamination_flag"
    BUILDING ||--o{ GWR_MUTATION_EVENT : "emits_daily_diff"
    BUILDING ||--o{ DECONSTRUCTION_PROJECT : "targeted_by"
    CORPORATE_ENTITY ||--o{ DECONSTRUCTION_PROJECT : "acts_as_owner_or_planner"
    DECONSTRUCTION_PROJECT ||--|{ MATERIAL_FORECAST_BAND : "yields_tonnage"
    DECONSTRUCTION_PROJECT }o--|| GAZETTE_NOTICE : "originates_from"

    PARCEL {
        string egrid PK
        int bfs_municipality_nr
        string canton_code
        string zone_code
    }
    BUILDING {
        string egid PK
        string egrid FK
        int gbauj_construction_year
        string gbaup_period_code
        float envelope_m3_3d
        string gstat_current_status
        boolean vvea_pre1990_flag
    }
    KBS_RECORD {
        string kbs_id PK
        string egrid FK
        string status_code
        string license_attribution
    }
    GAZETTE_NOTICE {
        string publication_id PK
        date publication_date
        date objection_deadline
        string work_category
        string source_url
    }
    CORPORATE_ENTITY {
        string uid_che PK
        string legal_name
        string noga_code
        string domicile_canton
    }
    DECONSTRUCTION_PROJECT {
        string project_id PK
        string egid FK
        string uid_che FK
        string publication_id FK
        string confidence_stage
        string vvea_threshold_rule
    }
    MATERIAL_FORECAST_BAND {
        string band_id PK
        string project_id FK
        string material_fraction
        float tonnes_p25
        float tonnes_p50
        float tonnes_p75
    }
    GWR_MUTATION_EVENT {
        string event_id PK
        string egid FK
        date snapshot_date
        string old_gstat
        string new_gstat
    }
```

---

## 4. Pricing, Unit Economics & 36-Month Trajectory

| Tier | Price (`CHF/mo`) | Target Persona | Key Capabilities |
|---|---:|---|---|
| **Prospektor** | **CHF 249** | Pollutant diagnosticians (`FACH`/`ASCA-VABS`), env. engineers | 1–3 cantons, weekly VVEA pre-1990 & `KbS` mandate pipeline, survey-fee band, white-label PDF dossiers, CRM/CSV push (`DiagNow`/HubSpot), 2 seats |
| **Kette** | **CHF 490** | SUVA remediators, *Rückbau & Aushub* contractors, GCs | Up to 8 cantons, rolling 6–24-month demolition & excavation tonnage forecast (`P25–P75` tonnes/`m³`), Gazette→GWR stage alerts, webhooks, 5 seats |
| **Umlauf** | **CHF 790** | `NOGA 38` recyclers, gravel/concrete plants, *Deponien* | Full Switzerland (all cleared cantons), plant catchment supply-vs-sink capacity planner, quarterly circular-benchmark reports, 15 seats |
| **Lifecycle API** | **CHF 1,490** *(+ usage)* | EVUs (`576`), FTTH telecoms, insurers, proptechs | Nationwide `REGISPULSE` reconciled building-mutation REST/webhook feed (`EGID`↔`EGRID`↔`UID`, `99.5%` SLA) |

- **Unit Economics:** `~CHF 18/mo` COGS per customer (`CHF 0` paid data licenses) → **~95% Gross Margin** · `~2.0%/mo` blended churn · **LTV `~CHF 18,000`** · **CAC `CHF 900–1,400`** → **`LTV:CAC 13–20×`**.
- **Market Size:** Core high-propensity Swiss SAM **`CHF 11–14M/yr`**; Expanded Swiss SAM **`CHF 23–33M/yr`** (SaaS + Lifecycle API); Verified DACH + France regulatory expansion SAM **`CHF 23–39M/yr`** (`DE GefStoffV §5a/§25 + ErsatzbaustoffV`, `FR Diagnostic PEMD` on open `BDNB`, `AT ONR 192130`) → **Combined Group SAM `CHF 46–64M/yr`**.
- **Year-3 P50 Base Case:** **320 paying accounts · `CHF 1.25M ARR` · `~CHF 650k` post-tax net profit** (plus `CHF 120k` founder salary) at **`≤4 hours/week`** steady-state founder oversight (`P25: CHF 550k ARR` · `P75: CHF 2.30M ARR`).

---

## 5. Repository Dossier Index

| Document | Contents |
|---|---|
| [`BUSINESS_PLAN.md`](BUSINESS_PLAN.md) | Complete sourced business plan: customer pain, statutory VVEA/DACH tailwinds, product roadmap, GTM, operations, legal/privacy boundaries, and measurable stage/kill gates |
| [`VALUE_PROPOSITION.md`](VALUE_PROPOSITION.md) | Persona-by-persona Value Proposition Canvas, quantified CHF ROI math, `<90s` before/after workflow, PLG hooks, and anti-incumbent / anti-DIY moat analysis |
| [`MARKET_POTENTIAL.md`](MARKET_POTENTIAL.md) | Bottom-up BFS STATENT / FACH / ASCA-VABS / SUVA / ElCom TAM/SAM/SOM with formulas, live competitor teardown matrix, programmatic SEO engine, and DE/FR/AT expansion |
| [`TECHNICAL_ARCHITECTURE.md`](TECHNICAL_ARCHITECTURE.md) | Deterministic calculation core vs. 7 autonomous AI agents, 26-canton schema-healing architecture, `<4 hrs/wk` founder ops SOPs, security/`revDSG`, and 6–8 week MVP plan |
| [`OPEN_DATA_CATALOG_AND_PIPELINE.md`](OPEN_DATA_CATALOG_AND_PIPELINE.md) | Complete verified `opendata.swiss` / `MADD` / `swisstopo` / `Amtsblattportal` / `KbS` / `ZEFIX` / `KAR-Modell` dataset registry, `#terms_open`/`#terms_by` rights, and canton launch gates |
| [`FINANCIAL_MODEL.md`](FINANCIAL_MODEL.md) | 4-tier pricing, COGS & ~95% gross margin math, cohort churn & LTV:CAC, 36-month P25/P50/P75 P&L, sensitivity table, and financial tripwires |
| [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) | Full 3-round 5-specialist adversarial wargame record: all 15 R1 proposals, all 14 empirical kills with live competitor prices, R2 & R3 scorecards, and 8 binding guardrails |

*(See [`WARGAMING_CONSENSUS.md`](WARGAMING_CONSENSUS.md) for the complete 3-round multi-agent deliberation trail, all 15 Round-1 proposals, the 14 empirical competitor/API kills, and the 8 locked consensus guardrails.)*
