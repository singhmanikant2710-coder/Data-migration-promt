Thanks, Geoff – and thank you for the detailed Excel follow-up.

Given the IT freeze from 12/12 to 1/11, my plan is to complete all of these items and have them deployed to QA before the freeze begins (targeting Thursday, 12/11), so you can validate them in QA during the freeze and everything is ready for Production approval after 1/11:
- Date filter bug in CRM Findings and Observations and CRM Findings for Mgmt – my first priority. I'll find the cause and check the same date logic across all reports.
- Review Status moved between Sample ID and Start Date on the Filters tab of every report.
- New columns: CRM Summary (Completed, Approved, Finalized dates), CRM Summary for Mgmt (Finalized date), CRM Scorecard Results (four columns, with Scorecard Assessment moved next to Scorecard Type), Policy Exceptions (three columns) and Non-Compliant Covenants (three columns).
- Final Memos: Finalized Date shown as MM/DD/YYYY.
- No changes to PD-LGD Grade Changes or CRO Review Production other than the Review Status row.

I'll also confirm with John whether QA deployments are allowed during the freeze. If they aren't, I'll make sure everything reaches QA by 12/11. If any column turns out to need data the reports don't currently pull, I'll let you know right away.

I'm also following up with Lekkala on the record retention script in QA, so #244 can be tested before the freeze as well.

Thanks!
