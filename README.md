> **\*2026 ballots cast come from the SD Secretary of State results site, which still labels them unofficial.** 2026 governor vote counts are certified (SD State Canvass Board, Nov 10, 2026). Governor race unless a page says otherwise. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. Registration is **active** registered voters by party (SOS reports of Nov 8, 2022 and Nov 3, 2026). These pages measure a pattern; they make no claim about intent, fraud or cause.

**Welcome.** This wiki looks at South Dakota's governor race in 2022 and 2026, county by county. It asks one simple question: did the Democratic share of the votes move the way the Democratic share of registered voters moved? This page explains, in plain words, what you're looking at and where every number came from.

## Where the numbers come from

**Every number comes straight from the South Dakota Secretary of State's official website** ([sdsos.gov](https://sdsos.gov) and its election results site). Nothing was estimated or taken from news reports. The files used:

- **Registered voters by party, by county:** the Secretary of State's voter registration reports of Nov 8, 2022 and Nov 3, 2026. We use **active** registered voters.
- **2022 votes and ballots:** the official 2022 state canvass (the certified results), plus the results site's 2022 downloads.
- **2026 votes and ballots:** the results site's 2026 downloads. The 2026 governor vote counts were **certified on Nov 10, 2026**. The count of ballots cast still comes from the results site, which labels it unofficial.

Population figures, used only to put counties in order from largest to smallest, come from the U.S. Census Bureau.

## See the data yourself

**You don't have to take our word for it.** Open [South Dakota County PDF Information](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/South-Dakota-County-PDF-Information) in the sidebar. It has a download link to a PDF with all 66 counties: Democratic registration, Democratic votes for governor and total ballots, for 2022 and 2026, with the change in each. Every cell in that PDF was checked against the original Secretary of State files before it was posted.

## This is a hypothesis, not a verdict

**These pages measure a pattern. They do not prove that anything was done wrong.** If election manipulation exists, Morissa Benson's view is that it would be multifaceted, with several methods possibly working together. This analysis is one lens on that question, not the whole picture. A number that stands out is a reason to ask for records, not proof of wrongdoing. Other things can move these numbers, too: people switching parties, voters moving, turnout changes, and how counties keep their voter rolls.

## The story behind the numbers

**Numbers make more sense with context.** Morissa's published hypothesis, on her Substack, tells the larger story these numbers fit into:

- [The Back Room](https://moebenson.substack.com/p/the-back-room) (Nov 13, 2026), where she calls her theory, in her own words, "a hypothesis"
- [Who Holds The Keys](https://moebenson.substack.com/p/who-holds-the-keys) (Nov 19, 2026)
- [All of Morissa's writing on Substack](https://moebenson.substack.com/)

## What you're looking at

**The method compares two shares in each county: the share of ballots that went to the Democratic candidate, and the share of registered voters who are Democrats.** Morissa calls this reverse factoring: start from the final numbers and work backward to see what they imply.

**Step 1: the gap.** Morissa's locked formula, word for word:

> gap = (Democratic votes ÷ total votes cast) − (Democratic registered voters ÷ total registered voters)

A positive gap is an **overage**: the Democratic candidate got a bigger share of the ballots than Democrats' share of registered voters. A negative gap is a **shortfall**.

**Step 2: the change in the gap (ΔG).** ΔG ("delta G") is simply the 2026 gap minus the 2022 gap. Across the 66 counties, ΔG averaged **+4.82** points (median +4.78), and it was positive in 62 of 66 counties.

**Step 3: why it moved.** Active registered Democrats fell from 151,415 to 135,275 statewide. When the Democratic share of registration drops but the Democratic share of the vote holds steady, the gap grows. Fitting a straight line through all 66 counties gives South Dakota's own equation:

> ΔG = +0.10 + 1.07 × (drop in Democratic registration share, in points)

In plain words: each 1-point drop in Democratic registration share goes with about 1.07 points of ΔG.

**Step 4: floor and ceiling.** The **floor** is the most Republican baseline: Harding, where the Democratic candidate got 4.83% of ballots in 2022. The **ceiling** is the county whose gap grew the most: Moody, with ΔG +11.28. Looking at the counties at both ends helps show the range South Dakota's counties fall within. Reading the counties above the line as implied extra (offset) votes is Morissa's hypothesis, explained step by step on [Reverse Math](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Reverse-Math).

## A worked example: Minnehaha County

**Minnehaha, the largest county, shows how it works.**

- 2022: the Democratic candidate got 44.17% of ballots; Democrats were 28.22% of active registered voters. Gap = +15.95.
- 2026: the Democratic candidate got 46.40% of ballots\*; Democrats were 24.83% of active registered voters. Gap = +21.57\*.
- ΔG = +5.62\*. The Democratic registration share dropped 3.39 points.
- The fitted line predicts ΔG of +3.71 for that drop. Minnehaha's actual ΔG was +1.91 points above the line\*.

## How Morissa derived the numbers, and how they were checked

**Morissa designed the method; every number was then recomputed from the raw files.** The vote and registration counts were read directly from the Secretary of State's files for each county. The two shares and the gap were calculated with her locked formula, then ΔG, then the fitted line. A separate checking script then re-read the original files from scratch and confirmed every number on these pages, every chart point and every cell of the county PDF. Anything that didn't add up was flagged rather than quietly fixed.

## Where to go next

- [Home](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Home): overview and statewide numbers at a glance
- [Floor and Ceiling](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Floor-and-Ceiling): the floor and ceiling counties
- [Reverse Math](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Reverse-Math): the method step by step, and implied extra (offset) votes
- [Graphs](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Graphs): the charts
- [South Dakota County PDF Information](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/South-Dakota-County-PDF-Information): the 66-county data PDF
- [Locked South Dakota Formula](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Locked-South-Dakota-Formula): the formula with a blank fill-in template

---
**Related:** [Home](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Home) · [South Dakota County PDF Information](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/South-Dakota-County-PDF-Information) · [Home](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Home)
