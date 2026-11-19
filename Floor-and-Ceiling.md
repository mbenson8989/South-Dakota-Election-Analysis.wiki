> **\*2026 ballots cast come from the SD Secretary of State results site, which still labels them unofficial.** 2026 governor vote counts are certified (SD State Canvass Board, Nov 10, 2026). Governor race unless a page says otherwise. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. Registration is **active** registered voters by party (SOS reports of Nov 8, 2022 and Nov 3, 2026). These pages measure a pattern; they make no claim about intent, fraud or cause.

## How to read floor and ceiling counties

Look for the pattern at both ends. The **floor** is the most Republican baseline: counties whose Democratic base is too small for the pattern to show. The **ceiling** is the heavily Democratic end: counties already near the top with little room to move, plus the counties with the largest ΔG. Floor and ceiling are the edges that define where the middle band of 29 counties sits (see [Reverse Math](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Reverse-Math#step-4-the-band)).

## Terminology

- **Floor counties (ranch 7):** Harding, Haakon, Campbell, Jones, Perkins, McPherson, Douglas. Each has a 2022 Democratic active-registration share under 14% (rank by lowest 2022 Dem registration share: Harding #1, Haakon #2, Campbell #3, Jones #4, Perkins #9, McPherson #6, Douglas #5; Potter also falls inside the lowest seven and is not a ranch county in this framework). Harding is the most Republican baseline (2022 Democratic vote share 4.83%).
- **Lowest-2022-surplus floor set (forward-surplus run):** Aurora, Charles Mix, Miner, Gregory, Ziebach: the five most negative 2022 gaps. This is a different set from the ranch 7; Miner is also a top-5 ΔG county.
- **Lowest ΔG in the state:** Hughes (-0.99), a vote-center county, not a ranch county.
- **Ceiling counties (reservation 2):** Oglala Lakota and Todd, the two reservation counties named in Morissa's framework (2022 Democratic active-registration share 67.24% and 62.37%; rank by highest share: Oglala Lakota #1, Todd #3; Buffalo (62.95%) ranks above Todd).
- **Highest-ΔG ceiling counties:** Moody +11.28, Roberts +10.44, Buffalo +10.30, Miner +9.07, Union +9.00. Moody is the single ceiling county (highest ΔG).
- **Non-loss county:** Lincoln, the only county that gained active registered Democrats (raw numbers only; no residual step).

## Floor detail: ranch 7

| County | Population | Dem reg share 2022 (%) | Gap 2022 | Gap 2026 | ΔG | Active Dem reg 2022 → 2026 | Dem gov votes 2022 → 2026 |
|---|---|---|---|---|---|---|---|
| Douglas | 2,888 | 11.37 | +1.23 | +2.69 | +1.45 | 242 → 175 | 188 → 140 |
| Perkins | 2,853 | 13.43 | -0.70 | +2.75 | +3.45 | 284 → 226 | 177 → 170 |
| McPherson | 2,347 | 12.43 | +2.55 | +4.26 | +1.71 | 216 → 157 | 167 → 137 |
| Haakon | 1,802 | 9.35 | -1.14 | +2.52 | +3.65 | 130 → 104 | 82 → 85 |
| Campbell | 1,377 | 9.40 | +4.34 | +4.87 | +0.53 | 106 → 91 | 93 → 80 |
| Harding | 1,331 | 7.40 | -2.57 | -0.50 | +2.07 | 73 → 55 | 33 → 33 |
| Jones | 913 | 10.41 | +2.98 | +2.52 | -0.47 | 69 → 52 | 64 → 49 |

## Ceiling detail

| County | Population | Dem reg share 2022 (%) | Gap 2022 | Gap 2026 | ΔG | Active Dem reg 2022 → 2026 | Dem gov votes 2022 → 2026 |
|---|---|---|---|---|---|---|---|
| Union | 17,402 | 20.35 | +6.71 | +15.72 | +9.00 | 2,492 → 2,157 | 1,848 → 1,920 |
| Oglala Lakota | 13,338 | 67.24 | +18.71 | +19.53 | +0.82 | 5,360 → 5,060 | 2,172 → 1,901 |
| Roberts | 10,255 | 42.29 | -5.68 | +4.76 | +10.44 | 2,613 → 2,187 | 1,315 → 1,216 |
| Todd | 8,863 | 62.37 | +11.87 | +15.78 | +3.91 | 2,849 → 2,620 | 1,444 → 1,244 |
| Moody | 6,632 | 33.13 | +0.70 | +11.98 | +11.28 | 1,379 → 1,217 | 910 → 979 |
| Miner | 2,281 | 30.48 | -6.43 | +2.65 | +9.07 | 481 → 375 | 248 → 240 |
| Buffalo | 1,802 | 62.95 | -5.03 | +5.28 | +10.30 | 581 → 516 | 234 → 241 |

## South Dakota constants (forward surplus fit)

S = m × (D ÷ 100) + b, where S = gap (points) and D = Democratic active-registration share (%), ordinary least squares across the 66 counties.

| Year | m | b | R² | Residual SD (pts) |
|---|---|---|---|---|
| 2022 | -6.75 (95% CI -19.72 to +6.22) | +4.61 (95% CI +0.85 to +8.38) | 0.017 | 6.83 |
| 2026 | +3.70 (95% CI -8.38 to +15.78) | +6.88 (95% CI +3.87 to +9.88) | 0.006 | 6.09 |
| Change: ΔG on 2022 D | +8.27 (95% CI +3.44 to +13.11) | +2.67 (95% CI +1.26 to +4.07) | 0.154 | 2.55 |

The fit is weak: registration share explains about 1–2% of the county-to-county differences in the gap (24% of counties within ±2 points of the 2022 line, 15% in 2026). The change fit is the only significant slope, and it leans on Oglala Lakota.

### Regional constants: NE / IA / KS comparison

Labeled comparison only: each state's constants are fitted the same way from that state's own county files.

| State | 2022 m | 2022 b | 2026 m | 2026 b |
|---|---|---|---|---|
| Nebraska | -13.08 | +3.02 | +27.25 | +3.19 |
| Iowa | +21.26 | -0.95 | +33.49 | +16.14 |
| Kansas | +40.16 | +11.10 | +67.60 | +6.30 |
| **South Dakota** | **-6.75** | **+4.61** | **+3.70** | **+6.88** |

**Flag:** South Dakota's 2026 slope sits outside the neighbor band, 23.5 points below the lowest neighbor value (about 3.9 South Dakota standard errors); the confidence intervals do not overlap. South Dakota's 2022 slope and both intercepts fall inside the band. Definitions differ by state: South Dakota uses active registration; Nebraska and Kansas use all registered voters; Iowa uses active + inactive; Kansas uses governor votes because it posts no 2026 county ballots-cast figure; Nebraska and Kansas 2026 results were unofficial when fitted.

## Counties to narrow out

| County or group | Reason |
|---|---|
| Ranch 7 (Harding, Haakon, Campbell, Jones, Perkins, McPherson, Douglas) | Floor: Democratic base too small for the pattern to appear (2022 Dem registration share under 14%). |
| Oglala Lakota, Todd | Ceiling: heavily Democratic registration, little room to move. Also the two most influential counties in every fit (Cook's distance above 4/n). |
| Minnehaha | Precincts 0416 and 0516 governor tallies far below the Senate tallies (32 vs 659; 23 vs 212). Also 67% of the in-band implied-vote total. |
| Pennington | Precinct AW governor tally far below the Senate tally (142 vs 1,149). |
| Buffalo, Clay, Ziebach | High influence (Cook's distance above 4/n) in the 2022, 2026 or change fit. |
| Lincoln | Non-loss county (gained registered Democrats): raw numbers only, no residual step. |

![Ceiling counties: the five highest-ΔG counties and the two reservation counties, in population order. The reservation counties sit well below the top five.](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/SD_ceiling_counties_deltaG_by_population.png)

*Ceiling counties: the five highest-ΔG counties and the two reservation counties, in population order. The reservation counties sit well below the top five.*

![ΔG for all 66 counties, largest population to smallest. Ranch floor counties are green, reservation ceiling counties purple, the top five ΔG orange.](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/SD_deltaG_by_county_population_order.png)

*ΔG for all 66 counties, largest population to smallest. Ranch floor counties are green, reservation ceiling counties purple, the top five ΔG orange.*

---
**Related:** [Reverse Math](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Reverse-Math) · [Graphs](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Graphs) · [Locked South Dakota Formula](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Locked-South-Dakota-Formula) · [Home](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Home)
