CASRR – Report Excel exports: add new columns and reorder columns per Geoff's marked-up files

Geoff's marked-up Excel files are in test-data/geoff-markups/ (local only – never commit, copy or upload them anywhere; they contain real bank data). In each file:
- Headers in RED font = NEW columns to add. The red text under the header (e.g. "CORE_Reviews.Portfolio_sub_segment") is the source table.column.
- Headers with YELLOW fill = existing columns MOVED to a new position. The column order in Geoff's file is the required order.
- For CRM Summary (Reviews tab) and CRM Summary for Management, the requested date columns (Completed / Approved / Finalized dates) are at the far right.
- All date columns: real Excel dates shown as MM/DD/YYYY (use the shared #256 date helper and NUM_FMT.date – no text dates, no time-zone shift).
Reports in scope: CRM Summary, CRM Summary for Management, CRM Scorecard Results (incl. Scorecard Assessment moved right of Scorecard Type), Credit Policy Exceptions, Non-Compliant Covenants, and any other report whose file has red/yellow markup. NO changes to PD-LGD Grade Changes or CRO Review Production.

PHASE 1 – Read-only discovery, then STOP and wait for my confirmation:
1. Read each file with a throwaway script (ExcelJS from the repo is fine; run it from outside the repo or delete it after). For every sheet, list the header row in order, marking each header as NEW (red font), MOVED (yellow fill) or unchanged, and the red source note under each NEW header. Do not print any data rows.
2. For each report/sheet, map the file to the current export (reportExcelSheets.ts / reportExcelExport.ts / page.tsx) and show a table: required order vs current order, with file:line of the column definitions.
3. For each NEW column: the source table.column, whether the API/repository already returns it (file:line), and if not, the exact SQL/model/DTO change needed (repository SELECT, model, TS type). Check the column exists in the Dev DB with a read-only query (INFORMATION_SCHEMA.COLUMNS) and tell me its data type. For any lookup/code field, say whether it needs a join to show a description.
4. Anything ambiguous (header name differs from source, unclear source, merged/hidden columns, a column with no source note) – list it as a question.
Stop after Phase 1 and wait for my answers.

PHASE 2 (after confirmation) – Smallest generic change:
- Add the new fields to the existing repository queries/models only where missing (no new endpoints, no schema change; if a schema change is ever needed, idempotent script in scripts/sql/ only).
- Update the shared Excel column definitions to Geoff's order and headers. Keep existing formats (currency, dates, rich text → plain, formula-injection guard), Filters tab, sheet names and file names.
- PDFs and on-screen pages unchanged unless they share the same column definitions – tell me if they do.

PHASE 3 – Implement only the confirmed changes.

PHASE 4 – Verify and report:
- ADDED and REMOVED/CHANGED (file:line), per report.
- Before/after header row for each report vs Geoff's file (must match exactly).
- NULL cases: new columns empty when the DB value is NULL (no "null", "Invalid Date", 01/00/1900); dates as real MM/DD/YYYY dates.
- Row counts unchanged before/after for each report (same filters).
- PD-LGD Grade Changes, CRO Review Production and PDFs unaffected.
- Builds (dotnet build, dotnet test, tsc, npm run build), git status (restore next-env.d.ts and tsconfig.tsbuildinfo; test-data/ must not appear as staged).
Do not commit or push.
