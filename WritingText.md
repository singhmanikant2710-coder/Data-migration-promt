Hi Geoff,

I hope you're doing well. I've deployed the latest fixes to QA, and you should be able to test them in about an hour. Below is a summary of each item – what the issue was, what we changed, how to test it, and the difference you should see.

1. Monthly Upload – large Data Mart files
- Issue: Uploading this month's 107 MB Data Mart file (and last month's file) failed with the message "Unexpected token '<' … is not valid JSON". The whole file was sent to the server in one request, and Azure blocked it because of its size limit.
- Fix: The CSV file is now checked in the browser in small pieces (same validation rules as before) and saved in batches of 2,000 rows, so no single request is large. The allowed size is now 500 MB, and the screen shows a clear message if something goes wrong.
- How to test: Admin > Monthly Upload Process > select a large CSV file (UTF-8) > Upload > check the preview > Save, and keep the browser tab open until the "Saved … rows" message appears. Optionally, try a .txt file.
- Before vs after: Before – large files failed with a technical error. After – large files upload and save successfully; a .txt file shows "Only .xlsx or .csv files are supported."
- Note: Column headers must match the CASRR field names exactly (e.g. "PMNumber").

2. CRM Findings & Observations – date range showing only recent months
- Issue: The report was limited to the 250 most recent reviews, so longer date ranges showed only the last 3–4 months. The same hidden limit existed in a few other reports (e.g. Checklist Questionnaire).
- Fix: Removed the limit. The reports now return all records for the selected date range.
- How to test: Reports > CRM Findings & Observations > Start Date 01/01/2026, End Date 09/30/2026, Review Status Completed > Export Report.
- Before vs after: Before – only the last 3–4 months appeared. After – all months in the selected range appear.

3. Review Status on the Excel Filters tab
- Issue: Review Status was shown as the last row on the Filters tab, and CRO Review Production showed it twice.
- Fix: Review Status now appears between SAMPLE ID and START DATE on every report, shown as in the dropdown (e.g. "Completed"). The duplicate row in CRO Review Production was removed.
- How to test: Export any report (including PD-LGD Grade Changes and CRO Review Production) > open the Filters tab.
- Before vs after: Before – Review Status at the bottom (and twice in CRO). After – one Review Status row between Sample ID and Start Date.

4. Review Status required to run reports
- Issue: Reports could be run without a Review Status. In that case the Start/End dates were not applied, which could give misleading results.
- Fix: As you requested, Report Name and Review Status are now required. Until both are selected, "Generate PDF Report" and "Export Report" are disabled and the message "Please select a Review Status." is shown. Other filters still apply only when selected.
- How to test: Reports > select a report without a Review Status (buttons disabled) > select a Review Status (buttons enabled).
- Before vs after: Before – reports ran without a status. After – a status must be selected first.

5. CRM Final Memos – Finalized Date format
- Issue: Finalized Date was exported as text (e.g. "2026-03-07T00:00:00"), so it could not be sorted or filtered as a date.
- Fix: Finalized Date is now a real Excel date shown as MM/DD/YYYY.
- How to test: Reports > CRM Final Memos > Review Status Finalized > Export Report > check the Finalized Date column and its filter.
- Before vs after: Before – text. After – 03/07/2026 format; it sorts and filters as a date.

6. New columns – CRM Scorecard Results, Credit Policy Exceptions, Non-Compliant Covenants
- Request: Add the new columns and column order from your marked-up files.
- Fix:
  - CRM Scorecard Results (Scorecard Details): added Customer #, Relationship Manager, Portfolio Manager, Portfolio and Portfolio Segment; moved Scorecard Assessment to the right of Scorecard Type.
  - Credit Policy Exceptions (Exception Details) and Non-Compliant Covenants (Violation Details): added Customer #, Portfolio and Portfolio Segment.
- How to test: Export each report and compare the header row with your marked-up file.
- Before vs after: Before – old layout. After – column order matches your files; row counts are unchanged and empty values show as blank cells.

7. New columns – CRM Summary, CRM Summary for Management, CRM Findings for Management, CRM Findings & Observations
- Request: New columns, reordered layouts and date columns per your "new format" files.
- Fix:
  - CRM Summary: Reviews tab reordered (Market, Portfolio, Portfolio Segment, Relationship Manager, Portfolio Manager, Committed, Outstanding, …) with Completed, Approved and Finalized dates at the far right; Findings tab now includes Customer #, Relationship Manager, Portfolio Manager, Portfolio, Portfolio Segment and Finding Description.
  - CRM Summary for Management: same Reviews layout with only the Finalized date at the far right; Findings tab includes the new client columns.
  - CRM Findings for Management: Findings tab now has the client columns plus Bank PD and CAS PD (highest grade on the review's accounts).
  - CRM Findings & Observations: same new Findings tab layout, and Finding Description added to the Finding Counts tab (counts unchanged).
  - All dates are MM/DD/YYYY.
- Small clarification: in the Findings for Management file, the second PD column was labeled "Bank PD" with the note CAS_PD, so I've labeled it "CAS PD". Please let me know if you'd like it changed.
- How to test: Export each report with Review Status Completed and compare each tab's header row with your "new format" files.
- Before vs after: Before – old layout. After – matches your files; row counts are unchanged.

Please let me know if anything doesn't look right or if you'd like any adjustments – I'm happy to fix them quickly before the freeze.

Thank you for your detailed feedback and the marked-up files – they made these changes much easier to get right.

Best regards,
Manikant
