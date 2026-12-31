# RückbauPuls — Technical & Agentic AI Architecture

**Venture:** `RückbauPuls` · **Repository:** [`kvasir-inc/rueckbaupuls`](https://github.com/kvasir-inc/rueckbaupuls)  
**Architect:** IT Architect & Business Analyst Consensus · **Date:** 2026-12-31  
**Design Principle:** **100% deterministic code** for statutory rules, spatial joins, 3D volume calculation, and billing; **7 stateless autonomous AI agents** for 26-canton schema-healing, quadrilingual gazette extraction, QA, and support (`≤4 hours/week` human founder toil).

---

## 1. Architectural Boundary: Deterministic Core vs. Agentic AI Shell

A central failure mode of naive AI startups is putting an LLM inside numeric or statutory paths, causing hallucinated dates, wrong `m³` volumes, and legal liability. `RückbauPuls` enforces a strict architectural firewall:

| Layer | Runtime Share | Responsibility | LLM Allowed? |
|---|---:|---|:-:|
| **1. Deterministic Spatial, Statutory & Volume Core** | **~90%** | `MADD GWR` snapshot diffing, `EGRID`↔`EGID` PostGIS spatial intersection, `swissBUILDINGS3D 3.0` polyhedral volume (`m³`) extraction, `VVEA Art. 16` rule evaluation (`GBAUJ < 1990`, federal `200 m³`, BS `100 m³`, NE `1994`), `KAR-Modell` `P25–P75` tonnage matrix multiplication, bitemporal Gazette-to-GWR stage machine, Attribution Lint, PDF/webhook delivery, Stripe/TWINT billing | **NO (`0%`)** |
| **2. Autonomous Agentic AI Shell** | **~10%** | Unstructured `Amtsblatt` notice work-type classification (`Abbruch`, `Ersatzneubau`, `Kernsanierung`, `Umbau`) with verbatim source quotes, 26-canton XSD/WFS schema-drift adapter repair (gated by CI golden sets), ambiguous `ZEFIX` entity triage, `KAR` statistical drift checks, `DE/FR/IT/EN` digest copy, programmatic SEO generation, provenance-backed Tier-1 support | **YES (Schema-Validated & Golden-Set Gated)** |

---

## 2. Stack & Swiss Infrastructure Topology (`revDSG` Aligned)

- **Hosting & Data Residency:** Swiss-hosted cloud infrastructure (e.g., Infomaniak Swiss Cloud or Google Cloud `europe-west6` Zürich) with scale-to-zero worker containers and managed PostgreSQL 17 + **PostGIS 3.5**.
- **Storage & Compute Layout:**
  - **Bitemporal Event Store (`PostgreSQL + PostGIS`):** Stores immutable `gwr_snapshots_diff`, `gazette_notices`, `buildings_3d_envelope`, `kbs_parcels`, `corporate_entities_uid`, and `deconstruction_projects` with full provenance timestamps (`valid_from`, `valid_to`, `ingested_at`).
  - **Tile & Dump Cache (`Object Storage`):** Holds daily `MADD` cantonal ZIPs (`~120 MB` for ZH; `<1.5 GB` national compressed), `swissBUILDINGS3D 3.0` tile extracts, and immutable gazette XML/JSON source receipts.
  - **Ingestion & Diff Workers (`TypeScript / Bun` + `GDAL/OGR` / `DuckDB Spatial`):** DuckDB Spatial streams daily `MADD` CSV/SQLite dumps and `GeoPackage` (`GPKG`) cantonal extracts in seconds with `<2 GB` RAM, writing only true state deltas (`INSERT` / `GSTAT` change / `GBAUJ` update) into PostgreSQL.
  - **Web & API Surface:** Next.js / Hono TypeScript monorepo serving:
    1. Public SEO **Urban-Mining-Atlas** (`2,102` static ISR municipality pages in `DE / FR / IT / EN`),
    2. Embeddable `<script>` / iframe **VVEA-Triage-Check Widget** (`<120 ms` cached `EGID` lookup),
    3. Authenticated SaaS Workspace (`Prospektor` / `Kette` / `Umlauf`), and
    4. Signed HMAC **Lifecycle Webhook & REST API** (`REGISPULSE` module, OpenAPI 3.1).
  - **Payments & Tax:** Stripe Billing + TWINT + Swiss ISO 20022 QR-bill automated invoicing (or Paddle Merchant-of-Record for cross-border `DE / FR / AT` VAT automation).

---

## 3. Deterministic Calculation Engines

### 3.1 Statutory VVEA Art. 16 Rule Engine (`vvea_rules.ts`)
Evaluates every candidate project against a versioned, canton-aware rule table:
```text
trigger_pollutant_survey =
  (work_type IN ['ABBRUCH', 'ERSATZNEUBAU', 'KERNSANIERUNG', 'UMBAU_STRUKTUR'])
  AND (
    building.gbauj < canton_cutoff_year(canton)   -- Default: 1990 (BAFU); NE: 1994
    OR building.gbaup IN ['8011'..'8017']         -- GWR period codes pre-1991 when GBAUJ null
  )

trigger_disposal_concept =
  trigger_pollutant_survey
  OR (estimated_waste_volume_m3_p50 >= canton_volume_threshold_m3(canton)) -- Default: 200 m3; BS: 100 m3
```
Every rule firing outputs the exact legal citation (`Art. 16 VVEA [SR 814.600]`, `BAFU Vollzugshilfe Bauabfälle`, plus cantonal ordinance reference) and a **Pollutant-Era Risk Profile** (`Pre-1950`, `1950–1975 Peak Weakly-Bound Asbestos/PCB/PAH`, `1976–1990 Fibre-Cement/Tile-Adhesive Asbestos`).

### 3.2 3D Envelope & Material-Tonnage Engine (`tonnage_matrix.ts`)
1. **Envelope Volume (`V_env` in `m³`):**
   - Primary: `swisstopo swissBUILDINGS3D 3.0` closed polyhedral solid volume (`m³`) matched via `EGID` or PostGIS footprint intersection (`ST_Intersects` ≥70% overlap).
   - Fallback: `GWR GVOL` if populated, else `GWR GAREA × GASTW × era_storey_height_m(GBAUP, GKAT)`.
2. **Material-Fraction Mass (`tonnes` in `P25 / P50 / P75` bands):**
   - Multiplies `V_env` by empirically published **Specific Material Intensity Factors (`kg / m³ GV`)** stratified by `GKAT` (single-family, multi-family, commercial/industrial, agricultural) and `GBAUP` construction era, calibrated biennially against the **14-canton + BAFU `KAR-Modell` (`kar-modell.ch`)** and `BFS Abfallstatistik`:
     - `Betonabbruch` (structural concrete)
     - `Mischabbruch` (brick, mortar, masonry)
     - `Ziegel / Dachdeckungsmaterial`
     - `Altholz` (structural & finishing timber)
     - `Ausbauasphalt` (parcel hardstanding delta)
     - `Aushub` (excavated soil estimated from replacement-project basement footprint × depth priors, flagged separately if `KbS` parcel record exists).
   - **Hard Honesty Rule:** Point estimates are forbidden in UI and API; every fraction renders `[P25, P50, P75]` plus explicit formula attribution.

### 3.3 Bitemporal Gazette-to-GWR Outcome Reconciler
Resolves multi-notice chatter (*Erstpublikation → Projektänderung → Baubewilligung*) into a single `project_id` via `(EGRID, EGID, normalized_work_category, 18-month_rolling_window)` and transitions confidence tiers deterministically:
- **`SIGNAL_GAZETTE`:** Published in `Amtsblatt` / cantonal `Baugesuche`; objection deadline (`Auflagefrist`) tracked.
- **`APPROVED_PERMIT`:** Permit approval published or cantonal `Baugesuche` status transitions to approved.
- **`CONFIRMED_GWR_ACTIVE` / `CONFIRMED_GWR_DEMOLISHED`:** Daily `MADD GWR` / hourly `kGWR` diff confirms `GSTAT` transition (`1004` *abgebrochen* or replacement `EGID` `1002`/`1003` *bewilligt / im Bau*).

---

## 4. The 7-Agent Autonomous AI Operating Fleet (`≤4 Hours/Week` Founder Toil)

| # | Agent | Trigger & Schedule | Autonomous Action & Safety Gate | Founder Time |
|---:|---|---|---|---:|
| **1** | **Ingestion & Freshness Watchdog** | Cron (`02:00`–`05:00 CET` daily) | Polls `Amtsblattportal`, `MADD` ZIPs, `kGWR`, `KbS` WFS, `ZEFIX/SHAB`; verifies HTTP 200, row-count z-scores, and checksum diffs; auto-retries with exponential backoff; pages founder *only* after 3 consecutive self-heal failures. | `~15 min/wk` |
| **2** | **26-Canton Gazette Parser & Schema Healer** | On XSD / WFS / HTML schema drift | Extracts structured fields (`work_type`, parcel/address, corporate roles, `Auflagefrist`) from `DE/FR/IT` gazette notices with **mandatory verbatim quote spans**; on publisher schema change, synthesizes an updated adapter and runs CI against a **≥200-notice golden set per canton** (`≥90% F1` hard gate) before opening a GitHub PR. | `~45 min/wk` *(batch PR review)* |
| **3** | **Corporate `UID` Resolver & Privacy Scrubber** | Per ingested notice | Matches `Bauherr` / `Projektverfasser` strings against `ZEFIX PublicREST` (`CHE-xxx.xxx.xxx`); **strips all natural-person names at ingestion (`revDSG` firewall)**; routes `0.65–0.89` confidence corporate matches to a batch quarantine queue (never guesses silently). | `~25 min/wk` |
| **4** | **`KAR` Calibration & Outlier QA Agent** | Nightly & biennial `KAR` release | Flags physical impossibilities (e.g., `m³` envelope >10× parcel area, dwelling count jump without permit) and checks canton-level rolling sums against published `KAR-Modell` / `BFS` reference bands (`>15%` drift alert). | `~15 min/wk` |
| **5** | **Outcome-Reconciliation Auditor** | Daily post-`MADD` diff | Links orphan `GWR` demolitions back to historical gazette filings and flags municipal `GWR` reporting lag per commune so UI displays honest commune-level lag badges. | `0 min/wk` *(automated)* |
| **6** | **Quadrilingual L10n & SEO Atlas Agent** | Weekly (`Sun 22:00 CET`) | Renders `DE / FR / IT / EN` Monday digests, refreshes the `2,102` municipality **Urban-Mining-Atlas** ISR pages, and drafts the quarterly *Rückbau-Barometer* summary with hard Attribution Lint checks. | `~30 min/wk` |
| **7** | **Provenance Tier-1 Support Agent** | Real-time in-app / email | Answers *"Why was building X flagged / omitted?"* by querying the deterministic provenance log (`publication_id`, `MADD` snapshot date, `GBAUJ`, rule trace); escalates billing/legal edge cases to founder. | `~45 min/wk` |
| — | **Strategic / Association / Product Buffer** | Weekly founder block | Association co-marketing (`FAGES`/`ASCA`/`ARV`) & roadmap review. | `~60 min/wk` |
| | **Total Steady-State Human Founder Toil** | | **Target `<5.0 hrs/wk` Charter Ceiling** | **`~3.9 hrs/wk`** |

---

## 5. Security, `revDSG` Privacy & Hard Export Lints

1. **Zero Natural-Person PII (`revDSG` by Design):** Pre-persistence regex + NER scrubber drops private-person owner names from gazette payloads before database write; only `ZEFIX` legal entities, public bodies, and building/parcel identifiers (`EGID`, `EGRID`) are stored.
2. **Hard Attribution & Disclaimer CI/Runtime Lint:** Every API serializer, PDF generator, and web view passes through `assertCompliantOutput(payload)` — throwing a hard runtime error if any `#terms_by` source stamp (`© swisstopo`, `BFS MADD`, `ZEFIX`, `Amtsblattportal`) or the statutory `VVEA Art. 16` non-substitution disclaimer is absent.
3. **Tenant Isolation & Secrets:** Row-level tenant isolation on saved watchlists/webhooks; OIDC CI deployments; all secrets in managed secret store; zero credentials in source control.

---

## 6. Pragmatic 8-Week MVP Delivery Plan

- **Weeks 1–2 (Core Data Spine — ZH + BL/BS):** Ingest `baugesuche-im-kanton-zurich` (`#terms_open`), `Amtsblattportal` `BP` rubric, `MADD` daily `GWR` dumps, `swissBUILDINGS3D 3.0` tiles, and `KbS` ZH/BL/BS layers into PostGIS; verify `≥92%` precision on 200 golden-set notices; validate prototype digest with 15 pilot prospects.
- **Weeks 3–4 (Deterministic VVEA & Tonnage Engine + White-Label PDF):** Ship `vvea_rules.ts`, `KAR`-calibrated `P25–P75` tonnage bands, `ZEFIX UID` resolver + private-name scrubber, and 1-click branded **VVEA Pre-Check PDF Dossier**.
- **Weeks 5–6 (Self-Serve SaaS + Free Embeddable Widget):** Ship `<90s` territory/trade onboarding, Monday `06:30` `DE/FR` digest mailer, Stripe + TWINT/QR-bill checkout, and the free embeddable **VVEA-Gebäudecheck** widget.
- **Weeks 7–8 (Romandie `GE/VD` + `AG` Expansion, SEO Atlas & `REGISPULSE` Webhook v1):** Enable `GE` (`SITG` `#terms_open`) + `AG` (`AGIS` `#terms_open`), publish the `2,102`-commune **Urban-Mining-Atlas**, and launch the signed REST/webhook endpoint.
