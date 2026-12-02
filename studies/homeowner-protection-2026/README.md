# Who protects homeowners from bad contractors? A 50-state review of the law (2026)

SquareCosts Research Team, Colchis Lab LLC. Reviewed by Gigi Kotrikadze, co-founder.
Law as read on December 1-2, 2026. Also published at [squarecosts.com/blog/contractor-laws-by-state/](https://squarecosts.com/blog/contractor-laws-by-state/).

## The short version

We read the statutes and regulations of all 50 states and the District of Columbia and asked one question: when a homeowner hires a contractor to repair or remodel an existing home, which of seven basic protections does state law guarantee?

- **No state has all seven.** California has the most (6). The median state has 2.
- **About 1 in 3 Americans (33%) live in the 15 states with no statewide licence or registration for general or remodeling contractors.** They include Texas, New York, Illinois, Ohio and Colorado. Some cities and counties fill the gap; the state does not.
- **Only 21 states require a licence with an exam or required pre-licence course** for remodeling work. Another 15 require registration only, or a licence only for large jobs.
- **73% of Americans live in a state with no recovery fund** that pays homeowners when a contractor takes the money and a court judgment cannot be collected. 12 states have one.
- **42 states set no limit on deposits** and do not require them to be held in escrow or a trust account.
- **Storm repair is the fastest-moving area.** 25 states now let homeowners cancel a storm or insurance-funded repair contract after the insurer denies the claim, or give a longer storm cooling-off period. Recent additions: North Carolina (2024), Florida (2025), Arizona (2026). Wisconsin's 2025 Act 230 takes effect December 1, 2026.
- **Kansas and New Hampshire score 0.** Ohio, Idaho, Iowa, Louisiana and Montana score 0.5. Texas, the second most populous state, scores 1.

## The seven protections

| # | Protection | What earns the point |
|---|---|---|
| 1 | Licence | Statewide licence with an exam or required pre-licence course for remodeling contractors. Half point: registration only, or a licence only for jobs over $10,000. |
| 2 | Written contract | State law requires a written home-improvement contract. Half point: only for jobs over $10,000. |
| 3 | Deposit protection | Statute caps the down payment, or requires deposits to be held in escrow or a trust account, or bonded. |
| 4 | Recovery fund | A state fund currently pays homeowners who cannot collect from a contractor. |
| 5 | Storm-repair cancel right | Homeowner may cancel an insurance-funded storm or roofing repair contract after the insurer denies the claim, or a storm-specific cooling-off longer than 3 days. |
| 6 | Contractor bond | A surety bond is required of general or remodeling contractors statewide. |
| 7 | Longer cooling-off | A door-to-door cancel period longer than the federal 3 business days (for everyone or for seniors). |

Score = sum of points, 0 to 7.

## Ranking

| Rank | State | Score |
|---|---|---|
| 1 | California | 6 |
| 2 | Arizona, Maryland, Nevada | 5 |
| 5 | Massachusetts, Minnesota | 4 |
| 7 | Alabama, Alaska, Florida, Hawaii, New York, Oregon, South Carolina, Virginia, West Virginia | 3 |
| 16 | Connecticut, District of Columbia, North Carolina, North Dakota, Pennsylvania, Vermont, Washington, Wisconsin | 2.5 |
| 24 | Arkansas, Georgia, Illinois, Indiana, Maine, Michigan, Mississippi, New Mexico, Rhode Island, Utah | 2 |
| 34 | Nebraska, New Jersey, Tennessee | 1.5 |
| 37 | Colorado, Delaware, Kentucky, Missouri, Oklahoma, South Dakota, Texas, Wyoming | 1 |
| 45 | Idaho, Iowa, Louisiana, Montana, Ohio | 0.5 |
| 50 | Kansas, New Hampshire | 0 |

![Map: score by state](charts/map-score.png)

Charts: `charts/map-score.png`, `charts/matrix.png`, `charts/protections-count.png` (SVG versions alongside). PDF: `homeowner-protection-study-2026.pdf`. Full matrix with a source for every cell: `homeowner-protection-index-2026.csv`. One paragraph per state: `local-angles.md`.

## How many states have each protection

| Protection | States (full point) | Share of US residents |
|---|---|---|
| Storm-repair cancel right | 25 | 58% |
| Written contract | 23 (+1 half) | 51% |
| Competency licence | 21 (+15 half) | 45% |
| Recovery fund | 12 | 27% |
| Deposit protection | 9 | 36% |
| Contractor bond | 9 | 21% |
| Cooling-off longer than 3 days | 4 | 14% |

Population: US Census Bureau, Vintage 2025 state estimates (July 1, 2025).

## What the findings mean for a homeowner

1. Where you live decides how much the law does for you. A homeowner in California or Maryland can check a state licence, gets a written contract by law, and has a deposit limit. A homeowner in Kansas or New Hampshire gets none of these from the state.
2. In 15 states, "licensed" may mean nothing at the state level. Ask which city or county licence the contractor holds, and check it.
3. In 39 states there is no state fund to fall back on. A large deposit to an unbonded contractor is the main way homeowners lose money. Where the law sets no deposit limit, keep the deposit small and pay as work is done.
4. After a storm, ask whether your state lets you cancel when the insurer says no. In 26 states it does not.

## Method

- Statewide law only: statutes and regulations in force on December 2, 2026. City and county rules (for example New York City, Chicago, Johnson County, Kansas) are noted but not scored.
- "No source, no point." Each point is backed by an official statute, regulation or state agency page. Secondary sources were used only to find the law.
- A 0 means we searched the state code and agency pages and found nothing. It is the weakest claim in the study. We will correct any cell when shown the statute.
- Two cells for Mississippi and Rhode Island (bond) and two for Louisiana (written contract, storm right) remain marked "verify" in the data and are not used in any headline.
- Independent second reading: the lowest-scoring nine states and the 13 largest or top-ranked states were re-checked separately. That changed five cells (Ohio contract to 0.5; Michigan contract to 1; California and New York storm right to 1; Ohio's other cells and Kansas confirmed).
- Robustness: scoring the licence as 0/1 (registration counts) or dropping the storm item does not change the top five or the bottom three (Kansas, New Hampshire, Ohio). Both alternative scores are in the CSV.

## Limits

- The count is unweighted. A licence and a longer cooling-off period are not equal for every homeowner. We publish the full matrix so anyone can weight it.
- Law on paper is not enforcement. We do not measure complaint handling, licence-board budgets or fund balances. Utah's fund, depleted in 2026, scores 0.
- Thresholds vary widely (California licence from $1,000 of work; North Carolina from $40,000). The CSV records each threshold.
- Laws change. Pending bills (Ohio HB 769, Maryland HB 1351) are not counted.
- This is not legal advice.

## Data and licence

Data and charts: CC BY 4.0. Please credit "SquareCosts Research Team (squarecosts.com)".
Questions or corrections: info@squarecosts.com, or open an issue in this repository.

## CSV columns
`rank`, `state`, `state_name`, `score` (0-7), then one column per protection (`license`, `written_contract`, `deposit_protection`, `recovery_fund`, `storm_cancel_right`, `contractor_bond`, `longer_cooling_off`; 1 = in state law, 0.5 = partial, 0 = not found), `license_note`, `license_threshold`, `score_alt_license_binary` and `score_alt_no_storm` (robustness scores), `to_verify` (cells not yet confirmed; not used in headlines), `notes`, `sources` (URLs separated by ` ; `).

## How to cite
SquareCosts Research Team (2026). *Who protects homeowners from bad contractors? A 50-state review of the law.* In SquareCosts Open Data (Version 1.1.0). Colchis Lab LLC. https://doi.org/10.5281/zenodo.24744752
