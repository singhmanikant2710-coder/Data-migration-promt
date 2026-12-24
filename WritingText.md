This is a NEW request – please implement it now (I already approved the warm-up).

1. Point me to the test (file:line) proving the statistics rows render while the inbox is loading / failed / unavailable.
2. File paths: list the exact paths that exist for loadErrors.ts / loaderErrors.ts and for ApiFactory.cs (Api.Tests/TestSupport vs TMDashboard.Tests/Tests/Support). Confirm there are no duplicates; remove any duplicate and keep one.
3. Implement the DB connection warm-up: a hosted service that opens and closes one connection to SystemDb, BscDb and OpsDb in the background at API start-up. It must not block or delay start-up, must not fail the app if a database is unreachable (log a warning with the database name only, never the connection string), uses a short timeout, can be switched off by configuration (on by default), and has tests. No caching.
4. Implement the UI polish I sent earlier:
   - table headers never wrap ("Record #", "Records", "Oldest Record" on one line)
   - no wrapping for short values, ellipsis + tooltip for long text, consistent row height
   - right-aligned tabular numbers and dates
   - result count + "Clear filters" next to the category chip
   - sticky table header, row hover, record # as a brand link with focus ring
   - trim category labels (Owner label ends with a space)
   - one font family / type scale / colour tokens across the home page and child pages; breadcrumb "Home / BSC Requests / {category}"
   - clear active sort arrow with aria-sort
   - check at 1366×768 and 1920×1080
   Update UI-PATTERNS.md.

Do not start servers. Report ADDED / CHANGED / REMOVED files with file:line, and typecheck/lint/build/test/audit results. Do not commit or push.
