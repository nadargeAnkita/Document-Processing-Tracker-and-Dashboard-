# Document Processing Tracker and Dashboard

An Excel workbook that tracks document jobs, their turnaround status, errors and operator output.

## Files
- `Document_Processing_Tracker.xlsx`: workbook
- `document_jobs_dataset.csv`: copy of the job data

## Sheets
| Sheet | Contents |
|---|---|
| Dashboard | Total jobs, pages, accuracy, on-time %; charts by operator |
| Jobs | 200 jobs: ID, operator, type, dates, pages, errors, status, accuracy |
| Summary | Operator-wise totals and a job lookup by ID |

## Excel features used
- `IF`, `IFERROR` for status and accuracy
- `COUNTIF`, `COUNTIFS`, `SUMIF` for operator summaries
- `INDEX` / `MATCH` for job lookup
- Data validation, conditional formatting, filters, freeze panes, bar charts

## Calculations
- Status: On Time if completed on or before the due date, otherwise Late
- Accuracy: 1 - (errors / pages)

## How to use
1. Open the workbook in Excel.
2. Edit job rows on the `Jobs` sheet (rows 2 to 201).
3. On `Summary`, type a job ID in the yellow cell to look it up.
4. View results on `Dashboard`.

## Data
Randomly generated sample data. It does not represent any company or person.

## Limitation
Formulas cover rows 2 to 201. Extend the ranges before adding more jobs.
