CASRR – CRM Final Memos Excel export: show Finalized Date as MM/DD/YYYY

Geoff's request: in the CRM Final Memos Excel export, the Finalized Date column must show as MM/DD/YYYY (e.g. 03/07/2026), like the date columns in the other report exports.

PHASE 1 – Read-only discovery (no changes). Report with file:line:
1. Where the CRM Final Memos Excel is built (inline in frontend/src/app/reports/page.tsx around :1540, or elsewhere) and how the Finalized Date cell is written today (string, ISO text, JS Date, numFmt) – and what Geoff currently sees (e.g. "2026-03-07T00:00:00" or a serial number).
2. How the other report exports write dates (shared #256 helpers in reportExcelExport.ts / reportExcelSheets.ts: real Excel date + numFmt "mm/dd/yyyy", time-zone handling).
3. Any other date columns in the Final Memos export with the same problem (list them; fix only if they have the same defect, and tell me).
4. The API field and its format for Finalized Date, and how NULL is returned.

PHASE 2 – Plan the smallest generic change:
- Reuse the existing shared date helper / numFmt used by other report exports, so the cell is a real Excel date displayed as MM/DD/YYYY (sortable/filterable), with no time-zone day shift.
- NULL/empty Finalized Date → empty cell (not 01/00/1900, "Invalid Date" or "null").
- Do not change other columns, column order, file name, the 500-row #259 message, or the PDF.

PHASE 3 – Implement only the planned change.

PHASE 4 – Verify and report:
- Root cause.
- ADDED and REMOVED/CHANGED (file:line).
- Excel before/after for: a finalized memo, a memo with NULL Finalized Date, and a date near month/year boundary (e.g. 01/01 or 12/31) to prove no time-zone shift.
- Other reports unaffected.
- Builds (tsc, npm run build), git status (restore next-env.d.ts and tsconfig.tsbuildinfo).
Do not commit or push.
