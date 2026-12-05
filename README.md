# Climate Exposure, Visitor Demand and EV Access at Greek Heritage Sites: An Exploratory Geospatial Study

**Author:** Kalliopi Kallia  
**Affiliation:** MSc in Digital Humanities (Data Analytics Specialization), National and Kapodistrian University of Athens  
**License:** CC BY 4.0

## Overview

An exploratory geospatial and multi-source data fusion study of heat exposure, visitor-demand proxies and EV access at Greek archaeological sites and museums. The cleaned location dataset contains **191 mapped locations representing 188 unique Wikidata entities**. Statistical analyses use one aggregated row per entity while the interactive map retains every location.

## Research Questions

- **RQ1 — Typology and climate exposure:** How do heat exposure and EV access compare between archaeological sites and museums?
- **RQ2 — UNESCO status:** Do visitor-demand proxies and local EV-charger counts differ between UNESCO and non-UNESCO entities?
- **RQ3 — Thermal–demand mismatch:** Which entities rank highest when heat exposure and estimated visitor demand are combined?
- **RQ4 — Descriptive archetypes:** What profiles emerge across heat exposure, visitor demand and EV access?

## Related Work & Literature Positioning

This study sits at the intersection of two recent Mediterranean scholarship and policy streams:

- **Stream A — Cultural heritage, extreme heat and overtourism:** The UNESCO (2025) assessment of 114 Mediterranean World Heritage Cities documents heatwaves, overtourism and Earth observation monitoring across the region including Greece. Parallel Interreg Euro-MED pilot initiatives—such as COOL NOONS (2024–2026) on shaded thermal routes and visitor flow redistribution and HERIT ADAPT (2026) on digital twins and environmental monitoring across nine Mediterranean pilot territories—target visitor comfort and heritage resilience without operationalizing EV charging infrastructure.
- **Stream B — Climate-adaptive tourism and sustainable mobility:** The Interreg Euro-MED Dialogue4Tourism White Paper (2024) outlines tourism-climate adaptation strategies and greener destination infrastructure, while recent Greek insular heritage studies examine adaptive reuse in areas affected by overtourism. However, last-mile EV charger access remains unintegrated into site-level heritage vulnerability frameworks.

**Contribution:** While Mediterranean scholarship robustly examines heritage heat risk and overtourism, empirical site-level integration of heatwave reanalysis (`NASA POWER`), visitor-demand proxies (`ELSTAT`) and national EV charger registries (`M.Y.F.A.H.`) represents a plausible cross-domain integration gap that this exploratory study investigates.

## Visual Highlights

| Spatial archetypes (RQ4) | Typology and climate exposure (RQ1) |
| --- | --- |
| [![RQ4 spatial risk archetypes](plots/rq4_spatial_risk_archetypes.png)](plots/rq4_spatial_risk_archetypes.png) | [![RQ1 typology and exposure](plots/rq1_typology_exposure.png)](plots/rq1_typology_exposure.png) |

- [Interactive heritage-site map](plots/greece_heritage_interactive_map.html)
- [Interactive thermal–demand plot](plots/rq3_thermal_demand_misalignment.html)

## Key Findings

- **RQ1:** Archaeological entities averaged **29.18 days above 35°C**, compared with **39.39** for museums (**Welch p = 0.01154, Cohen’s d = −0.406**). Their mean distance to the nearest EV charger was **3.61 km**, versus **0.98 km** for museums (**p = 4.91 × 10⁻⁵, d = 0.512**). Peak-temperature means did not differ significantly (**p = 0.13126**).
- **RQ2:** The UNESCO group contains only **3 entities**. The visitor-proxy difference was not significant (**Welch p = 0.91224; Mann–Whitney p = 0.83896**). Charger-density results disagree (**Welch p = 1.33 × 10⁻¹³; Mann–Whitney p = 0.16217**) and are treated as **statistically inconclusive**, with high non-UNESCO counts concentrated in central Athens.
- **RQ3:** The Parthenon had the highest exploratory `mismatch_score` (**0.373**). Alternative visitor/heat weights produced Spearman rank correlations of **0.9572** and **0.9608** against the equal-weight ranking. This score is a heuristic, not a validated vulnerability index.
- **RQ4:** The selected **k = 4** solution is seed-stable (mean and minimum pairwise ARI **1.000**) and supports four interpretable management profiles. **k = 6** had the highest silhouette score (**0.4199**, compared with **0.4001** for k = 4), so k = 4 was retained for interpretability rather than as a unique statistical optimum.
- **Spatial analysis:** Global Moran’s I was positive and permutation-significant for k = 4, 6 and 8 (**I = 0.73520, 0.71205 and 0.69647; p = 0.001** for each). After local FDR correction, **34 high–high** and **45 low–low** entities were identified.
- **Heat trends:** **8 of 10** Mann–Kendall trends remain significant after Benjamini–Hochberg correction; **none** survive Bonferroni correction. The 2030 values are linear Sen’s-slope extrapolations under historical rates, not climate forecasts.
- **Road access:** Among 15 modelled OSRM routes, road-to-straight-line ratios ranged from **1.08 to 7.15**. These are modelled driving estimates, not observed journeys or live-traffic times.

