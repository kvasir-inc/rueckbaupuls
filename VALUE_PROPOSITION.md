# RückbauPuls — Value Proposition & Customer ROI Dossier

**Venture:** `RückbauPuls` · **Repository:** [`kvasir-inc/rueckbaupuls`](https://github.com/kvasir-inc/rueckbaupuls)  
**Positioning Statement:** *For Swiss pollutant diagnosticians, SUVA remediation & deconstruction contractors, and circular-material recyclers who lose high-margin mandates and plan capacity blind across fragmented portals, `RückbauPuls` is the statutory building end-of-life intelligence SaaS that automatically joins daily permit gazettes, `BFS GWR` pre-1990 construction records, `swisstopo 3D` building volumes, and `KbS` contamination layers into ready-to-bid VVEA pipelines and 6–24-month material-tonnage forecasts — paying back a full year's subscription on a single won project.*

---

## 1. The Core Insight: Turning Free Static Portals into Statutory Deal Velocity

Why do B2B customers gladly pay **CHF 2,988 to CHF 17,880/year** for a SaaS built entirely on free Open Government Data?

Because **raw open data is stored by administrative silo, whereas B2B revenue happens at the cross-registry intersection**:
- `Amtsblattportal` knows *"Parcel 4182 in Dietikon filed a conversion permit today"* — **it does NOT know the building was erected in 1971, measures `4,800 m³`, sits on a `KbS` industrial parcel, or requires a mandatory VVEA Art. 16 PCB/asbestos survey**.
- `BFS MADD GWR` knows *"EGID 1409283 was built in 1971"* — **it does NOT know an `Ersatzneubau` permit was published this morning with a 20-day window**.
- `swisstopo swissBUILDINGS3D 3.0` knows the exact 3D polyhedral roof and wall volume — **it has zero link to waste fractions, gazettes, or corporate owners**.
- `KAR-Modell` knows the 2-year-old macro concrete/excavation ratio of Canton Zürich — **it has zero building-level resolution**.

Today, bridging those five silos for just **30 notices per week** takes a senior engineer or sales estimator **5–8 hours of manual clicking across 6 portals** (`CHF 750–1,200/week` of billable specialist time = **`CHF 36,000–55,000/year` of wasted labor**). `RückbauPuls` delivers the joined, source-cited answer every Monday at `06:30` for **`CHF 249–790/month`**.

---

## 2. Value Proposition Canvas Across Four Regulated Buyer Personas

### Persona 1: Certified Pollutant Diagnostician (`Bauschadstoffdiagnostiker` — `FACH / ASCA-VABS / FAGES`)
- **Universe:** `227` FACH-listed bureaus / `306` specialists; `237` ASCA-VABS member firms (`~350–600` total Swiss offices incl. SIA environmental practices).
- **Jobs-to-be-Done:** Win pre-work `Schadstoffermittlung` & `Entsorgungskonzept` mandates (`VVEA Art. 16`) from architects, institutional owners, and GUs *before* a rival bureau is called.
- **Pains Today:**
  - Relying on word-of-mouth or manually skimming `Amtsblätter` and pasting addresses into cantonal GIS viewers to check `Baujahr`.
  - Wasting outreach on post-1995 buildings where no VVEA pollutant duty applies.
  - Field software (`DiagNow`, `PolluScan`, `Polludoc`) only helps *after* the mandate is signed.
- **`RückbauPuls` Gain Creators (`Prospektor` — `CHF 249/mo`):**
  - Pre-filtered weekly territory feed of **100% VVEA-relevant projects** (`GBAUJ < 1990` and/or `≥200 m³` [`≥100 m³` BS] estimated waste + `KbS` soil flag).
  - Corporate `Bauherr` & architect `Projektverfasser` resolved via `ZEFIX UID`.
  - **1-Click Branded "VVEA Pre-Check Dossier" PDF** ready to email to the architect (*"Your filed conversion at [Address] involves a 1966 building [`~3,200 m³`]; here is the statutory Art. 16 VVEA scope summary and our fixed-price inspection slot"*).
  - Free embeddable **"VVEA-Gebäudecheck" website widget** capturing inbound property-owner leads directly on the bureau's own website.
- **Quantified ROI:** Verified Swiss survey fees run **`CHF 1,700–2,350` (EFH)**, **`CHF 2,550–3,500` (6-unit MFH)**, and **`CHF 3,500–8,000+` (commercial / large MFH)** (`Rentera`, `Pollutech`, `Grundheim` 2026 fee tables). **Winning just 1 MFH survey per year (`~CHF 3,200`) pays `107%` of the annual `Prospektor` subscription (`CHF 2,988/yr`)**; 1 won survey per quarter delivers **`4–10×` net ROI** plus saved estimator hours.

---

### Persona 2: SUVA-Recognized Asbestos Remediator & Demolition/Excavation Contractor (`Schadstoffsanierer / Rückbau / Aushub`)
- **Universe:** `262` SUVA-recognized asbestos remediation establishments (`~205` principal firms) + `~1,300–1,500` demolition (`NOGA 43.11`) and `~3,500+` active excavation (`NOGA 43.12`) contractors.
- **Jobs-to-be-Done:** Fill crew and heavy-machinery schedules 3–12 months out; bid accurately on teardowns and contaminated excavation (`KbS`) jobs before general tender saturation.
- **Pains Today:**
  - Hearing about teardowns too late (after the GU has already locked its preferred sub-contractor).
  - Generic permit alerts (`Kranli` CHF 19/mo, `Baublatt`) flood the inbox with carports, heat pumps, and balcony glazing while giving **zero `m³` teardown volume or asbestos-era (`<1990`) signal**.
- **`RückbauPuls` Gain Creators (`Kette` — `CHF 490/mo`):**
  - High-precision filter: *Only* `Abbruch` / `Ersatzneubau` / `Kernsanierung` above user-defined `m³` thresholds (e.g., `>1,500 m³`), split by **pollutant-era profile** (`1950–1979` peak spray/weakly-bound asbestos & PCB sealants vs. `1980–1990` tile adhesives/fibre-cement) and **`KbS` excavation status**.
  - **Gazette-to-GWR Stage Tracking:** Alerts when a watched permit transitions from *Filed* → *Approved* → *Pre-Construction*, timing subcontractor outreach to the exact procurement week.
- **Quantified ROI:** Average remediation or deconstruction contract = **`CHF 30,000–500,000`** (`~10–18%` contribution margin = `CHF 3,000–75,000` gross profit). **One additional mid-sized contract won per year pays `5–12×` the `CHF 5,880/yr` `Kette` subscription.**

---

### Persona 3: Construction-Waste Recycler, Gravel/Concrete Plant & Landfill Operator (`NOGA 38 / ARV / Deponie`)
- **Universe:** `865` `NOGA 38` enterprises (`13,163 FTE`) + `~150` `ARV` recycling plants + `345` landfills (`161` Type-A/B excavation & inert-material `Deponien`).
- **Jobs-to-be-Done:** Balance regional crusher utilization, RC-concrete aggregate inventory (~25% of Swiss aggregate demand), and scarce Type-A/B/C/D/E landfill sink quotas 6–24 months ahead within a **15–35 km truck haulage radius** (transport dominates mineral economics beyond 30 km).
- **Pains Today:**
  - Zero forward visibility into regional demolition waves or major excavation (`Aushub`) projects; plants swing between stockpile overflow and RC-granulate shortages.
  - Official `KAR-Modell` reports arrive every two years at whole-canton granularity — useless for pricing gate fees (`Annahmegebühren`) in Q3 next year.
- **`RückbauPuls` Gain Creators (`Umlauf` — `CHF 790/mo`):**
  - **Isochrone Catchment Forecast (`6 / 12 / 24 months`):** Expected `P25–P75` tonnes of `Betonabbruch`, `Mischabbruch`, asphalt, timber, and `Aushub` originating inside a `20-minute` truck drive of the plant.
  - Project-by-project origin ledger (`EGID`, `m³` envelope, corporate `Bauherr` / `GU` `UID`) so plant sales managers lock gate-fee intake contracts months before teardown starts.
- **Quantified ROI:** Capturing or repricing just **`2,000 tonnes` of mineral/excavation gate fees (`CHF 18–45/t`) + RC-aggregate sales** generates **`CHF 36,000–90,000` in incremental plant margin** against a **`CHF 9,480/yr`** subscription (**`4–9×` annual payback**).

---

### Persona 4: Grid Operators (`EVUs`), FTTH Telecoms, Insurers & Proptechs (`Lifecycle API`)
- **Universe:** `576` electricity distribution grid operators (`ElCom`), regional gas/water/district-heat utilities, FTTH fiber operators, property insurers, and proptechs.
- **Jobs-to-be-Done:** Keep master address/building databases synchronized with real-world demolitions, meter disconnections, new house connections (`Hausanschlüsse`), and insured-object changes without maintaining 26-canton `GWR` + gazette ETL pipelines.
- **`RückbauPuls` Gain Creators (`Lifecycle API` — `CHF 1,490/mo`):**
  - Clean JSON webhook/REST stream of verified building lifecycle mutations (`EGID`↔`EGRID`↔`UID` pre-resolved, reconciled between gazette forward notices and daily `MADD GWR` state transitions, `99.5%` SLA).
- **Quantified ROI:** Replaces **2–3 months of internal data-engineering build + ongoing 26-canton maintenance (`CHF 45,000–80,000/yr` internal FTE cost)** for **`CHF 17,880/yr`**.

---

## 3. Before vs. After Customer Workflow (`<90 Seconds` Time-to-Value)

| Step | Today (Manual Multi-Portal Grind — `5–8 hrs/wk`) | With `RückbauPuls` (`<90s` Setup, `10 min/wk` Review) |
|---|---|---|
| **1. Discovery** | Skim 3–6 cantonal `Amtsblätter` & municipal PDF bulletins every week; copy-paste addresses into Excel. | Automated daily ingestion of `amtsblattportal.ch` + cantonal OGD `Baugesuche` + `GWR` mutations across selected territory. |
| **2. Statutory VVEA Check** | Look up each address manually on `map.geo.admin.ch` or cantonal GIS to find `EGID` and check if `Baujahr < 1990` (~70% wasted lookups on newer/minor builds). | **100% deterministic `GBAUJ < 1990` & cantonal `m³` threshold match** pre-applied; irrelevant projects filtered out automatically. |
| **3. Volume & Soil Triage** | Eyeball Google Maps / Street View to guess building size; open separate cantonal `KbS` GIS viewer to check parcel contamination. | Exact `swissBUILDINGS3D 3.0` envelope (`m³`), `KAR`-calibrated `P25–P75` waste-fraction tonnages, and `KbS` parcel status displayed on one card. |
| **4. Decision-Maker Lookup** | Search `zefix.ch` manually to see if the `Bauherr` or planner is a recurring institutional client. | Corporate `Bauherr` & `Projektverfasser` pre-linked to `ZEFIX UID` with full portfolio history across prior projects. |
| **5. Client Outreach** | Draft bespoke email/quote from scratch without objective statutory exhibits. | **1-Click White-Label VVEA Pre-Check PDF Dossier** (with legal citations & official source stamps) + instant push to `DiagNow` / CRM. |

---

## 4. Why "Good Enough" Alternatives Fail

| Alternative | Why Target Buyers Reject It for This Workflow |
|---|---|
| **Free Portals (`geo.admin.ch`, `Amtsblattportal`, `KbS` GIS)** | Static single-parcel lookup only; zero cross-registry join, zero weekly territory diff, zero `m³`/tonnage calculation, overwrites history daily. |
| **Generic Permit Alerts (`Kranli` CHF 19, `Baublatt`, `Olmero`)** | Built for general trades (painters, roofers, windows); no `GBAUJ < 1990` VVEA statutory filter, no `swissBUILDINGS3D` volume/tonnage engine, no `KbS` contamination join, no GWR completion ground-truth reconciliation. |
| **Raw `MADD` GWR DIY Scripts (`swiss-housing-mcp`)** | Diffs `GWR` snapshots in isolation — misses the 6–18-month forward gazette notice window, lacks 26-canton unstructured gazette text parsing, lacks `swissBUILDINGS3D` polyhedral volume extraction, and lacks `KAR` material calibration. |
| **Field Diagnostic Apps (`DiagNow`, `PolluScan`, `Polludoc`)** | Pure post-mandate inspection & lab-reporting tools; generate **zero inbound pipeline**. `RückbauPuls` feeds orders *into* `DiagNow`/`PolluScan`. |
| **Cantonal `KAR-Modell` PDF Reports** | Published every 2 years as macro cantonal policy studies — zero parcel/building resolution, zero commercial alerting. Used by `RückbauPuls` as a free calibration benchmark. |
| **Material Passports (`Madaster` CHF 4.2k–9.2k/yr)** | Owner-side BIM/IFC uploads for individual buildings ("Madaster does not calculate quantities itself"); zero market-wide end-of-life radar. |
