CASRR – Reports page: make Review Status required before running/exporting any report

Geoff's rule: to run a report, the user must select at least Report Name and Review Status. Other filters stay optional and are applied only when selected.

PHASE 1 – Read-only discovery (no changes). Report with file:line:
1. In frontend/src/app/reports/page.tsx: the form state (form.reviewStatus), the Run/Preview, Export to Excel and PDF actions, and any existing required-field validation for Report Name (how the error is shown).
2. Every report/action path that can run without a status today (all reports in the dropdown, inline exports for CRM Final Memos / Sample Summary / Covenants Summary, PDF and Excel).
3. Any report that does not use Review Status at all (if any) – list it; do not make status required for it, and tell me.
4. Backend: what happens today when status is missing (dates ignored, "(Status not selected)" label in CRO). Do not change backend behaviour.

PHASE 2 – Plan the smallest generic change:
- Use the same validation pattern already used for Report Name: block Run/Preview, Excel and PDF when Review Status is empty, and show a clear inline message "Please select a Review Status." next to the field (same style as existing validation).
- Optionally mark the field as required (asterisk) the same way Report Name is marked, if Report Name has one.
- Frontend only. No backend/API change, no SQL.

PHASE 3 – Implement only the planned change. Do not change filters, report data, Excel/PDF layouts or file names.

PHASE 4 – Verify and report:
- ADDED and REMOVED/CHANGED (file:line).
- On-screen before/after: Run, Excel and PDF with status blank (blocked + message) and with status selected (works as before), for at least CRM Summary, CRO Review Production, PD-LGD Grade Changes and CRM Final Memos.
- Edge cases: changing the report after selecting a status, clearing the status, Report Name blank + Status blank (both messages).
- Other pages (Review Queue, Review Progress exports) unaffected.
- Builds (tsc, npm run build), git status (restore next-env.d.ts and tsconfig.tsbuildinfo).
Do not commit or push.
