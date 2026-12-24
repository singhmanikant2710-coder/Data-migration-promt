Record page verified in the browser – looks good. Please make these changes:

1. Page title: change "Record #701180" to "Request Details"; keep the large "Record #n" only in the summary card. Breadcrumb stays "Home / BSC Requests / {category} / Record #n".

2. Account Number masking with a reveal (eye) button – team decision:
   Backend:
   - GET /api/v1/bsc/requests/{recordNumber} returns the account number MASKED only: all characters except the last 4 replaced with "•" (e.g. ••••••••2357). Numbers of 4 characters or fewer are fully masked; empty/NULL stays empty ("—" in the UI).
   - New endpoint GET /api/v1/bsc/requests/{recordNumber}/account-number returns the full account number:
     • same BscAccess policy and same 404 rules as the details endpoint;
     • response header Cache-Control: no-store;
     • writes an audit log entry (user, record number, timestamp, correlation ID) – NEVER the account number itself.
   - Confirm (file:line) that account numbers never appear in logs, error responses or telemetry.
   Frontend:
   - Show the masked value with an eye icon button (aria-label "Show account number" / "Hide account number", keyboard accessible).
   - Clicking it calls the reveal endpoint and shows the full number; clicking again hides it. The full number is kept only in component state (not in the URL, local storage or any cache) and is hidden again when leaving the page.
   - Loading and error states for the reveal (error shows the standard message with the reference ID).
   Tests: masking rules (normal, ≤4 chars, empty/NULL, spaces), reveal endpoint authz (403/404), Cache-Control header, audit log written without the number, UI toggle.

3. Docs: in docs/LEGACY-MAPPING.md record this as an intentional deviation from legacy: "Account Number is masked by default (last 4 visible) with a reveal button; reveals are audit-logged." Mention it in CHANGELOG.md.

Report: ADDED / CHANGED / REMOVED files with file:line, the logging check, and build/test/lint/typecheck/audit results. Do not start servers. Do not commit or push.