## Methodology & Limitations

This project is an **exploratory geospatial and multi-source data fusion framework**. It reports descriptive patterns and associations to support further investigation, not causal effects or validated intervention outcomes.

- Visitor counts are **sitelink-weighted demand proxies** disaggregated from ELSTAT category totals for the full **2025 calendar year (January–December 2025)**; the peak-month proxy uses **August 2025** totals. For each category, a site’s weight is its Wikidata sitelink count divided by the category’s total sitelinks. The resulting values are not observed monument admissions.
- The transparent RQ3 composite is calculated in the notebook: `visitor_norm = (peak_month_visitors - min) / (max - min)`, `heat_norm = (days_over_35c - min) / (max - min)` and `mismatch_score = visitor_norm * heat_norm`, using min/max values from the 188-entity analytical frame.
- The legacy `estimated_annual_visitor_pressure` field is present in the pre-integrated source, but its exact upstream min-max/weighted normalization is unavailable. It is not used for the notebook’s inferential tests or the RQ3 composite.
- **k = 4** K-Means clustering was retained over **k = 6**, which has the highest silhouette score, for policy interpretability across four management archetypes. The archetypes are descriptive profiles, not validated vulnerability classes.
- **8 of 10** Mann–Kendall heatwave trends remain significant under **Benjamini–Hochberg FDR correction (q < 0.05)**, while **none** survive the more conservative Bonferroni threshold.
- Only **three UNESCO entities** are available for the UNESCO comparison. The visitor figures are proxies and the charger-count tests disagree.
- The exact Wikidata SPARQL text, versioned raw source snapshots and complete upstream feature-generation script are not archived. [The SPARQL provenance file](src/wikidata_heritage_query.sparql) records the known endpoint and filters but is intentionally not an executable or reconstructed query. The exact upstream normalization used for `estimated_annual_visitor_pressure` is also unavailable.
- NASA trend extrapolations do not include forecast uncertainty. OSRM routes are modelled driving estimates and do not represent observed travel or current traffic.

## Data Sources & Provenance

- **ELSTAT:** Tables 01 (*Admissions to museums by month*) and 04 (*Admissions to archaeological sites by month*) in the [SCI21 July 2026 release](https://statistics.gr), retrieved **4 December 2026**. The site-level demand proxies use January–December 2025 and August 2025 category totals.
- **Wikidata:** Heritage metadata and sitelinks from the [Wikidata Query Service](https://wikidata.org), retrieved **4 December 2026**.
- **Climate:** NASA POWER daily point data and the local [two-year climate panel](Collected_data/sites_climate_daily_2yr.csv), covering **1 December 2024 to 28 November 2026**.
- **EV infrastructure:** The M.Y.F.A.H. registry via [data.gov.gr](https://data.gov.gr).
- **Road routes:** [OSRM public driving route service](https://project-osrm.org).

See the notebook’s **Data Provenance & Variable Definitions** section for retrieval timestamps, variable construction and source-selection details.

## Key References

- **Anselin, L. (1995).** Local Indicators of Spatial Association—LISA. *Geographical Analysis*, 27(2), 93–115. https://doi.org
- **Hellenic Statistical Authority (ELSTAT).** *Survey on Museums and Archaeological Sites Attendance* (Publication Code: SCI21, July 2026 release). https://statistics.gr
- **Interreg Euro-MED (2024).** *Dialogue4Tourism White Paper: Tourism and Climate Adaptation*. https://interreg-euro-med.eu
- **Interreg Euro-MED (2024–2026).** *COOL NOONS: Rethinking Tourism in Mediterranean Cities Facing Extreme Heat*. https://interreg-euro-med.eu
- **Interreg Euro-MED (2026).** *HERIT ADAPT: Advancing Climate-Resilient Cultural Heritage Management*. https://interreg-euro-med.eu
- **Ministry of Infrastructure and Transport (Greece).** *Registry of Electromobility Infrastructure and Market Operators (M.Y.F.A.H.)* via `data.gov.gr`. https://data.gov.gr
- **NASA Langley Research Center (LaRC).** *POWER Project — Daily Reanalysis Data*. https://nasa.gov
- **UNESCO World Heritage Centre (2025).** *Climate Change in Mediterranean World Heritage Cities*. Paris: UNESCO. https://unesco.org



## Licensing & Attributions

Original project documentation and notebook materials are released under CC BY 4.0. Please attribute third-party sources separately:

