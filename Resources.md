> **\*2026 ballots cast come from the SD Secretary of State results site, which still labels them unofficial.** 2026 governor vote counts are certified (SD State Canvass Board, Nov 10, 2026). Governor race unless a page says otherwise. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. Registration is **active** registered voters by party (SOS reports of Nov 8, 2022 and Nov 3, 2026). These pages measure a pattern; they make no claim about intent, fraud or cause.

# Resources

This page collects the documents, data sources, laws, equipment records and graphics behind the South Dakota Election Analysis in one place. Everything here is offered as analysis and as draft correspondence, built on Morissa Benson's hypothesis. Nothing on this page is an accusation against any county, official or vendor.

## Report for the South Dakota Attorney General

A 28-page plain-language analysis of the 2022 and 2026 governor race in all 66 counties, prepared as a report for the South Dakota Attorney General. It walks through Morissa Benson's equation county by county, the leftover ("residual") votes, and her ceiling, floor and middle model, with worked examples, every county's figures, charts, limitations, and a section on what evidence would prove or disprove the idea. It says plainly that the published data contains no direct evidence of altered, added or removed votes, and it presents the model as a hypothesis, not a finding. Its Section 6 compares Nebraska and Iowa; those are **Nebraska and Iowa figures**, labeled as comparisons, not South Dakota numbers.

- [Download the Attorney General report (PDF, 1.9 MB)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/downloads/SD_2022_2026_County_Overperformance_AG_Report.pdf)
- [Download the Attorney General report (Word, 1.0 MB)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/downloads/SD_2022_2026_County_Overperformance_AG_Report.docx)

**Checked against this wiki's locked data before posting.** Every cell of the report's 66-county table (Table 3: 726 cells) and its headline figures were recomputed from the raw Secretary of State files, with 0 number mismatches. The check is published: [AG_report_check.md](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/downloads/AG_report_check.md). Three things to know when reading it:

- The report was prepared on November 16, 2026 and labels **all** 2026 numbers unofficial. Since then, this wiki uses the 2026 governor votes as certified by the State Canvass Board (November 10, 2026). No Democratic vote total changed; 2026 ballots cast still come from the results site, which labels them unofficial.
- The report calls the change in the locked equation **ΔO**. On this wiki the same number is called **ΔG** (the report uses "ΔG" for a slightly different named-candidate measure). Its statewide mean, +4.82, is the same number as the wiki's mean ΔG.
- It is a report written for the Attorney General, not a signed letter. This page only posts it; nothing has been sent.

## County auditor letters

One letter for each of South Dakota's 66 counties, addressed to that county's auditor (in South Dakota the county auditor is the person in charge of elections). Pick your region, or download everything at once.

- **[Download all 66 South Dakota county auditor letters (ZIP, 5.7 MB)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/downloads/SD_County_Auditor_Letters_All_66.zip)**

By region:

- [Download East River county auditor letters (ZIP, 44 counties, 3.8 MB)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/downloads/SD_County_Auditor_Letters_East_River.zip)
- [Download West River county auditor letters (ZIP, 22 counties, 1.9 MB)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/downloads/SD_County_Auditor_Letters_West_River.zip)

Not sure which region your county is in? [Download the county-to-region lookup (CSV)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/downloads/SD_County_to_Region_Lookup.csv). The regions are South Dakota's standard **East River** (44 counties) and **West River** (22 counties) division at the Missouri River; the grouping is only for convenience and has nothing to do with how the letters or the analysis were built.

