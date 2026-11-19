> **\*2026 ballots cast come from the SD Secretary of State results site, which still labels them unofficial.** 2026 governor vote counts are certified (SD State Canvass Board, Nov 10, 2026). Governor race unless a page says otherwise. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. Registration is **active** registered voters by party (SOS reports of Nov 8, 2022 and Nov 3, 2026). These pages measure a pattern; they make no claim about intent, fraud or cause.

## South Dakota fitted equation (final)

```
South Dakota equation:  ΔG = +0.10 + 1.07 × (Dem registration-share drop, points)
Four decimals:          ΔG = +0.0972 + 1.0674 × (Dem registration-share drop, points)
```

| Item | Rounded | 4 decimals |
|---|---|---|
| Constant (intercept) | +0.10 | +0.0972 |
| Multiplier (slope) | 1.07 | 1.0674 |
| Slope standard error | 0.17 | 0.1744 |
| R² | 0.37 | 0.3692 |

Fitted by least squares across all 66 counties (n = 66): 2022 to 2026 governor race, active registration, locked gap formula. Registration-share drop = R 2022 − R 2026, in points.

**What it means:** across South Dakota's counties, each 1-point drop in Democratic registration share goes with about 1.07 points of ΔG, starting from about +0.10 when the share does not fall. The fit explains about 37% of the county-to-county differences in ΔG.

**Worked example: Minnehaha.** R fell from 28.22 to 24.83, a drop of 3.3890 points. Predicted ΔG = +0.0972 + 1.0674 × 3.3890 = +3.71. Actual ΔG = +5.62\*. Difference from the fitted line (actual − predicted) = +1.91\*. This difference is not the line-11 residual in the template below, which is ΔG minus the registration-share drop.

## The equation

- **S** (Democratic vote share) = Democratic governor votes ÷ total ballots cast × 100
- **R** (Democratic registration share) = active registered Democrats ÷ total active registered voters × 100
- **G** (gap) = S − R
- **ΔG** = G(2026) − G(2022) = (S2026 − S2022) − (R2026 − R2022)
- **Reverse step (registration-share decline subtraction):** ΔG − (R2022 − R2026) = vote-share change (the residual)
- **Implied extra votes:** residual × 2026 ballots cast ÷ 100

Morissa's locked wording: gap = (Democratic votes ÷ total votes cast) − (Democratic registered voters ÷ total registered voters). "Total votes cast" = total ballots cast; "total registered voters" = total **active** registered voters.

## Blank template

| Line | Item | 2022 | 2026* |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Total ballots cast | ______ | ______ |
| 3 | S = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Active registered Democrats (SOS VR report) | ______ | ______ |
| 5 | Total active registered voters (SOS VR report) | ______ | ______ |
| 6 | R = line 4 ÷ line 5 × 100 | ______ | ______ |
| 7 | G = line 3 − line 6 | ______ | ______ |
| 8 | ΔG = G 2026 − G 2022 | | ______ |
| 9 | Registration-share change = R 2026 − R 2022 | | ______ |
| 10 | Did Democratic registration fall? (line 4: 2026 < 2022) | | Yes / No |
| 11 | If yes: residual = line 8 − \|line 9\| | | ______ |
| 12 | Implied extra votes = line 11 × line 2 (2026) ÷ 100 | | ______ |

**Counties without a Democratic registration loss skip line 11.** Lincoln (9,865 → 10,015, +150) is South Dakota's only county that gained active registered Democrats. Report its ΔG (+3.92) and vote-share change (+0.99) directly. (Its registration *share* still fell 2.93 points because total active registration grew faster.)

## Rules for using this formula

1. **If a county lost Democratic registration, run the residual step** (line 11) and the implied-votes line (line 12). Only counties that lost Democratic registration run it.
2. **The starting point is different in every state.** Run the formula on that state's own canvass and registration reports and compare its counties against that state's own range. South Dakota's numbers come only from South Dakota SOS files.
3. **Always pull out the ceiling and floor counties.** See [Floor and Ceiling](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Floor-and-Ceiling).

**Terms used in this wiki** (full definitions on [Floor and Ceiling](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Floor-and-Ceiling#terminology)):
- **Ceiling counties**: the reservation counties (Oglala Lakota, Todd) and the highest-ΔG counties (Moody, Roberts, Buffalo, Miner, Union).
- **Floor counties**: the 7 ranch counties (Harding, Haakon, Campbell, Jones, Perkins, McPherson, Douglas).
- **Non-loss county**: Lincoln. Raw numbers only; no residual step.

## Worked example: Moody

| Line | Item | 2022 | 2026* |
|---|---|---|---|
| 1 | Democratic governor votes | 910 | 979 |
| 2 | Total ballots cast | 2,690 | 2,494* |
| 3 | S | 33.83 | 39.25* |
| 4 | Active registered Democrats | 1,379 | 1,217 |
| 5 | Total active registered | 4,162 | 4,462 |
| 6 | R | 33.13 | 27.27 |
| 7 | G | +0.70 | +11.98* |
| 8 | ΔG | | +11.28* |
| 9 | Registration-share change | | -5.86 |
| 10 | Registration fell? | | Yes |
| 11 | Residual | | +5.43* |
| 12 | Implied extra votes | | +135* |

---
**Related:** [Reverse Math](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Reverse-Math) · [Floor and Ceiling](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Floor-and-Ceiling) · [Home](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Home)
