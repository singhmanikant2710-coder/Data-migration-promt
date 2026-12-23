Phase 3 accepted, pending my browser check. Two follow-ups, nothing else:

1. Flaky test: investigate StartupGuardTests.AdGroups_mode_without_groups_stops_startup. Find the root cause (shared state, port, environment variable, parallel test run, timing) and fix it so the test is deterministic. Run the full test suite 5 times in a row and report the results. Do not skip, retry-wrap or weaken the test.
2. The ADDED list shows "RequestsTable.tsx" twice under src/app/bsc/requests/_components/. List the exact file names in that folder.

Report the root cause and the fix (file:line). Do not start servers. Do not commit or push.
