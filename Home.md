# South Dakota 2022 vs 2026 Governor Race: ΔG Method

> **\*2026 ballots cast come from the SD Secretary of State results site, which still labels them unofficial.** 2026 governor vote counts are certified (SD State Canvass Board, Nov 10, 2026). Governor race unless a page says otherwise. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. Registration is **active** registered voters by party (SOS reports of Nov 8, 2022 and Nov 3, 2026). These pages measure a pattern; they make no claim about intent, fraud or cause.

**[Resources](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Resources): the Attorney General report, county auditor letters, Secretary of State data sources, voting equipment by county, shareable graphics and the laws cited, all in one place.**

Method developed by Morissa Benson. Data: South Dakota Secretary of State (SOS) official 2022 state canvass, 2026 State Canvass (certified Nov 10, 2026), SOS results-site turnout exports, and SOS voter registration by county reports. Population: U.S. Census Bureau Vintage 2025. Compiled 19 Nov 2026.

## How South Dakota differs

South Dakota has **no Cedar-County-style audit** page. There is no county manual-audit record in this work. South Dakota uses the **same reverse-factoring method** that was applied in the Cedar County audit work: the gap, ΔG, the registration-decline step, and solving backward for implied (offset) votes. South Dakota has **no all-mail counties**: voters use precinct polling places or, in 12 counties, vote centers, with no-excuse absentee voting statewide.

## Contents

New here? Start with [README: Start Here](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/README), a plain-language guide to this wiki.

1. [Reverse Math](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Reverse-Math): the equation step by step, the band of 29 counties, and implied extra votes
2. [Locked South Dakota Formula](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Locked-South-Dakota-Formula): the equation, with a blank fill-in template
3. [Floor and Ceiling](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Floor-and-Ceiling): floor and ceiling counties, the fitted South Dakota constants, counties to narrow out
4. [Graphs](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Graphs): vote share vs registration share, ΔG and residual by county in population order, stacked bars, slope chart
5. [South Dakota County PDF Information](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/South-Dakota-County-PDF-Information): downloadable 66-county PDF table of Democratic registration, Democratic governor votes and total ballots, 2022 vs 2026
6. [Resources](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Resources): the Attorney General report, county auditor letters, data sources, voting equipment, graphics and laws cited

## Statewide at a glance

| Measure | 2022 | 2026 | Change |
|---|---|---|---|
| Active registered Democrats | 151,415 | 135,275 | -16,140 (-10.7%) |
| Total active registered voters | 597,069 | 628,428 | +31,359 (+5.3%) |
| Democratic governor votes | 123,148 | 111,161 | -11,987 (-9.7%) |
| Total ballots cast | 354,670 | 310,298* | -44,372* (-12.5%) |

Across the 66 counties, ΔG averaged **+4.82** points (median **+4.78**) and was positive in 62 of 66. Active Democratic registration fell in 65 of 66 counties (Lincoln rose by 150).
