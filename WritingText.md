ENHANCEMENT – search on the BSC requests pages (not in legacy; document it as an intentional enhancement in docs/LEGACY-MAPPING.md and CHANGELOG.md).

1. "Go to Record #" quick lookup:
   - A small input + button in the BSC Requests page header (and in the home page Open Requests section bar).
   - Accepts digits only (max 10); invalid input shows an inline message, no API call.
   - On submit, open /bsc/requests/{recordNumber}. The existing details endpoint already enforces BscAccess and returns 404 → "Record not found".

2. Search inside the requests list:
   - A search box above the table ("Search by Record # or Customer"), debounced (~400 ms), minimum 2 characters, maximum 100.
   - SERVER-SIDE across the whole filtered category (not only the current page); combines with the five filters; resets to page 1; kept in the URL like the other list state; included in "Clear filters".
   - Backend: optional `search` parameter on GET /api/v1/bsc/requests (and /filter-options so the dropdowns match the searched list).
     • Digits only → exact match on Record # OR customer LIKE; otherwise customer LIKE only.
     • Typed parameters only; escape LIKE wildcards (%, _, [) in the user input; length validation (400 if > 100).
     • Read-only SQL constants in Queries/; SqlSafetyTests pass.
   - Show "No requests match your search." as the empty state.

Tests: digits/text/empty/too long/wildcard characters (%, _, [ treated literally), search + filters + paging together, quick lookup validation, unauthorised user (403 on list, 404 on record).

SECURITY CHECKLIST (mandatory – report each item as PASS / N/A with file:line):
1. Authentication + authorisation enforced server-side on every new endpoint (deny by default; 404 for records the user may not see).
2. Input validation: whitelists for any field/sort/filter names, typed parameters, length/range limits; nothing from the client is used as SQL, a column name, a path or a URL.
3. SQL: parameterised read-only statements in Queries/; any write in a single transaction with rollback; SqlSafetyTests pass.
4. Output: no raw HTML rendering of data; safe redirects/back links only.
5. Sensitive data masked/minimised by default, never in logs, error responses, telemetry, URLs or browser storage; Cache-Control: no-store on sensitive responses.
6. Secrets: none in code, config or logs.
7. Errors: standard ProblemDetails with correlation ID, no internal details.
8. Security headers and the nonce CSP intact; no inline scripts/styles.
9. Dependencies: no vulnerable packages; new packages at least 7 days old.
10. Tests prove the security behaviour (unauthorised, invalid input, NULL/empty, boundary cases).

Report ADDED / CHANGED / REMOVED files with file:line, and build/test/lint/typecheck/audit results. Do not start servers. Do not commit or push.
