# Climate Exposure, Visitor Demand and EV Access at Greek Heritage Sites: An Exploratory Geospatial Study

**Author:** Kalliopi Kallia  
**Affiliation:** MSc in Digital Humanities (Data Analytics Specialization), National and Kapodistrian University of Athens  
**Date:** December 2026  
**Repository:** [KalliopiKall/Greek-Heritage-Geospatial-Study](https://github.com)  
**License:** CC BY 4.0  

---

## Abstract

This exploratory study integrates multi-source geospatial data across **191 mapped locations representing 188 unique Greek archaeological sites and museums** to examine the intersection of extreme heat, visitor demand and electric vehicle (EV) charging infrastructure. By combining `NASA POWER` meteorological data, `ELSTAT` attendance proxies, `Wikidata` metadata and `data.gov.gr` EV charger locations, the report establishes a reproducible empirical baseline through spatial analysis, Moran’s $I$ and K-Means clustering ($k = 4$). Key findings highlight a typology divergence: urban museums experience significantly more extreme heatwave days (`≥35°C`) than archaeological sites (mean **39.39** vs. **29.18 days**, $p = 0.01154$), whereas outdoor archaeological sites are located significantly farther from public EV chargers (**3.61 km** vs. **0.98 km**, $p = 4.91 \times 10^{-5}$). Full technical details and datasets can be found in the repository.

---

## 1. Introduction

### 1.1 Background & Motivation
Greece’s archaeological monuments and museums sit at the intersection of three converging pressures: accelerating Mediterranean extreme heat (Kapsomenakis et al., 2022; UNESCO World Heritage Centre, 2025), acute seasonal tourism concentration (Tsiotas et al., 2021; OECD, 2025) and the ongoing transition toward low-emission transport (ITF / OECD, 2024).

First, prolonged summer heatwaves increasingly affect both physical heritage conservation and visitor safety (Polydoros et al., 2024; Vardopoulos et al., 2026). Unlike indoor museums equipped with climate-control systems, open-air archaeological landscapes offer limited shade, exposing visitors and on-site staff to direct solar radiation and high ambient temperatures during peak summer months. At the same time, museums concentrated in dense urban basins face heightened cooling loads amplified by the Urban Heat Island (UHI) effect.

Second, cultural tourism in Greece exhibits pronounced seasonality, with visitation peaking sharply during July and August (ELSTAT, 2026), precisely when thermal stress reaches its annual maximum. Managing carrying capacity at flagship monuments requires understanding not only how many visitors arrive but how seasonal demand overlaps with local climate hazards (Tsiotas et al., 2021; OECD, 2025).

Third, as national and European policies promote electric vehicle (EV) adoption to decarbonize tourism mobility (ITF / OECD, 2024; Zouridaki, 2024), sustainable access to cultural destinations depends on the spatial distribution of public charging infrastructure (Ministry of Infrastructure and Transport, 2026). If charging stations cluster primarily in major metropolitan centers while rural or insular archaeological sites remain underserved, visitors traveling outside urban hubs face practical barriers to low-emission transit. Evaluating these three dimensions together—climate exposure, seasonal demand and charging accessibility—provides an empirical foundation for integrated cultural heritage and sustainable tourism planning.

### 1.2 Research Contribution & Scope
This project bridges the gap by uniting satellite climate data (NASA Langley Research Center, 2026), attendance proxies (ELSTAT, 2026) and EV charger coordinates (Ministry of Infrastructure and Transport, 2026) into an open-science, exploratory geospatial framework intended to guide sustainable heritage management.

### 1.3 Research Questions & Objectives

#### Research Questions
The study investigates four core research questions regarding Greek cultural heritage sites and public electromobility infrastructure:

* **RQ1 — Typology and climate exposure:** Comparing extreme heatwave exposure (`≥35°C`) and public EV charger proximity between outdoor archaeological sites and indoor museums.
* **RQ2 — UNESCO status:** Examining differences in visitor-demand proxies and local EV-charger counts between UNESCO World Heritage entities and non-UNESCO sites.
* **RQ3 — Thermal–demand mismatch:** Identifying which heritage entities rank highest when extreme heat exposure and peak seasonal visitor demand intersect.
* **RQ4 — Spatial risk archetypes:** Determining descriptive management profiles across thermal exposure, visitor demand and EV access and testing for geographic clustering.

#### Research Objectives
To answer these research questions, the study pursues three primary analytical objectives:

* **OBJ1 — Multi-source spatial integration:** Construct a unified geospatial dataset linking daily satellite climate exposure (`NASA POWER`; NASA Langley Research Center, 2026), seasonal visitor-demand proxies (`ELSTAT`, 2026 and `Wikidata`) and public EV charging accessibility (`M.Y.F.A.H.`; Ministry of Infrastructure and Transport, 2026) across 188 Greek heritage entities.
* **OBJ2 — Exposure and accessibility benchmarking:** Quantify and test structural disparities in extreme heatwave exposure (`≥35°C`), peak seasonal demand and last-mile EV charger proximity across heritage typologies (`Archaeological Sites` vs. `Museums`) and UNESCO designation status.
* **OBJ3 — Spatiotemporal risk profiling:** Classify Greek heritage entities into actionable management archetypes ($k = 4$) and identify statistically significant geographic vulnerability hotspots (`Moran’s I`; Anselin, 1995), multi-year heatwave trajectories (`2015–2025`) and road-network access bottlenecks (`OSRM`; Project OSRM, 2026).

---

## 2. Related Work

Research examining climate vulnerability, tourism demand and sustainable mobility across Greek and Mediterranean cultural heritage spans three primary scholarly streams:

### 2.1 Climate Hazard & Geospatial Vulnerability of Greek and Mediterranean Heritage
A substantial body of environmental and geospatial scholarship evaluates physical climate risks to Mediterranean archaeological sites and historic structures (Kapsomenakis et al., 2022; UNESCO World Heritage Centre, 2025). At the regional scale, multi-model EURO-CORDEX assessments across 244 Mediterranean UNESCO World Heritage sites demonstrate that heat extremes, aridity and coastal hazards concentrate heavily in southern Europe (Kapsomenakis et al., 2022), while the UNESCO World Heritage Centre (2025) assessment of 114 Mediterranean World Heritage Cities warns that more than half face compounding extreme temperature fluctuations and heatwaves. Within Greece, multi-criteria vulnerability frameworks evaluate heatwaves, droughts and fires across selected Greek UNESCO monuments to guide differentiated adaptation plans (Polydoros et al., 2024), while national land-administration studies highlight how geospatial infrastructures such as the Hellenic Archaeological Cadastre can support climate resilience across Greek heritage landscapes (Vardopoulos et al., 2026). However, these works focus predominantly on long-term emission projections (`RCP4.5` / `RCP8.5`) and structural conservation rather than linking short-term daily heatwave exposure with seasonal visitor volume or transport access.

### 2.2 Tourism Seasonality, Overtourism & Climate Vulnerability in Greece
A second stream of tourism and economic research investigates carrying capacity, seasonal crowding and climate sensitivity across Greek destinations. Regional indicator studies across Greece’s 13 administrative regions use open data to construct composite overtourism and carrying-capacity indices (Tsiotas et al., 2021). At the policy level, the **OECD (2025)** framework for sustainable tourism observatories in Greece explicitly identifies *admissions to museums and archaeological sites* alongside *climate impacts on UNESCO World Heritage Sites* as core national monitoring priorities (OECD, 2025). Meanwhile, applied European territorial initiatives—including Interreg Euro-MED projects such as **COOL NOONS (2024–2026)** and **HERIT ADAPT (2026)**—pilot shaded thermal corridors, digital twins and crowd-redistribution tools to protect visitor comfort during extreme heat (Interreg Euro-MED, 2024–2026; Interreg Euro-MED, 2026). Yet nationwide, site-level comparisons contrasting indoor museums against open-air archaeological monuments remain scarce.

### 2.3 Sustainable Mobility & Electromobility Integration in Cultural Tourism
In the sustainable transport literature, critical reviews of European cultural routes emphasize slow-mobility corridors, intermodal transit and low-emission infrastructure as essential levers for decarbonizing heritage tourism (Zouridaki, 2024; Interreg Euro-MED, 2024). Within Greece, policy assessments by the **International Transport Forum (ITF / OECD, 2024)** analyze structural barriers to electric vehicle adoption and call for aligning public charging deployment with regional mobility planning (International Transport Forum, 2024). Despite these advances, empirical spatial registries of public EV charging stations (`M.Y.F.A.H.`; Ministry of Infrastructure and Transport, 2026) have rarely been evaluated alongside site-level cultural heritage visitation or micro-climatic heat exposure.

### 2.4 Positioning of This Study
By synthesizing these three streams, this study provides an exploratory, site-level empirical integration of daily satellite heatwave reanalysis (`NASA POWER`; NASA Langley Research Center, 2026), seasonal attendance proxies (`ELSTAT`, 2026) and national EV charging infrastructure (`M.Y.F.A.H.`; Ministry of Infrastructure and Transport, 2026) across 188 Greek archaeological sites and museums.

---


## 3. Data Sources & Methodology

### 3.1 Data Sources & Analytical Frame

To evaluate climate exposure, visitor demand and electromobility access simultaneously, this study harmonizes four public data sources across Greece (`34.5°N–41.8°N`, `19.3°E–29.7°E`):

* **Cultural Heritage Metadata (`Wikidata`):** Entity identifiers, coordinates (`WGS84 / EPSG:4326`), typology classifications (`Archaeological Site` vs. `Museum`), UNESCO World Heritage designations and Wikipedia sitelink counts retrieved via the [Wikidata Query Service](https://wikidata.org) on **4 December 2026**.
* **Satellite Climate Reanalysis (`NASA POWER`):** Daily meteorological observations (`T2M`, `T2M_MAX`, `RH2M` and `PRECTOTCORR`) extracted at each site’s coordinates via the [NASA POWER Daily Point API](https://nasa.gov) across a two-year baseline window (**1 December 2024 to 28 November 2026**), supplemented by an 11-year historical series (**2015–2025**) for the top ten thermal–demand mismatch sites (NASA Langley Research Center, 2026).
* **Tourism Demand Proxies (`ELSTAT`):** Official monthly admissions totals from Tables 01 (*Admissions to museums by month*) and 04 (*Admissions to archaeological sites by month*) in the Hellenic Statistical Authority’s [SCI21 July 2026 release](https://statistics.gr), retrieved **4 December 2026** (ELSTAT, 2026). Because ELSTAT reports aggregate monthly totals by category rather than individual admissions for all 188 entities, full-year **2025 (January–December 2025)** and peak-month (**August 2025**) totals are disaggregated across sites proportionally using each entity’s share of total category Wikidata sitelinks (`site_sitelinks / category_sitelinks`).
* **Public EV Charging Infrastructure (`M.Y.F.A.H.`):** Published charging station coordinates and connector counts from the Greek Ministry of Infrastructure and Transport registry distributed via [data.gov.gr](https://data.gov.gr) (Ministry of Infrastructure and Transport, 2026).

**Entity Deduplication & Outlier Handling:** The initial spatial ingestion yielded **191 mapped locations** corresponding to **188 unique Wikidata entities** (**118 Archaeological Sites** and **70 Museums**). While the interactive spatial map retains all 191 markers, all inferential statistics, clustering models and spatial autocorrelation tests operate strictly on the deduplicated **188-entity analytical frame** (one aggregated row per entity) to preserve observation independence. Extreme nearest-charger distances (`nearest_ev_km`) are Winsorized at the 95th percentile (`10.41 km`) for clustering and index scaling and local charger counts within a 5 km Haversine radius (`ev_chargers_within_5km`) are log-transformed (`log1p`).

---

### 3.2 Geospatial Coordinate System & Distance Metrics

All spatial operations operate on geographic coordinates in **World Geodetic System 1984 (`WGS84`, `EPSG:4326`)**. Because Greece spans complex coastal peninsulas, mountainous terrain and island archipelagos, electromobility accessibility is measured using two complementary metrics:

* **Spherical Haversine Distance (`nearest_ev_km` & `ev_chargers_within_5km`):** Great-circle distances between each heritage entity $(\phi_1, \lambda_1)$ and all published `M.Y.F.A.H.` charging locations $(\phi_2, \lambda_2)$ are computed via the Haversine formula using a mean Earth radius of $R = 6,371.0\text{ km}$ (Ministry of Infrastructure and Transport, 2026). `nearest_ev_km` captures the minimum straight-line distance to the closest station, while `ev_chargers_within_5km` sums all active Electric Vehicle Supply Equipment (`EVSE`) charging points within a $5.0\text{ km}$ buffer.
* **Terrain Detour Ratio (`OSRM`):** Because straight-line distances underestimate travel difficulty across mountain passes and island road networks, actual driving distance ($d_{\text{road}}$) and free-flow driving time are queried via the [OSRM public driving route service](https://project-osrm.org) for the top 15 mismatch sites, yielding a **terrain detour ratio** ($d_{\text{road}} / d_{\text{Haversine}}$; Project OSRM, 2026).

---

### 3.3 Data Quality Assurance & Preprocessing

Prior to statistical modeling, the merged dataset underwent four automated quality-assurance checks:

1. **Geographic & Coordinate Validation:** All coordinates were verified within Greece’s national bounding box (`34.5°N–41.8°N`, `19.3°E–29.7°E`), confirming zero coordinate collisions or unlabelled Wikidata Q-ID strings.
2. **Sentinel Value & Missingness Audit:** NASA POWER `-999.0` missing-data flags were replaced with `NaN` prior to aggregating `days_over_35c` (`T2M_MAX >= 35.0°C`) and `peak_temp_max`, resulting in **0 null values** across all 19 analytical variables (NASA Langley Research Center, 2026).
3. **Entity-Level Deduplication:** Where multiple spatial sub-markers mapped to a single parent monument (`191` locations across `188` unique `wikidata_id`s), records were aggregated to one row per entity before inferential testing.
4. **Skewness & Outlier Treatment:** To prevent extreme rural/island outliers from compressing multivariate clustering, `nearest_ev_km` was Winsorized at the 95th percentile (`10.41 km`) and `ev_chargers_within_5km` was log-transformed (`log1p`).

---

### 3.4 Statistical, Spatial & Temporal Methods

* **Group Comparisons (`RQ1` & `RQ2`):** Differences in extreme heatwave days (`T2M_MAX ≥ 35.0°C`), peak temperature (`peak_temp_max`), EV charger proximity (`nearest_ev_km`), local charger density (`ev_chargers_within_5km`) and visitor-demand proxies across heritage typologies (`RQ1`) and UNESCO status (`RQ2`) are evaluated using both parametric **Welch’s two-sample t-tests** (reporting Cohen’s $d$ effect sizes) and non-parametric **Mann–Whitney $U$ tests** to account for distributional skewness.
* **Thermal–Demand Mismatch Heuristic (`RQ3`):** To identify sites where peak summer crowding overlaps with high thermal exposure, an exploratory composite score is calculated via min–max normalization across the 188-entity frame:

$$\mathrm{mismatch\_score} = \mathrm{visitor\_norm} \times \mathrm{heat\_norm}$$

  where $\mathrm{visitor\_norm}$ scales `peak_month_visitors` and $\mathrm{heat\_norm}$ scales `days_over_35c` to $[0, 1]$. Ranking stability is tested via **Spearman rank-order correlations ($\rho$)** against alternative weighting regimes (`60/40` and `40/60`).

* **Unsupervised Archetype Segmentation (`RQ4`):** Standardized scores across heatwave exposure, peak visitor demand and Winsorized EV distance are segmented using **K-Means clustering ($k = 4$)** (`n_init = 20`, `random_state = 42`). Cluster selection is benchmarked across $k = 2\text{ to }6$ using **Silhouette scores** and verified for seed stability via pairwise **Adjusted Rand Index (ARI)** across 20 random initializations.
* **Spatial Autocorrelation & Hotspot Detection:** Geographic clustering of the mismatch score is tested using **Global Moran’s $I$** (`999` permutations) across $k = 4, 6$ and $8$ nearest-neighbor spatial weight matrices (`libpysal` / `esda`), followed by **Local Indicators of Spatial Association (LISA)** with Benjamini–Hochberg false discovery rate (FDR) correction ($q < 0.05$; Anselin, 1995).
* **Multi-Year Heatwave Trends & Road Accessibility:** Eleven-year annual heatwave counts (`2015–2025`) for the top ten mismatch entities are evaluated using non-parametric **Mann–Kendall trend tests** and **Sen’s slope** estimators (`pymannkendall`), adjusted for multiple testing under both **Benjamini–Hochberg (FDR)** and **Bonferroni** thresholds.

---

### 3.5 Software Environment & Reproducibility

All data ingestion, statistical tests and spatial models were executed deterministically in **Python 3** (`analysis.ipynb`) using pinned dependencies archived in `requirements.txt` (`pandas`, `numpy`, `scipy`, `statsmodels`, `scikit-learn`, `libpysal`, `esda`, `pymannkendall` and `plotly`). Random seeds (`random_state = 42`) and permutation counts (`999` iterations for Moran’s $I$) are fixed throughout the notebook to ensure exact reproducibility.

---

---

## 4. Empirical Results

### 4.1 Typology Comparison: Heat Exposure & EV Accessibility (`RQ1`)

Comparing outdoor archaeological entities ($n = 118$) against indoor museums ($n = 70$) reveals two statistically robust structural divergences:

| Metric | Archaeological Sites Mean | Museums Mean | Welch's $t$-test ($p$) | Effect Size (Cohen's $d$) | Mann–Whitney $U$ ($p$) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Extreme Heatwave Days (`≥35°C`, 2 yrs)** | **29.18 days** | **39.39 days** | $p = 0.01154$ | $d = -0.406$ | $p = 0.00753$ |
| **Peak Maximum Temperature (`°C`)** | **38.50°C** | **39.30°C** | $p = 0.13126$ | — | — |
| **Distance to Nearest EV Charger (`km`)** | **3.61 km** | **0.98 km** | $p = 4.91 \times 10^{-5}$ | $d = 0.512$ | $p = 1.28 \times 10^{-10}$ |

* **Urban Heat Island Effect in Museums:** Museums experience significantly more extreme heatwave days above $35^\circ\text{C}$ than archaeological sites (**39.39** vs. **29.18 days**; Welch $p = 0.01154$, Mann–Whitney $p = 0.00753$). This pattern reflects the heavy concentration of museums within dense metropolitan basins (such as Athens and Thessaloniki) subject to Urban Heat Island (UHI) heat retention, whereas many archaeological sites occupy breezy coastal or island settings.
* **Comparable Peak Thermal Ceilings:** Both typologies reach nearly identical extreme summer temperature ceilings (**~38.5°C** vs. **39.3°C**; $p = 0.13126$), indicating that acute peak-heat events affect outdoor and indoor sites alike.
* **Sustainable Mobility Gap:** Archaeological entities sit nearly **3.7× farther** from the nearest public EV charger than museums (**3.61 km** vs. **0.98 km**; Welch $p = 4.91 \times 10^{-5}$, Mann–Whitney $p = 1.28 \times 10^{-10}$), identifying a major last-mile charging bottleneck outside urban centers.

![Typology Climate and Mobility Exposure](plots/rq1_typology_exposure.png)

---

### 4.2 UNESCO World Heritage Status (`RQ2`)

Within the deduplicated 188-entity analytical frame, only **3 entities** carry explicit UNESCO World Heritage tags (`is_unesco == True`):

* **No Significant Visitor-Proxy Difference:** Mean peak monthly visitor-demand proxies show no statistically significant difference between UNESCO (**13,921**) and non-UNESCO entities (**14,656**; Welch $p = 0.91224$, Mann–Whitney $p = 0.83896$).
* **Inconclusive Charger-Density Divergence:** While the parametric Welch’s t-test indicates lower charger density within $5\text{ km}$ for UNESCO entities (**9.33** vs. **210.27** chargers; $p = 1.33 \times 10^{-13}$), the non-parametric Mann–Whitney $U$ test is not statistically significant ($p = 0.16217$). Because high non-UNESCO charger counts are heavily skewed by central Athens museums, this comparison is treated as **statistically inconclusive**.

![UNESCO Paradox Analysis](plots/rq2_unesco_paradox.png)

---

### 4.3 Thermal–Demand Mismatch Ranking (`RQ3`)

Combining normalized peak seasonal visitor demand (`visitor_norm`) with normalized extreme heatwave days (`heat_norm`) highlights acute spatial overlap in Attica and Northern Greece:

* **Flagship Outlier (Parthenon):** The **Parthenon** ranks #1 overall with an exploratory `mismatch_score` of **0.373** (more than **3× higher** than any other entity), driven by extreme peak monthly demand (**132,121** visitors) overlapping with **38** extreme heatwave days on an exposed rock outcrop.
* **Northern Greece Priority Cluster:** Six of the top ten mismatch entities cluster in **Thessaloniki, Derveni and Veroia**—including *MOMus–Museum of Modern Art–Costakis Collection* (**0.111**), *Jewish Museum of Thessaloniki* (**0.107**), *Derveni* (**0.104**), *MOMus–Museum of Contemporary Art* (**0.104**), *White Tower of Thessaloniki* (**0.097**), *Archaeological Museum of Veroia* (**0.097**) and *Church of Hosios David* (**0.097**)—enduring **62 to 70** heatwave days alongside substantial seasonal visitation.
* **Weight-Sensitivity Robustness:** Perturbing the equal-weight heuristic to `60/40` and `40/60` visitor/heat ratios yields Spearman rank correlations of **$\rho = 0.9572$** and **$\rho = 0.9608$** against the baseline ranking, confirming high ordinal stability.

*(Explore all 188 entities interactively in [`plots/rq3_thermal_demand_misalignment.html`](plots/rq3_thermal_demand_misalignment.html)).*

---

### 4.4 Descriptive Risk Archetypes (`RQ4`)

Unsupervised K-Means clustering ($k = 4$) segments the 188 entities into four seed-stable management profiles (mean and minimum pairwise ARI = **1.000** across 20 random initializations; Silhouette score = **0.4001**, retained over $k = 6$ [Silhouette = **0.4199**] for policy interpretability):

| Descriptive Archetype | Entity Count ($n$) | Mean Heat Days (`≥35°C`) | Mean Peak Visitors | Mean EV Distance (`km`) | Primary Operational Profile |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Archetype C: High-Exposure Heatwave Corridors** | **112 (59.6%)** | **50.53** | 13,829 | **1.35 km** | Inland/urban heat stress; strong EV proximity |
| **Archetype D: Protected Coastal & Urban Hubs** | **68 (36.2%)** | **7.40** | 13,973 | **2.50 km** | Low extreme heat; balanced coastal/urban access |
| **Archetype B: Isolated Heritage / EV Deserts** | **7 (3.7%)** | **0.00** | 17,436 | **24.72 km** | Maritime climate; severe last-mile EV gap |
| **Archetype A: Overcrowded National Icon (Parthenon)** | **1 (0.5%)** | **38.00** | **132,121** | **0.55 km** | Extreme seasonal crowding + urban heat exposure |

![Spatial Risk Archetypes](plots/rq4_spatial_risk_archetypes.png)

---

### 4.5 Spatial Autocorrelation, Multi-Year Heat Trends & Road Routing

* **Geographic Clustering (`Moran’s I` & `LISA`):** Global Moran’s $I$ confirms strong positive spatial autocorrelation across alternative neighbor specifications ($k = 4$: $I = 0.73520$; $k = 6$: $I = 0.71205$; $k = 8$: $I = 0.69647$; $p = 0.001$ for each; Anselin, 1995). Local Moran’s $I$ with FDR correction identifies **34 High–High hotspots** (concentrated in Attica and Central Macedonia) and **45 Low–Low coldspots** (along coastal and insular zones). *(View all 191 mapped markers in [`plots/greece_heritage_interactive_map.html`](plots/greece_heritage_interactive_map.html)).*
* **11-Year Heatwave Trajectories (`2015–2025`):** Across the top ten mismatch sites, **8 of 10** Mann–Kendall heatwave trends remain statistically significant under **Benjamini–Hochberg FDR correction ($q < 0.05$)**, whereas **none** survive the stricter Bonferroni threshold. Linear Sen’s-slope projections to 2030 represent historical-rate extrapolations rather than dynamical climate forecasts.
* **Modelled Road Access (`OSRM`):** Among 15 modelled OSRM driving routes to nearest EV chargers, road-to-straight-line distance ratios ranged from **1.08 to 7.15**, illustrating how mountainous and coastal topography amplifies physical travel distances beyond straight-line Haversine estimates (Project OSRM, 2026).

---

## 5. Discussion & Management Implications

### 5.1 Synthesis of Cross-Domain Spatial Patterns

Integrating climate reanalysis, visitor-demand proxies and electromobility infrastructure across 188 Greek heritage entities reveals a **spatial inverse pattern** between thermal exposure and charging accessibility:

* **Metropolitan Heat vs. Mobility Trade-Off:** Museums and monuments in Athens and Central Macedonia (Thessaloniki, Veroia and Derveni) benefit from dense urban EV networks (`0.98 km` mean distance for museums) yet endure prolonged heatwave exposure (`39.39` mean days `≥35°C`) amplified by Urban Heat Island retention and inland basin topography.
* **Insular & Rural Mobility Bottlenecks:** Coastal and island archaeological sites experience fewer extreme heatwave days (`29.18` mean days `≥35°C`) due to maritime moderation but face substantial last-mile EV gaps (`3.61 km` overall mean, rising to `24.72 km` across the seven isolated entities in Archetype B). Moreover, OSRM routing demonstrates that rugged terrain and island road networks multiply straight-line distances by up to **7.15×**, showing that Euclidean or Haversine proximity overstates practical EV access outside urban hubs (Project OSRM, 2026).

---

---

### 5.2 Archetype-Based Policy & Planning Implications

Although exploratory and descriptive rather than causal, segmenting heritage assets into four operational profiles provides a structured decision-support framework for heritage managers, municipal planners and sustainable tourism authorities (OECD, 2025; Vardopoulos et al., 2026):

1. **Thermal Adaptation & Energy Resilience (Archetype C — 112 Entities):** Across inland and urban-basin corridors experiencing frequent heatwaves (`50.53` mean days `≥35°C`) alongside established EV proximity (`1.35 km`), interventions should prioritize thermal management—reversible UV-filtering shade canopies, hydration or misting stations and shifted morning/evening visiting hours at open-air monuments, paired with HVAC cooling resilience at urban museums (Interreg Euro-MED, 2024–2026; Polydoros et al., 2024).
2. **Targeted Electromobility Expansion (Archetype B — 7 Entities):** For isolated island and rural sites (`24.72 km` mean charger distance) attracting strong summer visitation (`17,436` mean peak monthly visitors), transport planners should prioritize fast-charging (`DC`) deployment at regional hubs and dedicated electric shuttle links from ports or town centers (ITF / OECD, 2024; Zouridaki, 2024).
3. **Integrated Carrying-Capacity Governance (Archetype A — Parthenon Outlier):** Combining extreme seasonal demand (`132,121` peak monthly visitors) with high urban heat exposure (`38` days `≥35°C`), the Parthenon requires dynamic timed-entry caps paired with real-time heat-index visitor advisories (UNESCO World Heritage Centre, 2025).
4. **Preventive Monitoring & Load Balancing (Archetype D — 68 Entities):** Coastal and urban hubs with low extreme heat exposure (`7.40` mean days) and moderate EV access (`2.50 km`) face lower multi-stressor pressure and can serve as alternative destinations to relieve peak-summer crowding at overheated inland hotspots (Tsiotas et al., 2021).

---

### 5.3 Linked-Data & Statistical Insights from the UNESCO Comparison

The statistically inconclusive UNESCO comparison (`RQ2`) highlights both a distributional artifact and an ontological nuance in cultural heritage linked data:

* **Metropolitan Skewness vs. Non-Parametric Robustness:** Parametric mean testing (`Welch’s t-test`, $p = 1.33 \times 10^{-13}$) suggests a large charging advantage for non-UNESCO sites (`210.27` vs. `9.33` chargers within $5\text{ km}$), but this average is skewed by central Athens museums where local density exceeds `600` connectors. Rank-based testing (`Mann–Whitney U`, $p = 0.16217$) shows no significant gap, confirming the necessity of dual parametric and non-parametric evaluation in spatial heritage analytics.
* **Wikidata Granularity & World Heritage Hierarchies:** Only **3 entities** in the deduplicated frame carried direct `P1435 = Q9259` (World Heritage Site) statements because Wikidata often attaches UNESCO status to overarching serial properties or complexes (e.g., *Acropolis of Athens*) rather than constituent monuments (e.g., *Parthenon*). Future linked-data pipelines should traverse part-of (`P361`) and heritage-designation (`P1435`) property paths to capture sub-monument designations.

---

### 5.4 Methodological & Modeling Reflections

* **Interpretability vs. Silhouette Optimality (`RQ4`):** Although $k = 6$ yielded a slightly higher Silhouette score (`0.4199` vs. `0.4001` for $k = 4$), retaining $k = 4$ (seed-stable at $\text{ARI} = 1.000$) prevents fragmenting small rural cohorts and aligns directly with four actionable management regimes.
* **Heuristic Risk Screening (`RQ3`):** The multiplicative `mismatch_score` (`0.373` for the Parthenon) acts as an exploratory screening heuristic rather than a calibrated physical vulnerability index; high rank stability under `60/40` and `40/60` weight perturbations ($\rho > 0.95$) confirms consistent prioritization across reasonable weighting choices.
* **Multiple-Testing Sensitivity in Heat Trends:** Divergence between Benjamini–Hochberg FDR (`8 of 10` significant) and strict Bonferroni correction (`0 of 10` significant) underscores the importance of reporting multiple-testing thresholds transparently when analyzing short 11-year meteorological series (`2015–2025`).

---

## 6. Methodological Limitations, Future Work & Conclusion

### 6.1 Methodological Limitations

Because this study is an exploratory multi-source integration framework, its findings must be interpreted alongside six methodological constraints:

1. **Sitelink-Weighted Visitor Proxies:** Official ELSTAT SCI21 tables report aggregate monthly admissions by typology rather than individual counts for all 188 heritage entities (ELSTAT, 2026). Disaggregating 2025 annual and August totals via Wikidata sitelink shares captures relative cultural prominence rather than observed turnstile headcounts.
2. **Small UNESCO Sample Size ($n = 3$):** Only three deduplicated entities carried direct `P1435 = Q9259` World Heritage statements in Wikidata, reducing statistical power and yielding inconclusive charger-density comparisons across parametric and non-parametric tests.
3. **Heuristic Risk Scoring & Cluster Selection:** The multiplicative `mismatch_score` (`0.373` for the Parthenon) is an exploratory min–max screening heuristic rather than an empirically calibrated vulnerability index. Similarly, $k = 4$ K-Means clustering was retained for policy interpretability over $k = 6$, which achieved a slightly higher Silhouette score (`0.4199` vs. `0.4001`).
4. **Unarchived Upstream Ingestion Artifacts:** The exact raw SPARQL query text and upstream normalization formula for the legacy `estimated_annual_visitor_pressure` field were not preserved; consequently, `src/wikidata_heritage_query.sparql` serves as a provenance record and the legacy pressure column is excluded from all inferential tests.
5. **Linear Climate Extrapolations Without Forecast Uncertainty:** While 8 of 10 Mann–Kendall heatwave trends (`2015–2025`) remain significant under Benjamini–Hochberg FDR correction ($q < 0.05$), none survive strict Bonferroni correction and 2030 values represent linear Sen’s-slope extrapolations rather than dynamical CMIP6 climate projections.
6. **Static EV Registry & Free-Flow Routing Snapshots:** `M.Y.F.A.H.` coordinates reflect static station locations without real-time occupancy or fast-charging power tiers (Ministry of Infrastructure and Transport, 2026), while OSRM detour ratios (`1.08–7.15`) reflect modelled free-flow driving rather than live summer traffic (Project OSRM, 2026).

---

### 6.2 Future Research Directions

Building on this reproducible baseline, four concrete extensions can strengthen causal inference and operational planning:

1. **Empirical Site Admissions & Monthly Digital Attention:** Replace static sitelink weights with monument-level e-ticket admissions where published by the Hellenic Ministry of Culture alongside monthly `Wikimedia Pageviews API` time series (`2024–2026`) to capture site-specific seasonal dynamics.
2. **Physiological Thermal Comfort Modeling:** Combine `NASA POWER` daily temperature and relative humidity (`RH2M`) to compute apparent Heat Index and Wet-Bulb Globe Temperature (`WBGT`) proxies (NASA Langley Research Center, 2026), separating direct outdoor radiant stress at archaeological sites from indoor cooling loads at museums.
3. **Dynamic EV Charger Utilization & Capacity:** Ingest 10-minute dynamic OCPI status logs and connector `kW` ratings from `M.Y.F.A.H.` across peak summer weekends to model charger congestion alongside physical distance (Ministry of Infrastructure and Transport, 2026).
4. **Hierarchical Linked-Data Traversal:** Expand Wikidata SPARQL queries across `part-of` (`P361`) and `heritage designation` (`P1435`) property paths so individual monuments within serial World Heritage complexes are comprehensively classified.

---

### 6.3 Conclusion

This exploratory study demonstrates that climate exposure, seasonal tourism demand and electromobility infrastructure intersect unevenly across Greece’s cultural heritage landscape. While urban museums and metropolitan basins endure significantly higher extreme heatwave counts (`39.39` vs. `29.18` mean days `≥35°C`) alongside dense EV charging access (`0.98 km`), outdoor archaeological sites face a pronounced last-mile charging gap (`3.61 km` overall and `24.72 km` across isolated insular/rural hubs), with the Parthenon (`mismatch_score = 0.373`) emerging as a distinct outlier requiring integrated crowd-and-heat governance. By archiving a deduplicated 188-entity geospatial dataset, reproducible Python code and interactive visualizations under a `CC BY 4.0` license, this work provides a transparent empirical foundation for future climate-adaptive heritage and sustainable mobility planning.

---


## References

* **Anselin, L. (1995).** Local Indicators of Spatial Association—LISA. *Geographical Analysis*, 27(2), 93–115. https://doi.org
* **Hellenic Statistical Authority (ELSTAT). (2026).** *Survey on Museums and Archaeological Sites Attendance* (Publication Code: SCI21, July 2026 release). https://statistics.gr
* **International Transport Forum (ITF / OECD). (2024).** *Advancing Sustainable Mobility in Greece: Promoting the Uptake of Electric Vehicles*. Paris: OECD Publishing. https://itf-oecd.org
* **Interreg Euro-MED. (2024).** *Dialogue4Tourism White Paper: Tourism and Climate Adaptation*. https://interreg-euro-med.eu
* **Interreg Euro-MED. (2024–2026).** *COOL NOONS: Rethinking Tourism in Mediterranean Cities Facing Extreme Heat*. https://interreg-euro-med.eu
* **Interreg Euro-MED. (2026).** *HERIT ADAPT: Advancing Climate-Resilient Cultural Heritage Management*. https://interreg-euro-med.eu
* **Kapsomenakis, J., Douvis, C., Poupkou, A., Zerefos, S., Solomos, S., Stavraka, T., Melis, N. S., Kyriakidis, E., Kremlis, G., & Zerefos, C. (2022).** Climate change threats to cultural and natural heritage UNESCO sites in the Mediterranean. *Environment, Development and Sustainability*, 25, 14519–14544. https://doi.org
* **Ministry of Infrastructure and Transport (Greece). (2026).** *Registry of Electromobility Infrastructure and Market Operators (M.Y.F.A.H.)* via `data.gov.gr`. https://data.gov.gr
* **NASA Langley Research Center (LaRC). (2026).** *POWER Project — Daily Reanalysis Data*. https://nasa.gov
* **OECD. (2025).** *Strengthening the Evidence Base for a Sustainable Tourism Future in Greece*. Paris: OECD Publishing. https://oecd.org
* **Polydoros, A., et al. (2024).** Assessing the risks of climate change for cultural heritage in Greece. *18th Plinius Conference on Mediterranean Risks* (`Plinius18-86`). https://copernicus.org
* **Project OSRM. (2026).** *Open Source Routing Machine — Public Driving Route API*. https://project-osrm.org
* **Tsiotas, D., Niavis, S., & Belias, D. (2021).** Overtourism and Tourism Carrying Capacity: A Regional Perspective for Greece. In *Strategic Innovative Marketing and Tourism* (pp. 129–138). Springer. https://doi.org
* **UNESCO World Heritage Centre. (2025).** *Climate Change in Mediterranean World Heritage Cities*. Paris: UNESCO. https://unesco.org
* **Vardopoulos, I., et al. (2026).** Climate Change’s Impact on Cultural Heritage and Its Relevance for Land Administration and Geospatial Management: The Case of Greece. *Heritage*, 9(10), 397. https://doi.org
* **Zouridaki, M. (2024).** Cultural Routes Through the Perspective of Sustainable Mobility: A Critical Literature Review. *International Journal of Tourism Research*, 26(5), e2756. https://doi.org
