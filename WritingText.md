Hi Nitika,

Here's the exact CASRR status, confirmed with Geoff:

- Geoff confirmed today: "The team has not identified any bugs that we have not already addressed", and he is very happy with how all the enhancements work in QA.
- All UAT issues are closed in the UAT log, including #244 (Record Retention), which Geoff tested and closed after the QA script was run.
- Two small follow-ups requested by Geoff are fixed and deployed to QA: the CRM Final Memos Excel file name and the Sample Year filter default on Load Samples.

Remaining steps for Production:
1. Prod deployment of the current release after the code freeze (freeze ends 1/11), through the Change Request.
2. Prod DBA ticket for the record retention script – I've requested Ashok to raise it based on the QA ticket.
3. Geoff to add the required Selections rows in Prod (as done for QA).

So from a development and UAT perspective, CASRR is complete; only the Prod release steps are pending. I'll keep you posted on the CR and Prod ticket.

Thanks,
Manikant
