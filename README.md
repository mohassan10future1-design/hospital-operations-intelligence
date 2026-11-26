# Hospital Operations, Cost & Patient Flow Intelligence

A five-page Power BI dashboard and SQL Server validation for a hospital dataset (27,891 encounters, 2011 to early 2022). Built for the **AnalystLab Africa Experience Lab Internship**, Week 3, Track A (Data Analytics).

## Business questions

- How many encounters does the hospital handle, and how does volume change over time?
- Where does claim cost concentrate across encounter classes?
- How much of the cost do payers actually cover, and how many encounters have no coverage at all?
- Which procedures are performed most often?

## Tools

- **SQL Server (SSMS):** independent validation queries against `dbo.encounters`
- **Power BI Desktop:** data model, DAX measures, five-page dashboard
- **Power Query:** cleaning, datetime conversion, removal of patient names and addresses

## Data model

Star schema built around the encounters fact table:

| From (many) | To (one) |
|---|---|
| encounters[PATIENT] | patients[Id] |
| encounters[PAYER] | payers[Id] |
| procedures[ENCOUNTER] | encounters[Id] |
| encounters[Start Date] | DateTable[Date] |

All relationships are many-to-one with single-direction filtering. Cost is calculated from the encounters table only, to avoid double counting.

## Dashboard pages

1. **Overview:** eight KPI cards with Year, Encounter Class and Payer slicers
2. **Trend:** encounters over time, with 2022 flagged as a partial year
3. **Encounter Class:** volume by class
4. **Cost & Payer:** average vs median claim by class
5. **Procedures:** most frequent procedures

No patient names or addresses are used anywhere in the model.

## Key KPIs

| KPI | Value |
|---|---|
| Total encounters | 27,891 |
| Total claim cost | 101.51M |
| Total payer coverage | 31.10M (30.63%) |
| Zero-coverage encounters | 13,586 (48.71%) |
| Median claim | 278.58 |
| Average claim | 3,640 |
| Encounters over 24 hours | 75 (0.27%) |

## Validation

Four SQL checks were run and compared with the dashboard:

| Check | SQL result | Dashboard | Status |
|---|---|---|---|
| Total encounters | 27,891 | 27.89K | Match |
| Zero coverage | 13,586 / 48.71% | 48.71% | Match |
| Claim cost by class | 101,514,375.52 total | 101.51M | Match |
| Encounters over 24h | 75 | 0.27% | Match on %, one-row difference in DAX count |

Per-class totals and averages also reconcile (see the validation document).

## Key findings

- Almost half of encounters (48.71%) have no payer coverage, and payers cover only 30.63% of total claim cost.
- The median claim (278.58) is far below the average (3,640): a small share of expensive encounters skews the mean.
- Urgent care, emergency and inpatient are 25.5% of encounters but 42.3% of claim cost.
- 2022 holds only 220 encounters (2 Jan to 5 Feb), so its drop in the trend is not a real decline.

## Limitations

- Single hospital, 2011 to early 2022; 2022 is partial.
- Zero payer coverage cannot be split into uninsured, denied or unrecorded with this data.
- Claim cost does not measure clinical complexity; no case-mix adjustment.
- About 47% of encounters have no linked procedure, and one screening procedure appears under two descriptions.

## Repository contents

- `week 3.pbix`: Power BI dashboard
- `validation_queries.sql`: SQL validation queries
- `SQL.rtf`: screenshots of the SQL results
- `powr bi.docx`: screenshots of the dashboard pages
- `summary and validation.docx`: executive summary, recommendations and validation evidence

## Author
mohammed hassan
