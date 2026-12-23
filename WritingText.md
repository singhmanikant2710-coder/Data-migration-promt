Phase 3 browser test fails: opening /bsc/requests?groupBy=Status&key=In+Progress shows "We could not load the filter values" and "We could not load the requests" (references 2ea654ce71904b29bded83b15f31bdbe and ee0237e6d07e4e1ba847c3f2bf9a327b). The same happens for TMSO = Unassigned. The home page cards work.

Please:
1. Find the root cause from the API logs for those correlation IDs (status code, exception). My guess is a 403 from the BscAccess policy because the Local Test User does not exist in DEV dbo.Users – confirm or correct this.
2. If it is the access check: in the Local environment ONLY, let me configure the local test identity through user-secrets/appsettings.Local.json (e.g. LocalTestUser:EmployeeNumber) so the real DatabaseLookup chain runs for a real DEV BSC user. Do NOT bypass or weaken the access check, and keep it impossible to use outside Local (existing startup guards + a test).
3. Frontend: a 403 must show a clear message ("You don't have access to BSC requests. Contact the application administrator.") instead of the generic load error; a 404 or 500 keeps the current behaviour. Add tests.
4. If the root cause is something else (500, SQL error), fix it and add a test that would have caught it.

Do not start servers. Report the root cause, the fix (file:line), how I set the local identity, and build/test results. Do not commit or push.
