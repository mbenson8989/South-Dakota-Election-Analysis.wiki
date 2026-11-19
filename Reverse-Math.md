# Reverse Math

> **\*2026 ballots cast come from the SD Secretary of State results site, which still labels them unofficial.** 2026 governor vote counts are certified (SD State Canvass Board, Nov 10, 2026). Governor race unless a page says otherwise. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. Registration is **active** registered voters by party (SOS reports of Nov 8, 2022 and Nov 3, 2026). These pages measure a pattern; they make no claim about intent, fraud or cause.

The same arithmetic used in the Cedar County audit work, applied to South Dakota's 66 counties. Same equation, different constant per state: South Dakota's numbers come only from South Dakota SOS files.

## Step 1: the locked gap

**gap = (Democratic votes ÷ total ballots cast) − (Democratic registered voters ÷ total registered voters)**, in percentage points. Positive gap = overage (Democratic share of ballots exceeds Democratic share of registration). Negative gap = shortfall. The gap itself has no turnout adjustment and no expected-value step.

**ΔG = gap 2026 − gap 2022.** Across the 66 counties: mean **+4.82**, median **+4.78**, range -0.99 (Hughes) to +11.28 (Moody).

## Step 2: the reverse-factoring step

This is a separate, labeled step on top of the locked gap. It takes the part of ΔG that comes from the drop in Democratic registration share out of ΔG:

- **Residual = ΔG − registration-share drop**, where registration-share drop = Dem reg share 2022 − Dem reg share 2026.
- Algebraically the residual equals **2026 Democratic vote share − 2022 Democratic vote share**. It is a benchmark, not proof.
- **Implied extra (offset) votes = residual × 2026 ballots cast ÷ 100.**

Worked example, Moody (the ceiling county): gap +0.70 → +11.98, ΔG +11.28; registration share 33.13% → 27.27% (drop 5.86); residual +11.28 − 5.86 = +5.43 (computed from unrounded shares); implied extra votes +5.43 × 2,494 ÷ 100 = **+135**\*.

## Step 3: South Dakota's constant

Fitting ΔG against the registration-share drop across all 66 counties gives **ΔG = +0.10 + 1.07 × registration-share drop** (slope SE 0.17, R² 0.37). A slope near 1 and an intercept near 0 mean that, on average, ΔG in South Dakota is about the registration-share drop plus a small vote-share change. This is South Dakota's own constant; do not carry another state's number over.

## Step 4: the band

ΔG band: **+4.0 to +7.9**. Counties inside the band: **29**; above it: **10**; below it: **27**.

| Group | Counties | Implied extra votes* (total) |
|---|---|---|
| In-band | 29 | +2,269 |
| Above band | 10 | +754 |
| Below band | 27 | -79 |
| Ranch 7 (floor; all below band) | 7 | -30 |
| All counties | 66 | +2,944 |

**Minnehaha caveat:** Minnehaha alone accounts for **+1,519** of the in-band **+2,269** (67%). Minnehaha also has two incomplete precincts (0416 and 0516), so the in-band total depends heavily on one county. Without Minnehaha, the other 28 in-band counties total +750.

### In-band 29 (population order)

