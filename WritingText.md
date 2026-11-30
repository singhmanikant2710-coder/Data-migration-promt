UAT #261 follow-up – CRM Summary for Management: remove the "##-" numbering prefix from CRM Component

CORRECTION: Geoff meant the numbering prefix, not "**". Components must show "Risk Recognition" instead of "01-Risk Recognition" (likewise "02-Scorecard Management" → "Scorecard Management", "06-Servicing Systems" → "Servicing Systems", "00-CRM Admin" → "CRM Admin", etc.).

CHANGE (smallest)
- Extend componentText() (ReviewSummaryForManagementPDF.tsx, added in #261) to also strip a leading "NN-" prefix (two digits + hyphen, optional spaces), after removing any leading "*". Display only.
- Order must stay exactly as today (still sorted on the original value from the server).
- Apply the same display in the CRM Summary for Management Excel export (Findings sheet), reusing componentText() – no second copy.
- Do NOT change other reports (CRM Summary, CRM Findings & Observations, Findings for Management, Excel exports of other reports) or any stored data.

REPORT (in chat, not in a file)
- CHANGED (file:line), before/after for each component value (00–07), a value without a prefix, NULL.
- npx tsc --noEmit, npm run build.
- git status (restore next-env.d.ts / tsconfig.tsbuildinfo; leave pre-existing SQL scripts, test-data/ and devin-output/ alone).
- Do not commit or push.
