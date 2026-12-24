Browser check done – the premium UI looks good. Three changes (frontend only):

1. Remove the KPI strip from the home page (KpiStrip.tsx and its use in PortalPage.tsx, kpiCounts and its tests). It duplicates numbers already shown in the Open Requests and Statistics cards and is not part of the legacy scope. Keep the shared inbox loading only if the statistics card still renders independently of the inbox (keep the existing test).
2. Requests list column widths: RM mostly shows "—" but takes a wide column. Give RM a narrow width and give the space to Customer, Received By and Product so fewer values are truncated. Keep: no horizontal scroll at 1366px+, ellipsis + tooltip.
3. Statistics card: row labels must never truncate ("Average # of Days an Add Request is Open" must show in full) – let the label column take the remaining width, or wrap the label to two lines inside the row while keeping the numbers aligned.

Report CHANGED/REMOVED files and typecheck/lint/build/test results. Do not start servers. Do not commit or push.