| County | Population | Dem reg share 2022 → 2026 (%) | Reg-share drop (pts) | Gap 2022 | Gap 2026 | ΔG | Residual (pts) | 2026 ballots* | Implied extra votes* |
|---|---|---|---|---|---|---|---|---|---|
| Minnehaha | 212,691 | 28.22 → 24.83 | 3.39 | +15.95 | +21.57 | +5.62 | +2.24 | 67,931 | +1,519 |
| Brown | 37,561 | 30.98 → 24.15 | 6.84 | +5.48 | +11.64 | +6.16 | -0.68 | 12,177 | -82 |
| Codington | 29,562 | 23.47 → 18.29 | 5.18 | +5.50 | +12.89 | +7.39 | +2.22 | 10,012 | +222 |
| Yankton | 23,635 | 25.04 → 21.24 | 3.80 | +11.94 | +16.69 | +4.75 | +0.94 | 7,823 | +74 |
| Davison | 20,069 | 24.05 → 19.59 | 4.46 | +5.67 | +11.92 | +6.25 | +1.79 | 6,134 | +110 |
| Beadle | 19,624 | 27.72 → 21.72 | 6.00 | +1.21 | +7.60 | +6.39 | +0.39 | 4,868 | +19 |
| Clay | 15,031 | 35.70 → 32.20 | 3.50 | +18.02 | +22.28 | +4.26 | +0.76 | 4,128 | +31 |
| Lake | 10,993 | 26.55 → 21.80 | 4.75 | +7.67 | +12.19 | +4.52 | -0.23 | 4,483 | -10 |
| Turner | 9,314 | 20.79 → 16.70 | 4.09 | +2.77 | +8.67 | +5.91 | +1.82 | 3,283 | +60 |
| Charles Mix | 9,303 | 35.79 → 30.38 | 5.41 | -8.77 | -1.79 | +6.98 | +1.57 | 2,701 | +42 |
| Grant | 7,534 | 24.53 → 19.02 | 5.51 | +1.03 | +7.87 | +6.84 | +1.33 | 2,945 | +39 |
| Fall River | 7,467 | 15.15 → 12.07 | 3.09 | +8.04 | +13.25 | +5.21 | +2.12 | 3,322 | +71 |
| Hutchinson | 7,413 | 16.03 → 13.02 | 3.01 | +2.78 | +6.97 | +4.19 | +1.18 | 2,586 | +31 |
| Bon Homme | 7,244 | 24.75 → 19.52 | 5.23 | +0.36 | +5.23 | +4.87 | -0.36 | 2,166 | -8 |
| Hamlin | 6,900 | 15.07 → 11.60 | 3.47 | +4.81 | +9.63 | +4.82 | +1.34 | 2,266 | +30 |
| Spink | 6,155 | 26.54 → 20.18 | 6.36 | +1.72 | +7.73 | +6.01 | -0.36 | 2,290 | -8 |
| McCook | 5,964 | 21.89 → 17.64 | 4.25 | +2.38 | +10.11 | +7.73 | +3.49 | 2,202 | +77 |
| Tripp | 5,708 | 18.84 → 14.06 | 4.78 | -3.02 | +3.18 | +6.20 | +1.42 | 1,961 | +28 |
| Dewey | 5,419 | 56.40 → 50.50 | 5.90 | -2.39 | +2.85 | +5.24 | -0.66 | 1,297 | -9 |
| Kingsbury | 5,284 | 21.02 → 15.49 | 5.53 | +5.78 | +11.72 | +5.94 | +0.41 | 2,084 | +8 |
| Brule | 5,278 | 29.79 → 24.22 | 5.58 | -2.31 | +3.95 | +6.26 | +0.68 | 1,800 | +12 |
| Clark | 4,031 | 23.35 → 16.62 | 6.73 | -2.38 | +2.78 | +5.16 | -1.58 | 1,557 | -25 |
| Edmunds | 4,022 | 21.48 → 15.60 | 5.89 | -1.37 | +4.79 | +6.15 | +0.27 | 1,457 | +4 |
| Corson | 3,781 | 45.94 → 40.72 | 5.22 | -5.75 | +2.12 | +7.87 | +2.65 | 740 | +20 |
| Lyman | 3,694 | 32.55 → 27.65 | 4.90 | -2.24 | +2.57 | +4.81 | -0.09 | 1,135 | -1 |
| Hanson | 3,456 | 20.29 → 15.55 | 4.74 | +0.00 | +4.40 | +4.40 | -0.34 | 1,198 | -4 |
| Bennett | 3,307 | 39.77 → 36.08 | 3.68 | -4.42 | +1.77 | +6.18 | +2.50 | 856 | +21 |
| Jackson | 2,666 | 34.33 → 29.95 | 4.39 | -4.35 | +0.11 | +4.46 | +0.07 | 782 | +1 |
| Ziebach | 2,389 | 49.56 → 43.61 | 5.96 | -5.76 | -0.09 | +5.67 | -0.29 | 586 | -2 |

### Above band 10

