git status
git restore frontend/next-env.d.ts frontend/tsconfig.tsbuildinfo

git add backend/src/Casrr.Infrastructure/SqlServer/SqlCrmFindingsObservationsReportRepository.cs \
        backend/src/Casrr.Infrastructure/SqlServer/SqlChecklistQuestionnaireReportRepository.cs \
        backend/src/Casrr.Infrastructure/SqlServer/SqlCovenantsSummaryReportRepository.cs \
        backend/src/Casrr.Infrastructure/SqlServer/SqlManagementSummaryReportRepository.cs \
        backend/src/Casrr.Infrastructure/SqlServer/SqlCovenantViolationsReportRepository.cs

git diff --cached --name-only
git commit -m "Reports: remove silent TOP row caps so CRM Findings & Observations (and related reports) return all records for the selected date range"
git push origin develop


Fixed. CRM Findings & Observations (and CRM Findings Only) returned only the 250 most recent reviews, so older months in a longer date range were cut off. The limit has been removed and the report now returns all matching records for any date range. The same hidden limit was removed from Checklist Questionnaire and a few other reports. Tested in Dev: January–September now returns all months (Completed 455 rows, Finalized 545 rows).

CRM Findings for Management had no such limit. It shows only items at level "Finding" (Key Findings and Observations are excluded by design, per Bug 208/217), so months that contain only Observations or Key Findings will not appear in this report.


Hi Geoff,

Quick update on the Excel follow-up items:

1. Date filter – CRM Findings & Observations: Fixed. The report was limited to the 250 most recent reviews, which is why only the last 3–4 months appeared for longer date ranges. It now returns all records for the selected range (tested in Dev for January–September).

2. CRM Findings for Management: This report has no such limit. It lists only items at level "Finding" – Key Findings and Observations are excluded by design (Bug 208/217) – so a month with only Observations or Key Findings will not appear. If you still see a month missing that you expect, please send me the filters you used and I'll check it right away.

One note: when Review Status is left blank, the Start/End dates are not applied (the report returns all completed reviews). Please let me know if you'd like the dates to apply even when no status is selected.

I'm now working on the remaining items (Review Status on the Filters tab, Finalized Date format, and the new columns) and will keep you posted. Everything is on track for QA before the freeze.

Thanks,
Manikant
