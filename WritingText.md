UAT bug (Geoff, High) – CRM Findings & Observations and CRM Findings for Management drop records for longer date ranges

REPORTED (QA and Production)
With a longer date range (e.g. Start 1/1/2026, End 9/30/2026) both "Findings" reports return records only for the last 3–4 months, not all 9. CRM Summary reports return all expected records for the same range. Geoff asks us to confirm the date logic is correct for ALL reports.

PHASE 1 – READ-ONLY DISCOVERY (no edits)
- For CRM Findings & Observations and CRM Findings for Management, trace end to end with file:line: page → service → API → repository SQL → PDF and Excel export.
- Find exactly why records are dropped. Check at least: TOP (N) / row caps / OFFSET-FETCH paging in SQL or the service; frontend slicing or paging; which date column the range filters on and whether it is the right one for the chosen Review Status (SqlReviewStatusHelper); a second date filter applied elsewhere (e.g. on Findings or a join); BETWEEN/time-of-day or timezone handling; DISTINCT/GROUP BY collapsing rows; joins that drop reviews; the #262 Approved/People filter changes.
- Compare with the CRM Summary repository (which works) and state the exact difference.
- Check EVERY report repository that takes Start/End dates for the same problem (list each: OK or affected, with file:line).
- Give a read-only SQL that returns the expected count for 1/1/2026–9/30/2026 (no other filters, and with Review Status = Completed and Finalized) so I can compare with the reports.

PHASE 2/3 – FIX (smallest generic change)
- Fix the root cause so these reports return every matching record for any date range. Apply the same fix to any other affected report.
- If a row cap is needed for performance, never truncate silently: show a clear message (as in #259).
- No change to report layout, columns or other filters.

PHASE 4 – VERIFY + REPORT (in chat, not in a file)
- Root cause (file:line), whether it is a regression (git log) or original, ADDED/CHANGED (file:line).
- Before/after counts for 1/1/2026–9/30/2026 for both reports (PDF and Excel) vs the read-only SQL; also a short range (one month) to show nothing else changed.
- Table of all date-filtered reports: OK / fixed.
- dotnet build + tests, npx tsc --noEmit, npm run build, git status (restore next-env.d.ts / tsconfig.tsbuildinfo; leave pre-existing SQL scripts and devin-output/ alone). Do not commit or push.