| County | Population | Dem reg share 2022 → 2026 (%) | Reg-share drop (pts) | Gap 2022 | Gap 2026 | ΔG | Residual (pts) | 2026 ballots* | Implied extra votes* |
|---|---|---|---|---|---|---|---|---|---|
| Union | 17,402 | 20.35 → 16.99 | 3.36 | +6.71 | +15.72 | +9.00 | +5.64 | 5,870 | +331 |
| Roberts | 10,255 | 42.29 → 35.62 | 6.66 | -5.68 | +4.76 | +10.44 | +3.78 | 3,011 | +114 |
| Moody | 6,632 | 33.13 → 27.27 | 5.86 | +0.70 | +11.98 | +11.28 | +5.43 | 2,494 | +135 |
| Day | 5,484 | 35.88 → 28.46 | 7.42 | -1.53 | +6.69 | +8.22 | +0.80 | 2,290 | +18 |
| Deuel | 4,408 | 22.54 → 16.32 | 6.23 | +0.13 | +8.97 | +8.84 | +2.62 | 1,720 | +45 |
| Gregory | 4,037 | 24.85 → 18.48 | 6.37 | -5.91 | +2.11 | +8.02 | +1.65 | 1,598 | +26 |
| Aurora | 2,801 | 32.17 → 24.58 | 7.58 | -9.13 | -1.16 | +7.97 | +0.39 | 982 | +4 |
| Sanborn | 2,388 | 23.68 → 20.47 | 3.22 | -1.39 | +6.60 | +8.00 | +4.78 | 846 | +40 |
| Miner | 2,281 | 30.48 → 23.50 | 6.99 | -6.43 | +2.65 | +9.07 | +2.09 | 918 | +19 |
| Buffalo | 1,802 | 62.95 → 57.98 | 4.97 | -5.03 | +5.28 | +10.30 | +5.33 | 381 | +20 |

### Ranch 7 (floor)

| County | Population | Dem reg share 2022 → 2026 (%) | Reg-share drop (pts) | Gap 2022 | Gap 2026 | ΔG | Residual (pts) | 2026 ballots* | Implied extra votes* |
|---|---|---|---|---|---|---|---|---|---|
| Douglas | 2,888 | 11.37 → 8.34 | 3.03 | +1.23 | +2.69 | +1.45 | -1.58 | 1,270 | -20 |
| Perkins | 2,853 | 13.43 → 10.37 | 3.06 | -0.70 | +2.75 | +3.45 | +0.38 | 1,296 | +5 |
| McPherson | 2,347 | 12.43 → 9.32 | 3.11 | +2.55 | +4.26 | +1.71 | -1.40 | 1,009 | -14 |
| Haakon | 1,802 | 9.35 → 7.53 | 1.82 | -1.14 | +2.52 | +3.65 | +1.84 | 846 | +16 |
| Campbell | 1,377 | 9.40 → 8.20 | 1.20 | +4.34 | +4.87 | +0.53 | -0.67 | 612 | -4 |
| Harding | 1,331 | 7.40 → 5.42 | 1.98 | -2.57 | -0.50 | +2.07 | +0.09 | 671 | +1 |
| Jones | 913 | 10.41 → 8.11 | 2.29 | +2.98 | +2.52 | -0.47 | -2.76 | 461 | -13 |

## Vote-center vs precinct counties

The 12 vote-center counties shifted less than the 54 precinct counties: mean ΔG **+2.61** vs **+5.31**, a gap of **-2.70** points. Under an earlier precinct-only model (ΔG on 2022 Dem registration share and miles to Sioux Falls, fitted on the 54 precinct counties), vote-center counties came out 2.63 points below prediction. That earlier run used named governor votes as the denominator. Rerun with the locked ballots-cast formula, the same model puts vote-center counties 2.45 points below prediction (9 of 12 below zero). Same direction, slightly smaller.

Vote-center counties: Brookings, Brown, Yankton, Hughes, Oglala Lakota, Charles Mix, Walworth, Douglas, Potter, Haakon, Sully, Hyde.

> **Hypothesis label.** Reading the residual as implied extra or offset votes is Morissa Benson's hypothesis. The arithmetic cannot test it: the same number reflects turnout changes, crossover voting and any other cause. Candidate votes are not turnout.

![Implied extra (offset) votes for the 29 in-band counties, largest population to smallest. Minnehaha is most of the total; small counties contribute tens of votes.](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/SD_in_band_29_implied_extra_votes_by_population.png)

*Implied extra (offset) votes for the 29 in-band counties, largest population to smallest. Minnehaha is most of the total; small counties contribute tens of votes.*

---
**Related:** [Locked South Dakota Formula](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Locked-South-Dakota-Formula) · [Floor and Ceiling](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Floor-and-Ceiling) · [Graphs](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Graphs) · [Home](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Home)
