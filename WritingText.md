Thanks, Geoff – that sounds good. I'll look forward to tomorrow's call to walk through the dual revisions enhancement (#232) and record retention (#244).

On #244, one point ahead of our call: the record retention feature needs a one-time database script in each environment (create-record-retention-objects.sql). It sets up the database objects the feature uses; it does not remove any data by itself. This script has not yet been run in QA, which is why #244 can't be tested there yet. Lekkala Chakravarthy will run it in QA today, so #244 will be ready for you to test, and we can walk through it together tomorrow.

No need to apologise at all about the emails – that's a sensible change. I'll update the two notification emails so they go to a single recipient:
- Review Ready for Approval (CRO Complete): sent only to the CRO Manager, with no Cc/Bcc.
- Review Approved (MGR Approval): sent only to the CRO, with no Cc/Bcc.
The regular memo emails will keep the Bcc as they are today.

I've also completed the three follow-ups from your earlier note:
- #261 – CRM Summary for Management now shows the CRM Component without the numbering prefix (e.g. "Risk Recognition" instead of "01-Risk Recognition"), in both the PDF and the Excel export.
- #237 – Review Progress now has an "Excel Export" button next to Home, with the same columns and format as the Review Queue export. It exports the reviews shown on screen (selected sample, status tile and row filter).
- #257 – The CRM Summary and CRM Findings & Observations Excel exports now follow the layout of their sister reports. CRM Summary has Reviews, Scorecards, Findings (Findings and Observations, with Severity) and Filters tabs. CRM Findings & Observations has a Findings tab with a Severity column and a Finding Counts tab with Finding, Observation and Total counts. I've noted in the log the columns that are no longer included, so please let me know if you'd like any of them back.

These, along with #258 and #262, will be in QA in about an hour – I'll message you as soon as they're ready to test.

Thank you again for all the testing and feedback!