**What each letter contains.** Each letter gives that county's own 2022 and 2026 figures (Democratic share of ballots, Democratic share of active registration, the gap and ΔG) and asks, under South Dakota's public records law (SDCL chapter 1-27), for existing records only: the cast vote record or ballot images (SDCL 12-17B-13 and 12-17B-13.2), equipment test records (SDCL 12-17B-5, 12-17B-5.1 and 12-17B-12), post-election audit records (SDCL 12-17B-18 to 12-17B-25), and hash-verification records, with a reminder of the twenty-two-month retention period (SDCL 12-20-31; 52 U.S.C. § 20701). Addressees and mailing addresses come from the [Secretary of State's County Auditors directory](https://vip.sdsos.gov/CountyAuditors.aspx), retrieved November 24, 2026. Oglala Lakota and Todd counties are served by the Fall River and Tripp county auditors, so their letters go to those offices. Each ZIP has a `PDF` folder and a `Word` folder. A [letter and equipment verification log](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/downloads/letter_and_equipment_verification.md) records the checks: every printed figure in all 66 letters matches the raw Secretary of State recompute.

These are drafts for Morissa to review and send herself. Nothing has been mailed or emailed. Please confirm each addressee against the county's own website before sending, because officials change.

## South Dakota Secretary of State data sources

Every election number on this wiki comes from the South Dakota Secretary of State (SOS):

- **2022 general election (official):** [SOS 2022 General Election official canvass (PDF)](https://sdsos.gov/elections-voting/assets/Archive/2022%20Assets/2022Generalcanvassreport.pdf); 2022 ballots cast from the [SOS election results site](https://electionresults.sd.gov/) turnout export
- **2026 general election:** governor votes as certified by the State Canvass Board on November 10, 2026; county downloads and ballots cast from the [SOS election results site, electionresults.sd.gov](https://electionresults.sd.gov/) (ballots cast are labeled unofficial there)
- **Voter registration by county and party:** [SOS Voter Registration by County](https://sdsos.gov/elections-voting/upcoming-elections/voter-registration-totals/voter-registration-by-county.aspx): the [November 8, 2022 report (PDF)](https://sdsos.gov/elections-voting/assets/Archive/StatewideVoterRegistrationTotals/Archive/Prior%20to%202026/StatewideVotersByCounty20221108.pdf) and the [November 3, 2026 report (PDF)](https://sdsos.gov/elections-voting/upcoming-elections/voter-registration-totals/2026%20Voter%20Registration/StatewideVotersByCounty_11.3.2026.pdf). This wiki uses **active** registered voters.
- **County auditors:** [SOS County Auditor Resource Page](https://sdsos.gov/elections-voting/election-resources/county-auditor-resource-page-primary-general-elections.aspx)
- **Election equipment:** [SOS Information on Election Equipment](https://sdsos.gov/elections-voting/upcoming-elections/general-information/information-on-election-equipment.aspx)

County populations (used only to sort the tables) are [U.S. Census Bureau Vintage 2025 estimates](https://www2.census.gov/programs-surveys/popest/datasets/2020-2025/counties/totals/co-est2025-alldata.csv) (July 1, 2025).

## County-level results

- [South Dakota County PDF Information](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/South-Dakota-County-PDF-Information): what each column of the county PDF means
- [Download the 66-county PDF](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/South_Dakota_66_County_Democratic_Registration_and_Vote_Change.pdf): active registered Democrats, Democratic governor votes and total ballots for every county, 2022 vs 2026, with changes and statewide totals
- [66-County Data (CSV)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/downloads/SD_66_County_Governor_2022_2026.csv): the county figures behind every page as a spreadsheet (registration, votes, ballots, shares, gap and ΔG)
- [Forward surplus by county (CSV)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/sd_forward_surplus_2022_2026.csv): the surplus and fitted-line figures used on [Floor and Ceiling](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Floor-and-Ceiling)
- Choose any county on the [SOS election results site](https://electionresults.sd.gov/) to see its 2026 returns

## Voting equipment by county

This table lists the voting equipment recorded for each of South Dakota's 66 counties. **Equipment information is context only. It is not evidence of wrongdoing, and a vendor name does not imply a problem with that county's results.**

All 66 counties, in 2025 Census population order (largest to smallest).

- Source: [Verified Voting Verifier](https://verifiedvoting.org/verifier/), public CSV export for South Dakota (state FIPS 46), years 2026 and 2022, plus the public county API used by each Verifier county page.
- Retrieval: November 24, 2026, 11:55 AM CST (America/Chicago).
- 2026 export banner: *The Verifier - November 2026 / South Dakota. Data as of November 24, 2026.*
- 2022 export banner: *The Verifier - November 2022 / South Dakota. Data as of November 24, 2026.*

This table is a Verified Voting snapshot, not an official South Dakota canvass or Secretary of State equipment roster. Blank or “Not listed” cells were left blank; nothing was guessed.

A fuller spreadsheet, including mail-ballot tabulators, VVPAT notes, 2022 equipment, and software/firmware fields, is in [SD_voting_equipment_by_county.csv](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/downloads/SD_voting_equipment_by_county.csv).

### Statewide vendor summary

| Vendor | Counties | 2025 population in those counties |
| --- | ---: | ---: |
| ES&S | 66 | 935,094 |

- Confirmed election-day tabulator listed: 66 of 66.
- County API payloads retrieved: 66 of 66 (failures: 0).
- Software/firmware version fields present in the API: 0.

### Download the full table

- CSV (all 66 counties and all columns): [SD_voting_equipment_by_county.csv](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/downloads/SD_voting_equipment_by_county.csv) (raw download link)

### All 66 counties, largest to smallest

| County | Population | Marking method | ED tabulator vendor | ED tabulator equipment | Accessible device | Poll book | ED tabulator first year in use | Source year | Status | Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Minnehaha | 212691 | Hand marked paper ballots and BMDs | ES&S | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2014 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/99) |
| Pennington | 116792 | Hand marked paper ballots and BMDs | ES&S | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2014 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/103) |
| Lincoln | 77145 | Hand marked paper ballots and BMDs | ES&S | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2016 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/83) |
| Brookings | 37635 | Hand marked paper ballots and BMDs | ES&S | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | KNOWiNK TotalVote ePollbook | 2014 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/11) |
| Brown | 37561 | Hand marked paper ballots and BMDs | ES&S | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | KNOWiNK Poll Pad | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/13) |
| Meade | 30711 | Hand marked paper ballots and BMDs | ES&S | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2014 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/93) |
| Codington | 29562 | Hand marked paper ballots and BMDs | ES&S | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/29) |
| Lawrence | 29459 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/81) |
| Yankton | 23635 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | KNOWiNK Poll Pad | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/135) |
| Davison | 20069 | Hand marked paper ballots and BMDs | ES&S | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2014 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/35) |
| Beadle | 19624 | Hand marked paper ballots and BMDs | ES&S | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/5) |
| Hughes | 17570 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | KNOWiNK Poll Pad | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/65) |
| Union | 17402 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/127) |
| Clay | 15031 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | KNOWiNK Poll Pad | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/27) |
| Oglala Lakota | 13338 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | KNOWiNK TotalVote ePollbook | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/102) |
| Lake | 10993 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/79) |
| Butte | 10856 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/19) |
| Roberts | 10255 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/109) |
| Custer | 9431 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | BPro TotalVote ePollbook | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/33) |
| Turner | 9314 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/125) |
| Charles Mix | 9303 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/23) |
| Todd | 8863 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/121) |
| Grant | 7534 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/51) |
| Fall River | 7467 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/47) |
| Hutchinson | 7413 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | KNOWiNK Poll Pad | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/67) |
| Bon Homme | 7244 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/9) |
| Hamlin | 6900 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/57) |
| Moody | 6632 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/101) |
| Spink | 6155 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/115) |
| McCook | 5964 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/87) |
| Tripp | 5708 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/123) |
| Day | 5484 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/37) |
| Dewey | 5419 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/41) |
| Kingsbury | 5284 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | KNOWiNK Poll Pad | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/77) |
| Brule | 5278 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/15) |
| Walworth | 5217 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/129) |
| Marshall | 4426 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/91) |
| Deuel | 4408 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/39) |
| Gregory | 4037 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/53) |
| Clark | 4031 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/25) |
| Edmunds | 4022 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/45) |
| Corson | 3781 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/31) |
| Lyman | 3694 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/85) |
| Hanson | 3456 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/61) |
| Bennett | 3307 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/7) |
| Hand | 3121 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/59) |
| Stanley | 3018 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/117) |
| Douglas | 2888 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/43) |
| Perkins | 2853 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/105) |
| Aurora | 2801 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/3) |
| Jackson | 2666 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/71) |
| Ziebach | 2389 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/137) |
| Sanborn | 2388 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/111) |
| Potter | 2377 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | KNOWiNK Poll Pad | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/107) |
| McPherson | 2347 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/89) |
| Miner | 2281 | Hand marked paper ballots and BMDs | ES&S | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/97) |
| Faulk | 2178 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/49) |
| Mellette | 2137 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/95) |
| Buffalo | 1802 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/17) |
| Haakon | 1802 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | KNOWiNK Poll Pad | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/55) |
| Jerauld | 1654 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/73) |
| Sully | 1479 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | KNOWiNK Poll Pad | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/119) |
| Campbell | 1377 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/21) |
| Harding | 1331 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2018 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/63) |
| Hyde | 1191 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | KNOWiNK Poll Pad | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/69) |
| Jones | 913 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | Paper Poll Book | 2020 | 2026 (Verified Voting Verifier export, data as of November 24, 2026) | Confirmed (Verified Voting 2026 record) | [Verifier](https://verifiedvoting.org/verifier/#mode/navigate/map/ppEquip/mapType/normal/year/2026/state/46/county/75) |

## Graphics

Charts and shareable graphics built from this wiki's data. Tap an image to open it full size. The full chart set, with captions, is on [Graphs](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Graphs).

### Vote-share change bars sorted by 2022 Democratic share

[![2022 Democratic share and 2026 change, sorted by 2022 share](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/SD_2022_Dem_share_vs_gain_paired_bars.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/SD_2022_Dem_share_vs_gain_paired_bars.png)

*All 66 counties sorted by 2022 Democratic vote share: the 2022 share and the 2022 to 2026 gain side by side.*

### Ceiling counties

[![Ceiling counties ΔG by population](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/SD_ceiling_counties_deltaG_by_population.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/SD_ceiling_counties_deltaG_by_population.png)

### Charts from the Graphs page

- [ΔG by county, population order](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/SD_deltaG_by_county_population_order.png)
- [County slope chart, gap 2022 to 2026](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/SD_county_slope_chart_2022_2026_Dem_surplus.png)
- [Forward surplus fit](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/SD_surplus_vs_Dem_registration_fit_2022_2026.png)
- [Stacked share bars with registration loss, by population](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/SD_stacked_share_with_Dem_registration_loss_by_population.png)
- [Implied extra (offset) votes, in-band 29](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/SD_in_band_29_implied_extra_votes_by_population.png)

### Ten counties: fewer registered Democrats, and Democratic votes that held up

In all ten of these South Dakota counties, the number of active registered Democrats went **down** from 2022 to 2026, but the Democratic share of the vote moved **up** against registration more than anywhere else in the state.

**How they are ranked.** Counties are ranked by the change in the surplus, ΔS, the same ranking used on the Texas wiki:

`S = Dem governor votes ÷ ballots cast × 100 − Dem share of active registration`  and  `ΔS = S 2026 − S 2022`

ΔS is the same number as ΔG on the rest of this wiki. Only counties where Democratic registration fell are ranked: 65 of 66 (Lincoln, the one county where it rose, is left out). The **gap** column is how many more Democratic votes 2026 had than 2022's votes scaled by the registration change: `gap = D votes 2026 − D votes 2022 × (Dem registration 2026 ÷ Dem registration 2022)`, rounded to the nearest vote.

**Strict flips.** In only 5 South Dakota counties did registered Democrats fall **and** Democratic governor votes actually rise: Moody, Buffalo, Union, Sanborn, Haakon. Four of them are in the top ten. Haakon ranks lower (44th) and is shown after the ten. The other six top-ten counties lost Democratic votes, but lost far fewer than their registration loss would predict. Their cards ask "Why did the votes hold up?" instead of "Where did the extra votes come from?".

[![Ten-county summary](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_ten_counties_same_pattern.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_ten_counties_same_pattern.png)

| Rank | County | Population (2025) | Active registered Dems 2022 → 2026 (change) | Dem governor votes 2022 → 2026 (change) | Strict flip | ΔS (points) | Gap (votes) | Graphic |
|---|---|---|---|---|---|---|---|---|
| 1 | Moody | 6,632 | 1,379 → 1,217 (-162) | 910 → 979 (+69) | **Yes** | **+11.28** | +176 | [PNG](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_Flip_01_Moody.png) |
| 2 | Roberts | 10,255 | 2,613 → 2,187 (-426) | 1,315 → 1,216 (-99) | No | **+10.44** | +115 | [PNG](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_01_Roberts.png) |
| 3 | Buffalo | 1,802 | 581 → 516 (-65) | 234 → 241 (+7) | **Yes** | **+10.30** | +33 | [PNG](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_Flip_02_Buffalo.png) |
| 4 | Miner | 2,281 | 481 → 375 (-106) | 248 → 240 (-8) | No | **+9.07** | +47 | [PNG](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_02_Miner.png) |
| 5 | Union | 17,402 | 2,492 → 2,157 (-335) | 1,848 → 1,920 (+72) | **Yes** | **+9.00** | +320 | [PNG](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_Flip_03_Union.png) |
| 6 | Deuel | 4,408 | 681 → 520 (-161) | 458 → 435 (-23) | No | **+8.84** | +85 | [PNG](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_03_Deuel.png) |
| 7 | Day | 5,484 | 1,416 → 1,126 (-290) | 876 → 805 (-71) | No | **+8.22** | +108 | [PNG](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_04_Day.png) |
| 8 | Gregory | 4,037 | 705 → 531 (-174) | 393 → 329 (-64) | No | **+8.02** | +33 | [PNG](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_05_Gregory.png) |
| 9 | Sanborn | 2,388 | 373 → 334 (-39) | 226 → 229 (+3) | **Yes** | **+8.00** | +27 | [PNG](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_Flip_04_Sanborn.png) |
| 10 | Aurora | 2,801 | 579 → 443 (-136) | 284 → 230 (-54) | No | **+7.97** | +13 | [PNG](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_06_Aurora.png) |

Data files: [SD_vote_flip_top10.csv](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_vote_flip_top10.csv) · [all 65 registration-loss counties (CSV)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_vote_flip_all_65_registration_loss_counties.csv) · [contact sheet of every card](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_vote_flip_contact_sheet.png). This is an observation about the numbers. Candidate choice, turnout and voters crossing party lines can all move these values, and the arithmetic cannot separate those from other causes. Reading the pattern as implied extra (offset) votes is Morissa Benson's hypothesis, not a finding.

#### The graphics

**1. Moody County**: registered Democrats 1,379 → 1,217 (-162); Democratic governor votes 910 → 979 (+69); ΔS +11.28 points; gap +176 votes.

[![Moody County](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_Flip_01_Moody.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_Flip_01_Moody.png)

**2. Roberts County**: registered Democrats 2,613 → 2,187 (-426); Democratic governor votes 1,315 → 1,216 (-99); ΔS +10.44 points; gap +115 votes.

[![Roberts County](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_01_Roberts.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_01_Roberts.png)

**3. Buffalo County**: registered Democrats 581 → 516 (-65); Democratic governor votes 234 → 241 (+7); ΔS +10.30 points; gap +33 votes.

[![Buffalo County](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_Flip_02_Buffalo.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_Flip_02_Buffalo.png)

**4. Miner County**: registered Democrats 481 → 375 (-106); Democratic governor votes 248 → 240 (-8); ΔS +9.07 points; gap +47 votes.

[![Miner County](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_02_Miner.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_02_Miner.png)

**5. Union County**: registered Democrats 2,492 → 2,157 (-335); Democratic governor votes 1,848 → 1,920 (+72); ΔS +9.00 points; gap +320 votes.

[![Union County](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_Flip_03_Union.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_Flip_03_Union.png)

**6. Deuel County**: registered Democrats 681 → 520 (-161); Democratic governor votes 458 → 435 (-23); ΔS +8.84 points; gap +85 votes.

[![Deuel County](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_03_Deuel.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_03_Deuel.png)

**7. Day County**: registered Democrats 1,416 → 1,126 (-290); Democratic governor votes 876 → 805 (-71); ΔS +8.22 points; gap +108 votes.

[![Day County](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_04_Day.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_04_Day.png)

**8. Gregory County**: registered Democrats 705 → 531 (-174); Democratic governor votes 393 → 329 (-64); ΔS +8.02 points; gap +33 votes.

[![Gregory County](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_05_Gregory.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_05_Gregory.png)

**9. Sanborn County**: registered Democrats 373 → 334 (-39); Democratic governor votes 226 → 229 (+3); ΔS +8.00 points; gap +27 votes.

[![Sanborn County](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_Flip_04_Sanborn.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_Flip_04_Sanborn.png)

**10. Aurora County**: registered Democrats 579 → 443 (-136); Democratic governor votes 284 → 230 (-54); ΔS +7.97 points; gap +13 votes.

[![Aurora County](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_06_Aurora.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_HeldUp_06_Aurora.png)

**Haakon County** (strict flip outside the top ten, rank 44 of 65): registered Democrats 130 → 104 (-26); Democratic governor votes 82 → 85 (+3); ΔS +3.65 points; gap +19 votes.

[![Haakon County](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_Flip_05_Haakon.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/flip_graphics/SD_Flip_05_Haakon.png)

### Did you know? The Guarantee Clause

[![Guarantee Clause graphic](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/guarantee_clause/SD_Guarantee_Clause_1080x1350.png)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/guarantee_clause/SD_Guarantee_Clause_1080x1350.png)

Sizes: [1080 × 1350 (portrait, Instagram/Facebook)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/guarantee_clause/SD_Guarantee_Clause_1080x1350.png) · [1600 × 900 (landscape, X)](https://raw.githubusercontent.com/mbenson8989/South-Dakota-Election-Analysis/main/guarantee_clause/SD_Guarantee_Clause_1600x900.png)

**Post text: DRAFT, NOT POSTED (272 characters; X's limit is 280):**

> Did you know? It's NOT your job to prove our elections are free and fair. The Guarantee Clause puts that on the government. EO 14399 (signed Mar. 31, 2026, 91 FR 17125) cites it and says the federal government has an "unavoidable duty" to enforce federal law. #SouthDakota

**Sources**

- U.S. Constitution, Article IV, Section 4: "The United States shall guarantee to every State in this Union a Republican Form of Government, and shall protect each of them against Invasion; and on Application of the Legislature, or of the Executive (when the Legislature cannot be convened) against domestic Violence."
- [Executive Order 14399, "Ensuring Citizenship Verification and Integrity in Federal Elections"](https://www.federalregister.gov/documents/2026/04/03/2026-06601/ensuring-citizenship-verification-and-integrity-in-federal-elections), signed March 31, 2026, published April 3, 2026 at 91 FR 17125 ([official PDF](https://www.govinfo.gov/content/pkg/FR-2026-04-03/pdf/2026-06601.pdf)). Its opening cites "the Federal Government's constitutional obligation to guarantee a republican form of Government to every State in the Union, U.S. Const. Art. IV, Sec. 4." Section 1 says: "The Federal Government has an unavoidable duty under Article II of the Constitution of the United States to enforce Federal law."
- Morissa Benson's write-up: [The Burden Just Flipped](https://moebenson.substack.com/p/the-burden-just-flipped).

## Where the method began: the Cedar County audit

The method was first worked out in Morissa Benson's [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) in her **Nebraska** Election Analysis wiki. Cedar County is in Nebraska, and any figures on that page are Nebraska numbers. This South Dakota wiki applies the same reverse-factoring approach using South Dakota's own numbers only. South Dakota has no county manual-audit record like Cedar County's.

## The reverse-factoring method in brief

1. **The locked formula.** For each of the 66 counties, in 2022 and in 2026:

   **gap = (Democratic votes ÷ total votes cast) − (Democratic registered voters ÷ total registered voters)**

   A positive gap is an overage; a negative gap is a shortfall. Registration is **active** registered voters.
2. **The change.** **ΔG = gap 2026 − gap 2022**, in percentage points. Across the 66 counties ΔG averaged **+4.82** (median **+4.78**) and was positive in 62 of 66.
3. **The fitted line.** Graph each county's ΔG against its drop in Democratic registration share and fit one straight line: **ΔG = +0.10 + 1.07 × registration-share drop** (R² 0.37, 66 counties). See [Locked South Dakota Formula](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Locked-South-Dakota-Formula).
4. **Floor, ceiling and the band.** See [Floor and Ceiling](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Floor-and-Ceiling) and [Reverse Math](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Reverse-Math), which also shows the separate, labeled reverse step that solves backward for implied extra (offset) votes.
5. **Checked against the source.** Every county figure was rebuilt from the raw Secretary of State files, with 0 mismatches.

The [README: Start Here](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/README) explains it all in plain language. This is an analytical model, with evidence for and against. It is not proof of anything.

## State and federal laws cited

**South Dakota laws** cited in the county auditor letters, plus the canvass sections behind the certified results. The Attorney General report itself cites no statutes. Each section below was read on the South Dakota Legislature's official site on November 24, 2026:

| Law | What it covers | Official text |
|---|---|---|
| SDCL 1-27-1 | Public records are open to inspection and copying by any person, except as a statute expressly provides otherwise | [SDCL 1-27-1](https://sdlegislature.gov/Statutes/1-27-1) |
| SDCL 1-27-1.1 | "Public records" include all records and documents of any county, regardless of physical form | [SDCL 1-27-1.1](https://sdlegislature.gov/Statutes/1-27-1.1) |
| SDCL 1-27-35 | Informal records requests go to the custodian; actual costs of reproduction and staff time over one hour may be charged | [SDCL 1-27-35](https://sdlegislature.gov/Statutes/1-27-35) |
| SDCL 1-27-36 | Cost estimate before assembling records when a fee is likely to exceed $50; fee may be waived or reduced in the public interest | [SDCL 1-27-36](https://sdlegislature.gov/Statutes/1-27-36) |
| SDCL 1-27-37 | Written records request after an informal denial; the public record officer must respond within ten business days | [SDCL 1-27-37](https://sdlegislature.gov/Statutes/1-27-37) |
| SDCL 1-27-42 | The public record officer for a county is the county auditor | [SDCL 1-27-42](https://sdlegislature.gov/Statutes/1-27-42) |
| SDCL 12-1-3(10) | "Person in charge of an election" means the county auditor (except in local elections of other political subdivisions) | [SDCL 12-1-3](https://sdlegislature.gov/Statutes/12-1-3) |
| SDCL 12-17B-5 | Public test of the automatic tabulating equipment not more than ten days before the election | [SDCL 12-17B-5](https://sdlegislature.gov/Statutes/12-17B-5) |
| SDCL 12-17B-5.1 | Test with a predetermined set of test ballots; test materials sealed and retained like election materials | [SDCL 12-17B-5.1](https://sdlegislature.gov/Statutes/12-17B-5.1) |
| SDCL 12-17B-12 | The equipment test is repeated immediately before the official count | [SDCL 12-17B-12](https://sdlegislature.gov/Statutes/12-17B-12) |
| SDCL 12-17B-13 | Tabulator results are the immediate unofficial returns; those returns and any cast vote record or ballot images are public records under chapter 1-27 | [SDCL 12-17B-13](https://sdlegislature.gov/Statutes/12-17B-13) |
| SDCL 12-17B-13.2 | Limits on releasing a cast vote record or ballot images (no time-order data, no voter-identifying information, small precincts and ballot styles combined to more than 100 ballots); the jurisdiction bears the cost | [SDCL 12-17B-13.2](https://sdlegislature.gov/Statutes/12-17B-13.2) |
| SDCL 12-17B-15 | Tabulated ballots resealed in boxes; any program board stored like the ballots | [SDCL 12-17B-15](https://sdlegislature.gov/Statutes/12-17B-15) |
| SDCL 12-17B-18 | Post-election audit by each county auditor within fifteen days after the state canvass, by a county auditing board not all of one party | [SDCL 12-17B-18](https://sdlegislature.gov/Statutes/12-17B-18) |
| SDCL 12-17B-20 | Audit hand-counts two randomly chosen contests (one statewide) in 5% of precincts, chosen at random in public without a computer | [SDCL 12-17B-20](https://sdlegislature.gov/Statutes/12-17B-20) |
| SDCL 12-17B-21 | The post-election audit is open to the public, with public notice of its time and place | [SDCL 12-17B-21](https://sdlegislature.gov/Statutes/12-17B-21) |
| SDCL 12-17B-22 | Audit results sent to the Secretary of State, presented to the county commission, and published on the Secretary of State's website | [SDCL 12-17B-22](https://sdlegislature.gov/Statutes/12-17B-22) |
| SDCL 12-17B-25 | Ballots resealed and retained after the audit under SDCL 12-20-31 | [SDCL 12-17B-25](https://sdlegislature.gov/Statutes/12-17B-25) |
| SDCL 12-20-31 | Voted ballots, pollbooks and other election material may be destroyed only after twenty-two months | [SDCL 12-20-31](https://sdlegislature.gov/Statutes/12-20-31) |
| SDCL 12-20-38.1 | County auditor sends a certified copy of the official county canvass to the Secretary of State for the official state canvass | [SDCL 12-20-38.1](https://sdlegislature.gov/Statutes/12-20-38.1) |
| SDCL 12-20-48 | State canvassers' abstract of the county returns, recorded and filed by the Secretary of State | [SDCL 12-20-48](https://sdlegislature.gov/Statutes/12-20-48) |

**Federal sources:**

| Source | What it covers | Official text |
|---|---|---|
| U.S. Const. art. IV, § 4 (Guarantee Clause) | "The United States shall guarantee to every State in this Union a Republican Form of Government" | [U.S. Constitution (National Archives)](https://www.archives.gov/founding-docs/constitution-transcript) |
| Executive Order 14399 (signed March 31, 2026; 91 FR 17125) | Federal election integrity order; cites art. IV, § 4 and the federal government's "unavoidable duty" under Article II to enforce federal law | [Federal Register](https://www.federalregister.gov/documents/2026/04/03/2026-06601/ensuring-citizenship-verification-and-integrity-in-federal-elections) · [official PDF](https://www.govinfo.gov/content/pkg/FR-2026-04-03/pdf/2026-06601.pdf) |
| 52 U.S.C. § 20701 | Election officers must retain and preserve records and papers from federal elections for twenty-two months | [Cornell LII](https://www.law.cornell.edu/uscode/text/52/20701) |

## Morissa Benson on Substack

- [Morissa Benson's Substack](https://moebenson.substack.com/)
- [The Back Room](https://moebenson.substack.com/p/the-back-room)
- [Who Holds The Keys](https://moebenson.substack.com/p/who-holds-the-keys)
- [The Election Equation. And Plan.](https://moebenson.substack.com/p/the-election-equation-and-plan)

---
**Related:** [README: Start Here](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/README) · [South Dakota County PDF Information](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/South-Dakota-County-PDF-Information) · [Graphs](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Graphs) · [Home](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki/Home)
