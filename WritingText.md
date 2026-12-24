
Accepted. Three follow-ups:

1. Wording check: the report says "loading, failed or unavailable inbox states hold the statistics back". Confirm the actual behaviour: the statistics rows must render as soon as /stats returns, regardless of the inbox state (loading/failed/unavailable). Point me to the test (file:line) that proves it.
2. File names: earlier reports named frontend/src/lib/loadErrors.ts and backend/tests/TMDashboard.Api.Tests/TestSupport/ApiFactory.cs; this report names loaderErrors.ts and backend/tests/TMDashboard.Tests/Tests/Support/ApiFactory.cs. List the exact paths that exist and confirm there are no duplicate files.
3. Connection warm-up: yes. Add a hosted service that, at API start-up, opens and closes one connection to each configured database (SystemDb, BscDb, OpsDb) in the background:
   - It must NOT block or delay start-up and must NOT fail the app if a database is unreachable (log a warning with the database name only, never the connection string).
   - Read-only, no queries beyond opening the connection (or SELECT 1), with a short timeout.
   - Can be switched off by configuration (on by default), with tests.
   No caching.

Then continue with the UI polish prompt I sent (table headers, alignment, sticky header, typography consistency). Do not start servers. Report CHANGED files (file:line) and test results. Do not commit or push.
