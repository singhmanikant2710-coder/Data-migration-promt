1. Yes – label it "CAS PD" (the note says CAS_PD; the header is a typo in the markup).
2. Plain grade number, integer format – same as CRO Review Production and Geoff's MAX(...) note.
3. Yes – implement exactly what the files show (F&O Findings tab changes, Finding Description on the CRM Summary Findings tab only, Finalized as the only date on the for-Management Reviews tab, Outstanding moved).
4. Yes – follow the file order (Customer Name and Review ID at the front).
5. Yes – keep the current row grouping/sorting on every Findings tab; change columns only.
6. Yes – first non-blank description in each group; grouping key and counts must stay exactly as today.
7. Widths OK.

Note: I have committed the previous batch (reportExcelSheets.ts) – start from the current HEAD.

Proceed with Phases 2–4 (backend A–D additive only, Excel layouts, split the two CRM Summaries via the existing per-report hook). Real MM/DD/YYYY dates, empty cell for NULL, row counts unchanged, PDFs and other reports unaffected, builds, git status. Do not commit or push.
