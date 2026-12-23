Phase 2 verified in the browser and accepted. Small fixes first (frontend only):
1. Replace the "View by X" toggle button with a segmented control [Status | TMSO | Product | Owner] that clearly shows the CURRENT grouping (accessible: role="tablist" or radio group, keyboard support).
2. Owner view shows "UNASSIGNED Implementation" twice (80 and 54) – keep like-for-like, but add Q-P2-2 to the Open questions in docs/LEGACY-MAPPING.md: "Owner grouping shows duplicate display names for different user IDs – confirm whether to merge."
3. Statistics card: no large empty area below the table; cards in that row align at the top and size to content.

PHASE 3 – BSC requests list and record details (like-for-like with legacy Details.aspx)

Step 1 – Discovery (read-only, report in chat before coding only if something is unclear; otherwise continue):
- Map Details.aspx / Details.aspx.vb completely with file:line: every query, list columns, filters, sorting, paging, record detail fields, status history, linked emails, any actions/buttons, and how Login.aspx category clicks pass parameters (including the employeenumber path).
- Confirm there are NO writes on Details; if any write exists, STOP and list it – do not implement writes in this phase.

Step 2 – Backend:
- GET /api/v1/bsc/requests?groupBy=&key=&page=&pageSize=&sort= → the same records legacy lists for a category (same filters, Complete1 = 0 logic, same status mapping), server-side paging and whitelisted sort columns.
- GET /api/v1/bsc/requests/{id} → record details + status history + linked email list (metadata only; email body/attachments come in Phase 4).
- Authorisation: protect these endpoints with the BscAccess policy (legacy had no authz on Details – this is a security fix; keep it configurable as already designed). Return 404 (not 403) for records the user may not see, to avoid ID probing.
- Read-only parameterised SQL constants in Queries/, SqlSafetyTests, unit/integration tests (paging bounds, sort whitelist, invalid id, unauthorised user, NULL fields).

Step 3 – Frontend:
- Make category names in the Open Requests Summary clickable → /bsc/requests?groupBy=…&key=… (enable the "BSC Requests" sidebar item and tile).
- Requests list page: CASRR-style table with header, filter chip showing the category, server-side paging/sorting, row click → details. Loading/empty/error states.
- Record details page: header with key fields, sections (request info, status history timeline/table, linked emails list – opening an email shows "Available in Phase 4"), back link preserving the list filter/page.
- NULL/empty values shown as "—", dates as M/d/yyyy like legacy.

Verification: compare list counts and at least 5 record detail pages with the legacy SQL on DEV (same approach as Phase 2), and list the comparison.

Rules as before (only inside C:\Users\CC438\source\repos\TMDashboard, do not start servers, no schema changes, no secrets, no temp files outside the folder). VERIFY + REPORT in chat: ADDED/CHANGED/REMOVED with paths, legacy vs new comparison, security and data-safety checklists, NULL/edge cases, build/test/lint/typecheck/audit results. End with "Do not commit or push."
