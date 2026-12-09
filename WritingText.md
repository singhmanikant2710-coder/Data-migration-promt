CASRR – Excel exports: add "REVIEW STATUS" row to the Filters tab of every report

Geoff's request: on the Filters sheet of every report Excel export, add a row for Review Status, placed between the SAMPLE ID row and the START DATE row. This applies to all reports, including PD-LGD Grade Changes and CRO Review Production (for those two, this row is the ONLY change).

PHASE 1 – Read-only discovery (no changes). Report with file:line:
1. Where the Filters sheet is built (shared #256 builder in frontend/src/lib/reportExcelExport.ts / reportExcelSheets.ts or similar) and how the filter rows/labels/order are defined.
2. List EVERY report Excel export and whether it uses the shared Filters builder or builds its own Filters sheet (including PD-LGD Grade Changes, CRO Review Production, CRM Final Memos, Review Queue / Review Progress exports if they have a Filters sheet).
3. For each report: where the selected Review Status comes from on the Reports page (state/variable name, value format, e.g. "Completed"/"Approved"/"Finalized"/blank), and whether that report's page even has a Review Status filter.
4. How blank/unselected filters are currently shown on the Filters sheet (empty cell, "All", "(none)", etc.) and the exact label style of existing rows (e.g. "SAMPLE ID", "START DATE").

PHASE 2 – Plan the smallest generic change:
- Add one "REVIEW STATUS" row in the shared builder, between SAMPLE ID and START DATE, using the same label style and the same blank-value convention as the other filter rows.
- Value = the Review Status actually selected for that report run (the same value sent to the API). When nothing is selected, use the existing blank convention.
- For a report whose page has no Review Status filter, still show the row with the blank convention (so all Filters tabs have the same layout) – unless Phase 1 shows the shared builder only shows rows that apply; then tell me and follow the existing convention.
- Any report that builds its own Filters sheet: add the same row in the same position.
- No backend/SQL change unless the status is not available on the frontend.

PHASE 3 – Implement only the planned change. Do not change data sheets, column order, formatting, file names or PDFs.

PHASE 4 – Verify and report:
- Root cause / where the row was missing.
- ADDED and REMOVED/CHANGED (file:line).
- On-screen (Excel Filters tab) before/after for: one report with status Completed, one with Finalized, one with status blank, PD-LGD Grade Changes, CRO Review Production.
- NULL/edge cases: blank status, a report without a status filter.
- Confirm data sheets of all reports are unchanged.
- Builds (tsc, npm run build; dotnet build if backend touched), git status (restore next-env.d.ts and tsconfig.tsbuildinfo).
Do not commit or push.
