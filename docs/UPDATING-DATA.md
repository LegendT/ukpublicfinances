# Updating the data

All figures live in `src/_data/*.json`. Templates never hard-code numbers, so updating the site means editing JSON only, with no template changes.

## Golden rules

1. **One source of truth.** Change the figure in `src/_data`, rebuild, done.
2. **Always update provenance.** When you change a `value`, also update `date`, `retrieved_date`, and `confidence_level`. Where the file carries its own date, update that too: `dashboard.json`, `indicators.json`, `sources.json` and `budget2026.json` use a top-level `lastUpdated`, `meta.json` uses `lastReviewed`, and `assumptions.json` carries one per section (`translator.lastUpdated`, `budgetSimulator.lastUpdated`) so editing one tool does not restamp the pages that render the other. Those fields set the page's `dateModified` in the JSON-LD and its `lastmod` in the sitemap, so leaving one stale tells search engines and language models the page did not change when it did. `npm test` checks the field is present and well formed, not that you moved it.
3. **Be honest about confidence.** Use `official` only for a figure taken directly from a published release. Use `provisional`, `estimated`, or `calculated` otherwise. Definitions are in `meta.json`.
4. **Name the exact measure.** Most errors come from a figure that is self-consistent but the wrong measure or year, for example the MoD departmental budget versus NATO-definition defence spending, or net versus gross debt. State the measure in the record's `notes`.
5. **Run the tests.** `npm test` checks that every record still has its required fields and a valid confidence level, that figures shared across files still match, that no em-dash has crept into the copy, and that the three files carrying a check date (`dashboard.json`, `indicators.json`, `primeMinisters.json`) have all been checked within the last 45 days.

## Refreshing the figures

**A refresh is done when every figure traces to a named publisher and a named vintage, or the record names the publisher that has not published it and `NEXT-STEPS.md` carries the item.** The tests are a secondary check, not the condition: a figure derived from others satisfies an identity by construction, so `npm test` can pass on a figure nobody published. Rule 8 is this problem, and so was total revenue until 22 December 2026, when it moved from spending minus borrowing onto the ONS's published total (series JW2O).

The whole figure set was last re-audited against its primary sources on 21 July 2026; the headline, monthly and indicator figures were refreshed on 22 December 2026, against the ONS November 2026 release of the same day, when the rest of the figure set was also re-read against its sources (the figures that could not be reached are listed in `NEXT-STEPS.md`, "Data status"); the last annual data alignment was the August 2026 release of 22 September 2026. On 29 October 2026 debt interest, GDP growth, the tax burden and the simulator's assumptions moved onto the OBR's October 2026 forecast. The pre-2010 historical series remains a best-estimate reconstruction. Each file maps to one official source:

| File | Replace with | From |
| --- | --- | --- |
| `dashboard.json` | Net debt, debt/GDP, debt interest, monthly borrowing | ONS Public sector finances (monthly); OBR for debt interest |
| `dashboard.json` supporting | GDP, population, tax receipts | ONS; HMRC for income tax payers |
| `debtTimeseries.json` | Long-run series | Bank of England millennium dataset and OBR databank |
| `spendingComparisons.json` | Annual budgets | HM Treasury PESA, DWP benefit tables, House of Commons Library |
| `internationalComparisons.json` | Debt, deficit, growth by country | IMF World Economic Outlook |
| `budget2026.json` | Headroom, borrowing, debt interest, debt and growth from the latest OBR forecast, and the UK on the EU's measures | OBR Economic and fiscal outlook (Tables A.1, A.2, A.9, A.10); EU limits from the European Parliament fact sheet |
| `assumptions.json` | Tool assumptions and tax ready-reckoner values | HMRC ready reckoner, OBR |

After editing: `npm run build` then `npm test`.

### Reading the ONS figures from the time series

The monthly bulletin is prose and easy to misread, and its summary can restate the same figure in two places. The underlying time series are JSON and settle it, appending `/data` to the series URL:

