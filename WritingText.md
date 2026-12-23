
UI shell is accepted and locked. Do not change the shell, sign-in page or layout unless a later phase needs it. Note for Phase 6: the empty area to the right of the Application Launcher is reserved for the Quick Links panel (legacy feature).

Before Phase 2:
- Upgrade the frontend to React 19 and the latest supported ESLint major compatible with the current Next.js version (packages at least 7 days old). Re-run typecheck, lint, build and npm audit.
- Make sure user-secrets load in the Local environment (if not already done), with a test.

PHASE 2 – BSC statistics and open-requests summary (like-for-like with legacy S2, S3a–d and the inbox count)

Backend:
- GET /api/v1/bsc/stats?groupBy=&key= → the 5 legacy rows in the same order: Requests Received, Requests Closed, Status Changes (Today / MTD / YTD), Average # of Days an Add Request is Open (Today column), Average # of Days to Complete Adds (YTD column). 0 or NULL shown blank; averages as integer days.
- Use the same date boundaries as legacy (start of today, start of month, 1 Jan of the current year) but computed safely as typed parameters – no string-built dates, no MDY dependency.
- The {Cat} filter (TMSO / Product / Owner / Status) via a whitelisted groupBy enum + parameterised key. Never accept column names from the client.
- GET /api/v1/bsc/inbox-count → GetBSCInbox count (3 attempts with back-off; on failure return "unavailable" so the UI hides the row, like legacy). LocalStub returns a fixed number.
- GET /api/v1/bsc/open-requests/summary?groupBy=Status|Tmso|Product|Owner → grouped open counts (Complete1 = 0), oldest date (M/d/yyyy), total. Keep the legacy status mapping ('' → Unassigned; In BSC / Back In BSC → BSC) and the Owner inner join behaviour. Same sort order as legacy.
- Read-only SELECTs only, SQL constants in Queries/, SqlSafetyTests must pass. Unit tests for date boundaries, status mapping, groupBy whitelist and blank-value rules.

Frontend (fill the existing placeholder cards, same design system):
- "BSC Request Statistics" card: table with Type / Today / MTD / YTD, header "BSC Tracking Requests" or "Requests For {key}" when filtered, Reset button, BSC Inbox Emails row only when available and not filtered.
- "Open Requests Summary" card: "{N} Open Requests", grouping toggle (Status → TMSO → Product → Owner), columns Category / # Records / Oldest Record. Clicking a number filters the statistics card (like legacy "Stats"). Clicking a category name will open the requests list in Phase 3 – for now show it as plain text.
- Loading, empty and error states; accessible tables.

Verification: compare the numbers with the legacy app on DEV (same day) for each grouping and at least two filters, and list the comparison in the report.

Rules as before (work only inside C:\Users\CC438\source\repos\TMDashboard, do not start servers, no schema changes, no secrets). VERIFY + REPORT in chat: ADDED/CHANGED/REMOVED with paths, legacy vs new comparison table, security and data-safety checklists, build/test/lint/typecheck/audit results. End with "Do not commit or push."
