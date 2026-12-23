Phase 2 accepted (pending my browser check). Answers:

1. Inbox: the commented-out inbox call in Login.aspx.vb:190-197 is MY local change to run the legacy app on my machine (the Exchange service is not reachable locally) – it is NOT the original code. The original legacy app calls GetBSCInbox (as in your discovery report). Keep the current implementation: call the service (3 attempts with back-off), hide the row if unavailable.
2. Stats filter on merged labels: keep it exactly like legacy for now. Add it to the open-questions list in docs/LEGACY-MAPPING.md ("Status = 'BSC'/'Unassigned' filter matches only exact stored text – confirm with business whether to include In BSC / Back In BSC / empty").
3. Time zone: keep "Eastern Standard Time" as the default for now, but add a clear TODO in DEPLOYMENT.md and the pipeline variable files: "Confirm the time zone used by the PROD SQL Server clock (legacy 'today' depends on it) – First Horizon HQ is Central Time." Do not change the logic.

No other changes. Do not start servers. Do not commit or push.