```
curl -s "https://www.ons.gov.uk/economy/governmentpublicsectorandtaxes/publicsectorfinance/timeseries/hf6w/pusf/data"
```

Useful series: `HF6W` (net debt, £bn), `HF6X` (net debt as % of GDP), `J5II` (net borrowing, £m, where a negative value is borrowing), `J5IJ` (borrowing as % of GDP, financial years stamped at Q1), `NMFX` (central government net interest payable), `ANBV` (central government total current receipts), `JW2O` (public sector total current receipts) and `KX5Q` (total managed expenditure). Financial-year totals are the twelve months from April, summed. One request fetches every series in the dataset as a CSV, which matters because the ONS answers 429 after about a dozen requests in an hour: `https://www.ons.gov.uk/file?uri=/economy/governmentpublicsectorandtaxes/publicsectorfinance/datasets/publicsectorfinances/current/pusf.csv`.

### Pulling the international figures from the IMF

The IMF DataMapper website blocks automated fetching, but its JSON API works from `curl` with curl's own User-Agent; sent a browser User-Agent it answers 403 (seen 22 December 2026). Pull all eight countries in one call per indicator:

```
curl -s "https://www.imf.org/external/datamapper/api/v1/GGXWDG_NGDP/GBR/USA/JPN/DEU/FRA/ITA/CAN/AUS"
```

Indicators: `GGXWDG_NGDP` (general government gross debt, % of GDP), `GGXCNL_NGDP` (net lending or borrowing, % of GDP, where a deficit shows as negative), and `NGDP_RPCH` (real GDP growth). Read the value at `.values.<INDICATOR>.<ISO3>.<year>`. The site uses the latest completed calendar year for all three: 2025 from the October 2026 vintage. An April vintage may not yet carry that year for deficit and growth; if not, keep the previous year and say so in the caveat and the table caption.

## When the monthly ONS release lands

A routine month has two deliverables: the newest figures and the month's entry in `monthlyUpdates.json`. The September alignment release has three, because the back series moves too, and reconciling it is the largest of the three rather than a detail of step 4.

