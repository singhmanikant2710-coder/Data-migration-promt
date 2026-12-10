Hi Geoff,

I'm starting on the new Excel columns. To get them exactly right, could you please confirm the column names (and where each should go) for the following reports? If it's easier, you can just mark them up in the Excel files you shared earlier.

1. CRM Summary – Reviews tab: Completed Date, Approved Date and Finalized Date – is that correct, and where should they go?
2. CRM Summary for Management: Finalized Date – where should it go?
3. CRM Scorecard Results: which 4 new columns, and in what order? (I'll also move Scorecard Assessment to the right of Scorecard Type.)
4. Credit Policy Exceptions: which 3 new columns, and in what order?
5. Non-Compliant Covenants: which 3 new columns, and in what order?

Also, should the dates be shown as MM/DD/YYYY, like the other date columns?

Once I have this, I'll make the changes and include them in the QA release before the freeze.

Thanks,
Manikant



1. Monthly Upload – large Data Mart files fail to upload
Uploading the monthly Data Mart file (107 MB) failed with "Unexpected token '<', "<!DOCTYPE"... is not valid JSON". Last month's file also failed. Cause: the whole file was sent in one request and was blocked by the Azure size limit. Fix: CSV is now validated and saved in small pieces from the browser, max size 500 MB (configurable), with clear error messages. Status: Fixed in Dev.

2. CRM Findings & Observations – longer date ranges show only the last 3–4 months
The report query was limited to the 250 most recent reviews (TOP 250), so older months were cut off. The same hidden limit existed in Checklist Questionnaire and a few other reports. Fix: removed the row limits; all records for the selected range are returned. Status: Fixed in Dev.

3. CRM Findings for Management – fewer months than CRM Summary
Investigated: no row limit. The report shows only level "Finding" items (Key Findings and Observations are excluded by design, Bug 208/217). Geoff confirmed OK. Status: No change needed.

4. Report Excel exports – Review Status missing from the expected place on the Filters tab
Review Status was shown as the last row. Fix: moved it between SAMPLE ID and START DATE for all reports, shown in Proper Case; removed the duplicate status row in CRO Review Production. Status: Fixed in Dev.

5. Reports – reports can run without a Review Status
When Review Status was blank, Start/End dates were ignored and results were misleading. Fix: Review Status is now required; PDF and Export buttons stay disabled until Report Name and Review Status are selected. Status: Fixed in Dev.

6. CRM Final Memos Excel – Finalized Date format
Finalized Date is not shown as MM/DD/YYYY. Status: In progress.

7. Report Excel exports – new columns requested
Add new columns to CRM Summary (Reviews tab), CRM Summary for Management, CRM Scorecard Results (and move Scorecard Assessment to the right of Scorecard Type), Policy Exceptions and Non-Compliant Covenants. Status: Pending – exact column names to be confirmed from Geoff's files.
