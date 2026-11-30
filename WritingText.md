Geoff's #257 comments (final – these replace my earlier D1–D12 answers where they differ):
"Rework the CRM Summary report to follow the same format and layout as the CRM Summary for Management report. However, the 'Findings' tab would include Findings and Observations. You can leave the tab name as 'Findings'.
Similarly, rework the CRM Findings and Observations report to follow the same format and layout as the CRM Findings for Management report. However, the 'Findings' tab will need a 'Severity' column added to distinguish between Findings and Observations. Also, could the 'Finding Counts' tab include a Finding Count column, an Observation Count column, and a Total Count column?"

IMPLEMENT:
1. CRM Summary Excel = exactly the CRM Summary for Management Excel layout (Reviews, Scorecards, Findings, Filters sheets; same columns, column names, order, formats, rating display, componentText #261, toast), using the CRM Summary data. Differences only:
   - Findings sheet contains Findings AND Observations (all findings the CRM Summary report includes), tab name "Findings", with the Severity column.
   - Keep the CRM Summary's existing Bank/CAS PD "best scorecard" rule for the PD values.
   - File name "CRM Summary.xlsx".
2. CRM Findings & Observations Excel = exactly the CRM Findings for Management Excel layout (Findings, Finding Counts, Filters; same columns, names, order/grouping, formats, component display), using the CRM Findings & Observations data. Differences only:
   - Findings sheet: add a "Severity" column (Finding / Observation) right after Code.
   - Finding Counts sheet: columns CRM Component, Code, Finding Type, Finding Count, Observation Count, Total Count (Total = Finding + Observation).
   - Drop the CRM-00 "No CRM findings" placeholder rows (the sister report and the PDF do not have them).
   - Add the Reporting Type line to the Filters sheet (D11).
   - File name "CRM Findings and Observations.xlsx".
3. Reuse the sister layout functions/helpers – generalise minimally rather than copying. The two sister exports (CRM Summary for Management, CRM Findings for Management) must stay exactly as they are.
4. Add `comments` to the CrmFindingsObservationsFinding type; delete the old page.tsx branches and CRM_NO_FINDING_DEFAULTS (D9).
5. PDFs and all other exports unchanged.

REPORT (in chat, not in a file):
- ADDED / CHANGED / REMOVED (file:line).
- For each report: sheet list and columns before → after, and the list of columns that were removed compared with today's export.
- Checks: one sample and no sample; a review with only observations; rich-text comments (#257); row counts vs PDF; Finding Counts totals = Findings sheet rows.
- npx tsc --noEmit, npm run build, git status (restore next-env.d.ts / tsconfig.tsbuildinfo; leave pre-existing SQL scripts, test-data/ and devin-output/ alone). Do not commit or push.