1. Open `src/_data/dashboard.json`.
2. Update `lastUpdated`, `referencePeriod`, and each metric's `value`, `date`, and `retrieved_date`. `referencePeriod` must stay in the form "July 2026": the timeline, interest and lifetime pages take the year they label the latest figures with from its last four digits, and the build fails if it does not end in a year.
3. Set `confidence_level` to `provisional` (ONS monthly figures are routinely revised).
4. Add the new month's row to `debtTimeseries.json` if you keep the series current. On the September alignment release, also reconcile the recent rows against HF6W, HF6X and J5II rather than only the newest: the alignment revises the back series, and an append-only habit is how the 2024 borrowing row sat £28bn out for a year. Replace a row only where the gap is the size of a revision, a few billion. A gap of tens or hundreds of billions is rule 4 in disguise, a different measure rather than a stale vintage, so leave it and say so in the file's note; that is why the 2000, 2008 and 2010 rows still stand.
5. Add a new entry to the top of `monthlyUpdates.json` for the month, which drives the monthly explainer page.
6. Keep the cross-file figures in step: `data.test.js` enforces that values shared across files (population, taxpayers, debt interest, defence, pension) match, and that the simulator's accounting identities still hold.
7. Check the figures no test binds. `assumptions.json` `translator.annualBorrowingGbpBillion` and `indicators.json` `borrowing-gdp` both describe the financial year's borrowing, and nothing fails if they go stale. The refresh of 21 August 2026, against the July release, found the ONS had revised financial year 2025-26 borrowing from £128.0bn to £129.8bn, which moved the simulator baseline and both of these; only the baseline was test-enforced. The alignment of 22 September moved the same figure again, to £134.3bn, the September release of 21 October trimmed it to £134.2bn, the October release of 20 November put it back to £134.3bn, and the November release of 22 December cut it to £130.7bn, which moved the whole-number borrowing (134 to 131), the then derived revenue (£1,226bn to £1,229bn) and the J5IJ ratio (4.4% to 4.2%) together. Since 22 December 2026 the baseline's spending and revenue are the ONS's own totals for the financial year (`KX5Q` and `JW2O`, each summed April to March: £1,363.0bn and £1,232.3bn), so re-read both from the same release as borrowing; the ONS revises all three together and they satisfy spending minus revenue equals borrowing on published figures. The test compares the rounded whole numbers, so if the three ever disagree by one that is rounding, not an error: raise it rather than nudging a figure to fit. Debt interest in `dashboard.json` carries two provenance blocks: the OBR figure on the record itself, which moves only with an OBR forecast, and the ONS outturn in its `onsOutturn` object, which moves every month. Update the `onsOutturn` dates monthly and leave the OBR `retrieved_date` alone unless the OBR source was actually re-read.
8. Take a published ratio from its publisher rather than dividing it yourself. Debt interest as a share of GDP was broken once by dividing by the debt-ratio denominator, and borrowing as a share of GDP would break the same way: the ONS publishes it as series J5IJ, stamped at Q1 of the year it ends. That rule governs ratios the site quotes as figures. A modelling assumption inside a tool is a different thing, and `assumptions.json` `budgetSimulator.projection` holds two. `assumedInterestRate` is set here, because no publisher issues a single effective interest rate on UK debt as a figure (the OBR charts one, on central government gross debt, and the simulator needs one on public sector net debt); it is labelled `estimated` rather than `calculated`, and drift-tested against debt interest over net debt. `assumedNominalGdpGrowth` is taken from the OBR forecast, labelled `estimated`, and moves with each OBR forecast; no test binds it. Do not promote that arithmetic to a published figure on the strength of the test.
9. Re-check the facts no publisher will correct for you, and stamp the date. `primeMinisters.json` is the one that rots: its last entry has an open `to`, and nothing in this repo or in any ONS release can tell you the Prime Minister has changed. Confirm the sitting Prime Minister against the [GOV.UK Prime Minister](https://www.gov.uk/government/ministers/prime-minister) page, which names the incumbent and their start date, and the previous holder's end date against the [past prime ministers](https://www.gov.uk/government/history/past-prime-ministers) page. Correct the list if it has moved, then set `checkedOn` to today. The list was wrong for six weeks in 2026 because nothing prompted anyone to look.
10. Refresh the three indicators in `indicators.json` that come from other ONS releases: CPI inflation (the ONS Consumer price inflation bulletin), unemployment (series MGSX, from the Labour market overview) and productivity (series LZVD, dataset PRDY). The file carries one shared `lastUpdated`, so restamping it without them claims a check nobody made. Each is published on its own date, not with public sector finances, so take the latest release of each on the day of the refresh and move its `value`, `status`, `explanation`, `date`, `source_name`, `source_url` and `retrieved_date` with it, and the date in the file's `note`.
11. `npm run build && npm test`, then `npm run a11y:all`. The accessibility audit reads `sitemap.xml`, so the new month's page is picked up with nothing to configure.
12. Before you close the bulletin, read its forward notices and record anything that changes the shape of the next refresh. Each release announces its own coming changes, under headings such as "Improvements and data updates in September 2026", and the annual alignment is announced there a month ahead rather than on any calendar. That is how the September 2026 alignment was found, from the July bulletin. Put what you find on the matching item in `NEXT-STEPS.md`, not in a new document: a dated list of future releases is a second list that rots, whereas the bulletin republishes its own notice every month and cannot go stale.

## Moving to live or API data later

The JSON shape is deliberately API-friendly. To automate:

- Write a small fetch script that pulls from the ONS, OBR, and IMF endpoints and writes the same JSON shape into `src/_data`.
- Keep the field names identical (`value`, `unit`, `date`, `source_name`, `source_url`, `retrieved_date`, `notes`, `confidence_level`).
- The tests in `test/data.test.js` act as a contract: if the generated JSON misses a field, the test step fails before anything ships.
