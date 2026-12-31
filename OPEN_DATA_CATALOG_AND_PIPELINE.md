# RückbauPuls — Verified Open-Data Catalog, License Registry & Pipeline Specification

**Venture:** `RückbauPuls` · **Repository:** [`kvasir-inc/rueckbaupuls`](https://github.com/kvasir-inc/rueckbaupuls)  
**Verification Date:** 2026-12-31 (Live `ckan.opendata.swiss` API probes + official federal/cantonal endpoint checks)  
**Commercial License Status:** **100% Cleared (`CHF 0` third-party data fees; zero `#terms_by_ask` or `lizenzpflichtig` dependencies)**

---

## 1. Primary Open-Data Registry & Commercial Reuse Verification

Every dataset in the `RückbauPuls` production pipeline was inspected live against `https://ckan.opendata.swiss/api/3/action/package_search` and statutory federal portals on `2026-12-31`:

| # | Registry / Dataset | Official Slug / Endpoint | Publisher | Format | Refresh Cadence | Verified Commercial Rights | Role in `RückbauPuls` |
|---:|---|---|---|---|---|---|---|
| **1** | **Federal & Cantonal Gazette Publications (`Baupublikationen`)** | `https://amtsblattportal.ch/docs/api/` (`/api/v1/publications` XML/CSV, rubric `BP` & cantonal tenants `kabzh`, `kabbe`, `kablu`, `kabge`…) | SECO / Cantonal Chancelleries | REST XML / CSV / JSON | **Daily** | **`#terms_open` / Art. 5 URG** (official publications copyright-exempt; free public API) | Primary forward event stream of demolition, conversion, and replacement-build filings (`≥21` cantonal gazette tenants) |
| **2** | **Canton Zürich Structured Building Permits** | `baugesuche-im-kanton-zurich` (`KTZH_00002982`) | Statistisches Amt Kanton Zürich | CSV + Georeferenced `GPKG` | **Daily / Continuous** | **`#terms_open`** | Gold-standard structured permit feed incl. geocoordinates, `Auflagefrist`, contractor legal form/UID & framer roles |
| **3** | **Cantonal Permit & Gazette OGD Feeds (`BS, BL, ZG, Stadt ZH, GE`)** | `kantonsblatt` & `kantonsblatt-baupublikationen` (`data.bs.ch`); `baubewilligungen-nach-gemeinde-und-quartal-seit-20051` (`BL`); `verfahren-baugesuche-stadt-zug` (`ZG`); `baupublikationen` (`Stadt ZH`); `SITG` (`GE`) | Cantons BS, BL, ZG, ZH, GE | JSON / CSV / `PARQUET` / WFS | **Continuous / Daily / Quarterly** | **`CC-BY` / `#terms_open` / `#terms_by`** | Direct structured permit & procedure-stage enrichment in high-volume cantons |
| **4** | **Federal Register of Buildings & Dwellings (`GWR` Stufe A)** | `public.madd.bfs.admin.ch` (daily cantonal ZIPs) + `data.geo.admin.ch` STAC + `ch.bfs.gebaeude_wohnungs_register` | Federal Statistical Office (`BFS`) | XML / CSV / SQLite / STAC | **Daily** (`MADD` cantonal dumps) | **Statutory Public (`VGWR Art. 16` Stufe A) & `#terms_by`** | Core statutory join: `EGID`, `EGRID`, **`GBAUJ` / `GBAUP` (`<1990` VVEA trigger)**, `GAREA`, `GASTW`, `GVOL`, `GKAT`, `GSTAT` mutations |
| **5** | **Cantonal `kGWR` High-Frequency Extracts (`BS, BL, FR, ZH`)** | `gebaude-gebaude-und-wohnungsregister-gwr` (`BS`); `kantonales-gebaude-und-wohnungsregister-kgwr-gebaude1` (`BL`); `RegBA` (`FR`) | Cantons BS, BL, FR, ZH | `PARQUET` / JSON / CSV | **Hourly (`BL`) / Daily (`BS`)** | **`#terms_by` / `#terms_open`** | Sub-day building lifecycle confirmation (`bewilligt → im Bau → abgebrochen`) |
| **6** | **3D Building Envelope Geometry (`swissBUILDINGS3D`)** | `swissbuildings3d-3-0-beta` & `swissbuildings3d-2-0` (`data.geo.admin.ch` STAC) | Federal Office of Topography (`swisstopo`) | `GPKG` / DXF / Cloud-Optimized STAC Tiles | **Annual / Rolling Cantonal Updates** | **`#terms_by`** (`EMBAG` OGD — free commercial reuse w/ `© swisstopo` attribution) | Deterministic 3D polyhedral roof & building volume (`m³`) for every Swiss building (solves null `GVOL` in `GWR`) |
| **7** | **Contaminated Sites Cadastre (`KbS / Altlasten`)** | `belastete-standorte-kbs` (`AG`, `#terms_open`); `kataster-der-belasteten-standorte-kbs8` (`SO`, `#terms_open` `GPKG`); `kataster-der-belasteten-standorte-kbs3` (`SZ`, `#terms_by` WFS); BAFU/cantonal ÖREB `KbS` WFS | Cantonal Env. Offices & `BAFU` | WFS / `GPKG` / WMS | **Continuous** | **`#terms_open` / `#terms_by`** *(verified per canton before activation)* | Flags parcels requiring mandatory `VVEA` contaminated-excavation (`Aushub`) triage |
| **8** | **Harmonized Building Zones & Unbuilt Reserves** | `Bauzonen Schweiz (harmonisiert)` (`ARE`); `unuberbaute-bauzonen-2025-jahresstand` (`LU`); `bauzonen-stand-der-erschliessung` (`AGIS`) | `ARE` & Cantonal Planning Offices | `GPKG` / WFS / CSV | **Annual / Continuous** | **Statutory `EMBAG` OGD / `#terms_open` / `#terms_by`** | Classifies industrial/commercial vs. residential redevelopment density & haulage context |
| **9** | **Corporate Entity & Gazette Graph (`ZEFIX` & `SHAB`)** | `zefix-zentraler-firmenindex` (`ZefixPublicREST/api/v1`) & `https://www.shab.ch/api/v1/publications` | Federal Commercial Registry (`EHRA`) & `SECO` | REST JSON / XML / `LINDAS` SPARQL | **Daily** | **`#terms_open` / `#terms_by`** (free commercial reuse w/ source stamp) | Resolves corporate `Bauherr`, developers, architects & GCs to canonical `CHE-xxx.xxx.xxx` `UID` |
| **10** | **Material-Flow Calibration Corpus (`KAR-Modell` & `BFS` Waste)** | `kar-modell.ch` (14-canton + `BAFU` 2024 SFA report published Feb 2026) + `abfallverwertung-recycling-...` (`BFS`) | 14 Cantons + `BAFU` + `BFS` | Public Reports & `#terms_by` CSV | **Biennial / Annual** | **Public Official Reports (cited calibration) & `#terms_by`** | Calibrates deterministic `kg/m³` material-fraction priors (`Beton`, `Mischabbruch`, `Ziegel`, `Holz`, `Asphalt`, `Aushub`) |

---

## 2. Cross-Registry Entity-Resolution & Spatial Join Pipeline

```text
[1. Gazette / Baugesuch Notice]
      │  (Address string + Parcel Nr + Municipality BFS-Nr + Work Description)
      ▼
[2. Geocoding & Cadastral Snap]  ──►  api3.geo.admin.ch SearchServer + Official Cadastral WFS
      │  Resolves canonical `EGRID` (CH...) + Parcel Geometry
      ▼
[3. Building Register Join]      ──►  BFS MADD GWR / kGWR (by EGRID + Address/Coordinates)
      │  Resolves all `EGID`s on parcel + `GBAUJ` / `GBAUP` + `GKAT` + `GAREA` + `GSTAT`
      ▼
[4. 3D Solid Volume Join]        ──►  swisstopo swissBUILDINGS3D 3.0 (by EGID / >=70% Footprint IoU)
      │  Computes exact `envelope_m3` -> multiplies by KAR-calibrated `[P25, P50, P75]` kg/m3 priors
      ▼
[5. Parcel Risk Overlay]         ──►  Cantonal KbS WFS/GPKG (`ST_Intersects(parcel_geom, kbs_geom)`)
      │  Attaches `kbs_status` (distinct from building-material VVEA pollutants!)
      ▼
[6. Corporate UID Resolution]    ──►  Scrubs natural-person names; resolves AG/GmbH/SA/Coop to ZEFIX `UID`
      ▼
[7. Attribution & Legal Lint]    ──►  Stamps mandatory `#terms_by` citations + VVEA Art. 16 disclaimer
```

---

## 3. Phased 26-Canton Coverage & License-Gate Rollout Matrix

Per Consensus Guardrail #4, **no canton is enabled in production until (a) its `KbS` OGD redistribution license is logged in `config/canton_licenses.json` and (b) its gazette/permit parser passes `≥90% F1` on a `≥200`-notice golden set**:

| Wave | Timeline | Target Cantons | Construction Volume Share | Open-Data Readiness (Verified) |
|---|---|---|---|---|
| **Wave 1 (MVP Pilot)** | **Months 1–2** | **`ZH, BL, BS, AG, GE`** | **~42% of CH** (`DE + FR` from Day 1) | `ZH` georeferenced `Baugesuche` (`#terms_open`), `BL/BS` hourly/daily `kGWR` + `Kantonsblatt` (`CC-BY`), `AG` `AGIS`/`KbS` (`#terms_open`), `GE` `SITG` (`#terms_open`) |
| **Wave 2 (Core Expansion)** | **Months 3–5** | **`BE, VD, LU, SG, ZG, SO, TG, SZ`** | **+36% (`~78%` cumulative)** | `Amtsblattportal` XML (`kabbe`, `kablu`, etc.) + `VD` `FAO`/`RegBL` + `SO/SZ/TG/ZG` verified `#terms_open`/`#terms_by` WFS/GPKG layers |
| **Wave 3 (Full National `DE/FR/IT`)** | **Months 6–9** | **`TI, VS, FR, NE, GR, SH, AR, AI, GL, NW, OW, UR, JU`** | **+22% (`100%` CH, 4 languages)** | `TI` *Foglio Ufficiale* (`IT`), `FR` `RegBA` (`#terms_open`), `UR/GL/SH` `#terms_open` WFS, canton-specific `NE 1994` VVEA cutoff rule |
| **Wave 4 (Pan-European Module 1)** | **Months 18–30** | **France (`BDNB` + `Sitadel`) & Germany (`BW / NRW` `ALKIS` + `LoD2`)** | **`3–5×` CH Expansion** | `data.gouv.fr` Open `BDNB` (`Etalab 2.0`) for mandatory `Diagnostic PEMD`; `LGL-BW` / `OpenGeodata.NRW` `LoD2` (`dl-de/by-2-0`) for `GefStoffV` / `ErsatzbaustoffV` |

---

## 4. Machine-Enforced Attribution Template (`#terms_by` Compliance)

Every web card, CSV export, webhook JSON envelope (`_meta.attributions`), and PDF dossier footer automatically renders:

> **Datenquellen & Lizenzhinweis:** Gebäude- und Wohnungsregister (`BFS GWR / MADD`, Stand `YYYY-MM-DD`) · 3D-Gebäudegeometrie `© swisstopo` (`swissBUILDINGS3D 3.0`) · Amtliche Publikationen (`Amtsblattportal / kantonale Amtsblätter`, Art. 5 URG) · Kataster der belasteten Standorte (`Kantonale Fachstellen / BAFU`) · Firmenregister (`ZEFIX / EHRA & SHAB`) · Stofffluss-Kalibrierung nach `KAR-Modell` (Kantonale Berichte BZ 2024) & `BFS Abfallstatistik`.  
> **Rechtlicher Hinweis:** Statistisch modellierte Entscheidungsvorbereitung (keine Messdaten). Ersetzt **keine** Schadstoffermittlung vor Ort, keine Laboranalyse und kein Entsorgungskonzept gemäss **Art. 16 VVEA** / kantonalen Vollzugshilfen / `Polludoc`-Standard.
