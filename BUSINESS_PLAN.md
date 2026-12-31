# RückbauPuls — Sourced Business Plan

**Venture:** `RückbauPuls` (FR: *DéconstructionRadar* · IT: *DemolizionePuls*)  
**Repository:** [`kvasir-inc/rueckbaupuls`](https://github.com/kvasir-inc/rueckbaupuls)  
**Date:** 2026-12-31 · **Status:** 5/5 Unanimous Wargame Winner (`111.2 / 140.0`) — Pre-Build Stage Gate Ready  
**Founder & Operating Profile:** 1 Swiss-based developer backed by a 7-agent autonomous AI team (`≤4 hrs/wk` steady-state founder ops)

---

## 1. Executive Summary

`RückbauPuls` is a B2B SaaS platform and building-lifecycle webhook API that transforms six fragmented Swiss Open Government Data streams (`Amtsblattportal` & cantonal `Baugesuche`, `BFS MADD GWR` daily building register dumps, `swisstopo swissBUILDINGS3D 3.0` 3D geometry, cantonal `Kataster der belasteten Standorte [KbS]` & `ÖREB`, `ZEFIX/SHAB` corporate registries, and the 14-canton + BAFU `KAR-Modell` calibration corpus) into **statutory end-of-life mandate intelligence and 6–24-month circular material-tonnage forecasts**.

Unlike generic permit-alert tools (`Baublatt`, `Olmero`, `Kranli`) that forward raw gazette notices, or post-order field documentation tools (`DiagNow`, `PolluScan`, `Polludoc`, `Madaster`) that only start *after* a contract is won, `RückbauPuls` computes **legally mandated VVEA Art. 16 pre-1990 pollutant-survey triggers, deterministic 3D demolition/excavation tonnages (`P25–P75` bands), contaminated-parcel flags, and longitudinal Gazette-to-GWR completion status** across Switzerland's four language regions (`DE / FR / IT / EN`).

- **Beachhead Market (Switzerland):** ~2,550 core regulated specialist firms (`CHF 9.1–14.0M/yr` high-propensity core SAM, midpoint `CHF 11.5M/yr`) within an expanded `CHF 23–33M/yr` Swiss B2B SaaS + Lifecycle API market.
- **Pan-European Expansion (`DE / FR / AT`):** Direct statutory replication under Germany's `GefStoffV §5a/§25(9)` + `ErsatzbaustoffV`, France's mandatory `Diagnostic PEMD` (on open `BDNB`), and Austria's `ONR 192130` (`CHF 46–64M/yr` combined group SAM).
- **Financial Profile:** 4 self-serve tiers (`CHF 249 / 490 / 790 / 1,490 per month`), **~95% gross margin** (`CHF 0` third-party data licensing cost), `LTV:CAC 13–20×`, targeting **Year-3 P50 `CHF 1.25M ARR` and `~CHF 650k` post-tax net profit** (`P25: CHF 550k ARR` · `P75: CHF 2.30M ARR`).

---

## 2. Customer Problem & Statutory "Why-Now"

### 2.1 The Legal Engine: Swiss VVEA Art. 16 (`SR 814.600`)
*[Evidence — Fedlex SR 814.600 & BAFU Vollzugshilfe Bauabfälle 2023/2026]*:
1. Under **Article 16 VVEA**, project owners (*Bauherrschaft*) applying for a building or demolition permit must disclose the type, quality, and quantity of expected waste and submit a **disposal concept (`Entsorgungskonzept`)** whenever:
   - Hazardous building pollutants (asbestos, PCB, PAH, lead) are to be expected — which BAFU and cantonal authorities define **deterministically as any building constructed before 1990** (*NE: 1994*), OR
   - More than **`200 m³` of construction waste** is expected (*Basel-Stadt stricter threshold: `100 m³`*).
2. Over **60% of Switzerland's ~1.8 million buildings predate 1990**, generating `15–17 million tonnes` of construction and excavation waste annually (BAFU / `KAR-Modell` 2024 report published Feb 2026).
3. Every qualifying renovation, conversion (*Umbau / Kernsanierung*), replacement build (*Ersatzneubau*), or demolition (*Abbruch*) therefore creates **three sequential, legally mandated B2B contracts**:
   - **Contract 1 — Pollutant Survey (`Bauschadstoffermittlung`):** Executed by a `FACH` / `ASCA-VABS` / `FAGES` specialist (`CHF 1,700–8,000+` per building; verified across 5 Swiss provider fee schedules).
   - **Contract 2 — Remediation & Deconstruction (`Schadstoffsanierung & Rückbau/Aushub`):** Executed by one of the **262 SUVA-recognized asbestos remediation firms** and `NOGA 43.11/43.12` contractors (`CHF 30,000–500,000+` per project).
   - **Contract 3 — Mineral Processing, Circular Reuse & Sink Disposal:** Executed by **865 `NOGA 38` recycling/waste operators**, gravel/concrete plants, and **345 landfills (`Deponien`)** managing secondary aggregates (~25% of Swiss building-material demand per `KAR-Modell` 2024).

### 2.2 The Information Failure Today
Despite all underlying facts residing in public Swiss open data, **none of the registries talk to each other**:
- **Gazette Blindness:** `Amtsblatt` building/demolition notices state an address or parcel number and project description — **never the building's construction year (`GBAUJ`), 3D volume (`m³`), or `KbS` contaminated-site status**.
- **Snapshot Overwrite Blindness:** Federal and cantonal GIS viewers (`geo.admin.ch`, cantonal geoportals) overwrite static snapshots without history — providing zero weekly delta stream and zero reconciliation between *filed permits* and *actual GWR demolitions*.
- **Macro-Study Lag:** The 14-canton `KAR-Modell` publishes static regional PDF totals two years after the reference year (e.g., 2024 reference year published Feb 2026) — giving recycling plants zero visibility into which specific buildings in their 25 km haulage radius are entering teardown over the next 6–24 months.

---

## 3. Solution & Product Architecture

`RückbauPuls` is a zero-touch web SaaS and REST/webhook API with four tightly integrated modules:

1. **VVEA Mandate Radar (`Prospektor` — `CHF 249/mo`):**
   - Select cantons, municipalities, or haulage radius (`km`) + trade role in `<90 seconds`.
   - Receive Monday `06:30` digests (`DE / FR / IT / EN`) + real-time alerts of every newly filed `Abbruch` / `Ersatzneubau` / `Umbau` / `Kernsanierung` project pre-enriched with:
     - `EGID` / `EGRID` + exact `GWR GBAUJ` construction year & **deterministic VVEA Art. 16 trigger badge** (canton-specific rules: `200 m³` federal, `100 m³` BS, `1994` NE).
     - Separate **Cantonal `KbS` (`Kataster der belasteten Standorte`) parcel contamination badge** for excavation (`Aushub`) triage.
     - Corporate `Bauherr` / `Projektverfasser` resolved via `ZEFIX UID` (private individuals scrubbed per `revDSG`) + `Auflagefrist` countdown + direct link to official gazette notice.
     - **1-Click White-Label "VVEA Pre-Check Dossier" PDF** stamped with the subscriber's logo to attach directly to architect/owner outreach, plus `DiagNow` / HubSpot / Pipedrive / CSV export.
2. **3D Demolition & Excavation Forecast (`Kette` — `CHF 490/mo`):**
   - Computes building envelope volume (`m³`) from `swisstopo swissBUILDINGS3D 3.0` + `GWR` attributes, multiplied by `KAR-Modell`-calibrated era/category material matrices.
   - Outputs **transparent `P25 / P50 / P75` tonnage bands** across six fractions: `Betonabbruch` (concrete), `Mischabbruch` (mixed masonry), brick/roof tile, structural timber, reclaimed asphalt, and `Aushub` (excavated soil).
   - Tracks project lifecycle stage via **Gazette-to-GWR Outcome Reconciliation** (*Signal: Permit Filed* → *Objection Window Open* → *Approved* → *Confirmed: GWR In-Construction / Demolished*).
3. **Catchment Supply-vs-Sink Planner (`Umlauf` — `CHF 790/mo`):**
   - Built for recycling yards, concrete plants, and `Deponien`: maps 6–24-month rolling secondary-aggregate inflows and clean/contaminated excavation volumes within haulage isochrones (`15 / 30 / 45 min` truck travel), plus quarterly circular-market benchmark reports.
4. **`REGISPULSE` Building-Lifecycle Webhook API (`CHF 1,490/mo` + usage):**
   - Delivers nationwide, entity-resolved (`EGID`↔`EGRID`↔`UID`) building mutations (new construction, dwelling splits/mergers, conversions, demolitions) via REST/webhooks (`99.5%` SLA) to utilities (`576 EVUs`), FTTH telecoms, insurers, and proptechs.

---

## 4. Defensible Moat (Why Free Portals, Incumbents & LLMs Cannot Replicate It)

1. **6-Registry Deterministic Spatial-Temporal Graph:** Requires continuous ingestion, geometry snapping, and schema healing across 26 cantonal gazette/GIS dialects, daily 100MB+ `MADD` GWR dumps, multi-gigabyte `swissBUILDINGS3D 3.0` STAC tiles, cantonal `KbS` WFS layers, and `ZEFIX/SHAB` — impossible via a ChatGPT prompt or single government viewer.
2. **Compounding Longitudinal Archive:** Official portals (`Amtsblattportal` rolling windows, `MADD` overwritten snapshots) discard historical state transitions. Every day `RückbauPuls` runs, its reconciled *"Permit Filed → Approved → Physically Demolished + Realized Lead-Time"* archive becomes impossible for a new entrant to backfill retroactively.
3. **Incumbent Channel & Wallet Separation:** Construction lead portals (`Baublatt`, `Olmero`, `smartconext`) sell generic permit contacts to window/roof/paint suppliers and carry zero 3D-geometry or VVEA/KAR material science; field apps (`DiagNow`, `PolluScan`) start *after* mandate signature and become natural CRM export partners rather than rivals.

---

## 5. Go-To-Market (Zero Field Sales, PLG + Association Flywheel)

1. **Free Interactive "VVEA-Triage-Check" Widget (Viral Backlink Network):**
   - Enter any Swiss address or `EGID` → instant free statutory check (*"Built 1968 → Pre-1990 VVEA Art. 16 pollutant survey required upon conversion/demolition; est. envelope `1,450 m³` [`P25–P75` waste band `580–820 t`]; `KbS` parcel status: Unbelastet"*).
   - Provided as a **free embeddable lead-capture widget** for the **227 FACH diagnostic bureaus and 262 SUVA remediation firms** to place on their own websites — turning target buyers into an organic backlink and distribution network.
2. **Programmatic SEO "Urban-Mining-Atlas" (`2,102` Swiss Municipalities × `DE/FR/IT/EN`):**
   - Auto-generated, source-stamped public pages: *"Rückbau, VVEA-Gebäudebestand & Aushubvolumen in {Gemeinde}"* — showing pre-1990 building share, active deconstruction pipeline count, and `KAR`-calibrated tonnage metrics.
3. **Regulated Association Co-Marketing (`CAC CHF 900–1,400`):**
   - Targeted technical webinars, quarterly *"Schweizer Rückbau- & Sekundärbaustoff-Barometer"* press releases, and member trial codes distributed via `FAGES`, `ASCA/VABS`, `FACH`, and `ARV Baustoffrecycling Schweiz`.

---

## 6. Operations & Agentic AI Team (`≤4 Hours/Week` Steady-State Founder Toil)

- **Deterministic Core (`100%` of statutory rules, spatial joins, 3D volume math, and billing):** Zero LLM hallucinations in dates, `m³`, tonnes, or legal citations.
- **7 Autonomous Background AI Agents:** Handle daily freshness watchdogs, 26-canton gazette parser self-healing (with mandatory `≥90% F1` golden-set CI gate before auto-PR), corporate `UID` disambiguation, `KAR` statistical drift checks, `DE/FR/IT/EN` digest localization, and provenance-backed tier-1 support.
- **Founder Weekly Rhythm (`~3.0–4.0 hrs/wk` steady-state):** Batch-review weekly parser PRs (`~45 min`), review quarantined `UID` edge cases (`~30 min`), monitor Stripe/Paddle/churn metrics & association partnerships (`~90 min`), handle escalated tier-2 product feedback (`~45 min`).

---

## 7. Regulatory, Privacy (`revDSG`) & Liability Architecture

1. **100% Verified Commercial Open-Data Rights:** Every ingested source carries verified `#terms_open`, `#terms_by` (attribution), or statutory `VGWR Art. 16` / `EMBAG` commercial reuse permission. An automated **Attribution Lint** blocks any UI view, PDF, or API payload missing required source attributions (`BFS MADD`, `© swisstopo`, `Amtsblattportal`, `ZEFIX`, `KAR-Modell`).
2. **Strict Decision-Support Non-Substitution Boundary:** `RückbauPuls` never performs or claims to replace physical pollutant diagnostics, lab analysis, or official `Entsorgungskonzepte`. Every output carries the locked statutory notice:
   > *"Statistisch modellierte Entscheidungsvorbereitung auf Basis amtlicher Register (keine Messdaten). Ersetzt KEINE Schadstoffermittlung vor Ort, keine Probenahme/Laboranalyse und kein Entsorgungskonzept gemäss Art. 16 VVEA, kantonalen Vollzugshilfen oder Polludoc-Standard."*
3. **Zero Personal Data (`revDSG` Cleanliness):** Private-individual `Bauherr` names in gazette notices are stripped at ingestion; only corporate entities (`ZEFIX UID`), public authorities, and non-personal parcel/building identifiers (`EGRID` / `EGID`) are stored on Swiss-hosted infrastructure. Zero FINMA, zero MDR, zero UPL exposure.

---

## 8. Risks, Mitigations & Mandatory Stage / Kill Gates

| Risk | Severity | Concrete Mitigation |
|---|---|---|
| **R1: Building-level tonnage variance** (`swissBUILDINGS3D` measures envelope, not wall thickness) | Medium | Publish **only `P25–P75` bands** with transparent `KAR-Modell` formulas; back-test against 10 completed teardowns with pilot recyclers before marketing `Kette`/`Umlauf` tiers. |
| **R2: `GWR` deletion lag vs. physical teardown** | Medium | Separate **Stage Confidence Badges** (*Signal: Gazette Permit* vs. *Confirmed: GWR Mutation*); gazette stream carries the 6–24-month forward signal. |
| **R3: Cantonal `KbS` / gazette schema & license heterogeneity** | Medium | Launch with **4 verified pilot cantons (`ZH, BL, BS, AG` + `GE` FR pilot)**; enforce per-canton license-registry sign-off and `≥90% F1` golden-set precision gate before enabling each additional canton. |
| **R4: Incumbent permit tools (`Baublatt`/`Olmero`) add a `Baujahr < 1990` filter** | Low–Med | Their data model lacks `swissBUILDINGS3D` 3D geometry, `KAR` tonnage matrices, `KbS` spatial joins, and the compounding Gazette-to-GWR longitudinal outcome archive; lock diagnostic/recycler workflows early via `DiagNow`/CRM webhooks. |

### Measurable Validation & Kill Criteria (Phase-0 / MVP Gate)
- **Pre-Build Discovery Gate (Weeks 1–2):** Interview 10 `FACH`/`ASCA-VABS` diagnostic bureaus and 5 `NOGA 38` recyclers using a live Canton Zürich prototype digest (`baugesuche-im-kanton-zurich` × `MADD ZH` × `swissBUILDINGS3D` × `KbS ZH`). **Kill or re-price if `<4 of 15` commit to a paid `CHF 249–490/mo` pilot.**
- **MVP Precision Gate (Week 6):** Achieve **`≥92%` precision** on `EGID`/`EGRID` resolution and `GBAUJ < 1990` trigger classification across 200 Canton ZH + BL notices.
- **Commercial Traction Gate (Month 6 Post-Launch):** Reach **`≥25` paying B2B subscribers (`≥CHF 7,500 MRR`)** and **`≤2.5%` monthly logo churn**; if monthly churn exceeds `3.0%` for two consecutive quarters, shift `Prospektor` tier to annual-prepay-default (`CHF 2,490/yr`).
