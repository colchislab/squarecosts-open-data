# SquareCosts Open Data: US residential construction rules, permit offices and housing stock

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24744752.svg)](https://doi.org/10.5281/zenodo.24744752) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

An open, source-linked dataset about the rules and conditions that shape the cost of home construction and renovation
in the 50 US states and Washington, DC. Every row points to an official source (statute, regulation, state agency,
city building department or federal dataset) and carries the date it was last checked.

Published by the **SquareCosts Research Team** ([squarecosts.com](https://squarecosts.com), free construction and renovation
cost calculators) at [Colchis Lab](https://colchislab.com) (Colchis Lab LLC, Tbilisi, Georgia), a web development and
data studio. Contact: Gigi Kotrikadze (co-founder).

- Version: 1.2.1 (2026-12-27: corrects eight states in the homeowner-protection study and twelve rows of the construction rules; details in the study's [Corrections section](studies/homeowner-protection-2026/README.md#corrections)). Earlier: 1.2.0 (2026-12-18) added state housing stock from the Census ACS 2025 1-year release; the ACS 2024 file stays for comparison; 1.1.0 (2026-12-02) added the homeowner-protection study
- License: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- Coverage: 50 states + DC, plus a small federal layer

## Files

| File | Rows | What it holds |
|---|---|---|
| `data/us-state-construction-rules.csv` | 274 | Contractor licensing thresholds and boards, residential and energy code editions, owner-builder and permit rules, sales tax treatment of construction work, home-improvement contract and cancellation rules, recovery funds, design climate values (frost depth, snow, wind, seismic, ice barrier) by state, plus 4 federal rules |
| `data/us-city-permit-offices.csv` | 351 | Building permit office for US places with 100,000+ people (ACS 2024 5-year) and every state capital: official URL, extra official pages, residential code edition where the city states it, local notes |
| `data/us-state-housing-stock-acs2025.csv` | 51 | **Current.** Housing stock by state from the Census American Community Survey 2025 1-year (released 2026-10-29), same columns as the 2024 file |
| `data/us-state-housing-stock-acs2024.csv` | 51 | Previous vintage, kept unchanged for comparison. Housing stock by state from the Census American Community Survey 2024 1-year: median year built, median home value, owner share, share of homes built before 1980, before 1940 and after 2000, detached and mobile-home share, main heating fuel |
| `data/us-state-hazard-ratings-fema-nri-2025.csv` | 51 | FEMA National Risk Index (December 2025 release): expected annual loss rating and expected annual building loss (million USD) by hazard: hail, hurricane, tornado, strong wind, winter weather, ice storm, cold wave, heat wave, wildfire, earthquake, coastal and inland flooding |

## Studies

### Who protects homeowners from bad contractors? A 50-state review of the law (2026)
A ranking of all 50 states and DC on seven protections that state law gives homeowners who hire a remodeling or repair
contractor: competency license, written contract, deposit protection, recovery fund, storm-repair cancel right, contractor
bond and a door-to-door cancel period longer than 3 days. Every state row links to the statutes and state agency pages behind it.
No state has all seven; California has 6; Kansas and New Hampshire have 0. About 1 in 3 Americans live in a state with no
statewide license or registration for general or remodeling contractors.

- Report: [`studies/homeowner-protection-2026/`](studies/homeowner-protection-2026/) (also as PDF)
- Data: [`homeowner-protection-index-2026.csv`](studies/homeowner-protection-2026/homeowner-protection-index-2026.csv) (51 rows)
- On the web: [squarecosts.com/blog/contractor-laws-by-state/](https://squarecosts.com/blog/contractor-laws-by-state/)

[![Map: how many of 7 homeowner protections each state has](studies/homeowner-protection-2026/charts/map-score.png)](studies/homeowner-protection-2026/)

## Columns

### us-state-construction-rules.csv
| Column | Meaning |
|---|---|
| `id` | Stable row id (`<region>-<number>`) |
| `region`, `region_name` | Two-letter state code (or `US` for federal rules) and name |
| `category` | Licensing, Codes, Permits, Taxes, Consumer protection, Design climate |
| `topic` | Short topic name |
| `fact` | The rule in plain English, with statute or rule numbers in brackets |
| `sources` | Official URLs, separated by ` ; ` |
| `how_to_read` | Where in the source the fact sits (section, table), when useful |
| `changes_when` | What changes it (law change, code adoption cycle, rulemaking) |
| `last_checked` | Date the source was last read (YYYY-MM-DD) |

### us-city-permit-offices.csv
`state`, `state_name`, `city`, `state_capital` (yes/no), `population_thousands` (ACS 2024 5-year; "under 100" for small capitals),
`permit_office_url`, `other_official_urls`, `permit_office_notes`, `residential_code_edition` (only where the city states it),
`local_notes`, `last_checked`.

### us-state-housing-stock-acs2025.csv and us-state-housing-stock-acs2024.csv
Source for 2025: Census Bureau table-based summary files (`https://www2.census.gov/programs-surveys/acs/summary_file/2025/table-based-SF/data/1YRData/acsdt1y2025-<table>.dat`), downloaded 2026-12-18. The same script first reproduced the 2024 file exactly from the 2024 summary files, then was run on 2025. Puerto Rico is not included. Rounded to 0.1.

`state`, `state_name`, `median_year_built` (B25035), `median_home_value` (USD, B25077), `owner_pct` (B25003),
`pre1980_pct`, `pre1940_pct`, `post2000_pct` (B25034), `detached_pct`, `mobile_pct` (B25024),
`heat_gas_pct`, `heat_elec_pct`, `heat_oil_pct`, `heat_propane_pct` (B25040). Percentages are shares of occupied or total
housing units as defined by each ACS table.

### us-state-hazard-ratings-fema-nri-2025.csv
`state`, then for each hazard `<hazard>_rating` (FEMA rating relative to all states: Very Low to Very High, or "Not Applicable /
Insufficient Data") and `<hazard>_bldg_loss_musd` (expected annual building loss, million USD, rounded), and `overall_eal_rating`.
A rating is a relative measure of expected loss, not a forecast.

## Method

1. **Source first.** For each state we keep a source map: for every topic, the official page, how to read it, how often it
   changes and when we last checked it. A fact enters the dataset only if it has an official source ("no source, no fact").
2. **Stable rules only.** The rules file holds things that change by law, rulemaking or code adoption, not by market:
   licensing thresholds, code editions, tax treatment, contract rules, design climate values. Prices, wages, fees and tax
   rates are left out on purpose because they change too often to publish as a static file.
3. **Primary sources.** Statutes and regulations (state legislature sites, Cornell LII, Justia for statute text), state
   licensing boards, revenue departments, attorney general consumer pages, city building departments, the DOE Building Energy
   Codes Program, FEMA and the Census Bureau (ACS 2024 via the Census Reporter API; ACS 2025 from the Bureau's own table-based summary files).
4. **Open items left out.** Anything we could not confirm against an official text on the check date (marked "to confirm" or
   "to read" in our working notes) is not in this release. Coverage therefore differs by state; it will grow in later versions.
5. **Design climate values** come from local building departments' IRC Table R301.2(1) sheets or state rules. They are
   examples for named cities and counties, not statewide values, unless the row says the state sets them.

## Limits

- This is research, not legal advice. Laws change; check the linked source before you rely on a row.
- City rows link to the permit office; local fees and timelines are not included.
- Federal and state energy rebate programs (IRA HOMES/HEAR) change monthly and are not included. The federal 25C, 25D and
  45L credits have ended (see the `US` rows).

## How to cite

SquareCosts Research Team (2026). *SquareCosts Open Data: US residential construction rules, permit offices and housing stock*
(Version 1.2.1) [Data set]. Colchis Lab LLC. Zenodo. https://doi.org/10.5281/zenodo.24744752

To cite all versions (always resolves to the latest), use the concept DOI
[10.5281/zenodo.24744752](https://doi.org/10.5281/zenodo.24744752).

## Related

- [Colchis Lab](https://colchislab.com): the studio that builds and maintains SquareCosts and this dataset.
- [SquareCosts](https://squarecosts.com): construction and renovation cost calculators for the US, Canada and Australia,
  which use these rules on state pages.
- [colchislab/squarecosts-calculators](https://github.com/colchislab/squarecosts-calculators): embeddable calculators and
  regional material price factors (CC BY 4.0).

Corrections are welcome: open an issue with the row `id` and the official source.
