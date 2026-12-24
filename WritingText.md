Browser check passed except three search refinements (keep all security rules):

1. Record # search must be a PREFIX match: typing "70" lists every record whose Record # starts with 70 (e.g. 700407, 701180); typing the full number lists just that record. Text input keeps the customer "contains" match.
   - Backend: when the search is digits only, match CAST(RecNo AS varchar(10)) LIKE @prefix + '%' OR customer LIKE '%' + @text + '%'. Typed parameters only, LIKE wildcards in user input escaped (%, _, [), read-only SQL constant in Queries/, SqlSafetyTests pass. The search runs inside the already-filtered category, so no full-table scan.
   - Allow searching from 1 digit for Record # prefixes (text search still minimum 2 characters).
   - Tests: "70" prefix, full number, 1 digit, digits with wildcard characters, text search unchanged, search + filters + paging.

2. The search box is too wide: give it a fixed comfortable width (about 320–400px, max-w-md) on the toolbar row, left-aligned after the TOTAL pill; Rows per page stays right-aligned. On small screens it may take the full width.

3. Input limits: list search max 100 characters (unchanged); Go to Record # max 10 digits (int maximum 2,147,483,647 – show "Record # must be at most 10 digits" if longer). Do not truncate silently: show the inline message instead.

Report CHANGED files (file:line), the SQL change and test results. Do not start servers. Do not commit or push.
