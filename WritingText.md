Small fixes accepted. Answers to the Phase 3 questions:

1. Status history: (a) keep like legacy – no history section. Add Q-P3-2 to Open questions: "Legacy status history came from DOC_DB (dropped). Show history from BSC_DB.dbo.Status_Updates? – confirm with business."
2. Documents grid: leave it out. Note in docs/LEGACY-MAPPING.md that it was disabled in legacy and depended on DOC_DB.
3. Five extra filters: include them, implemented SERVER-SIDE because we add paging: the distinct values for each dropdown come from an endpoint over the full filtered result (not the current page), the selected values are sent as typed parameters and validated against a whitelist of filter fields (never used as column names). Changing a filter resets to page 1.
4. Status "Unassigned": keep exactly like legacy and add Q-P3-1 (link it to Q-P2-1).
5. Dates: list "Date Opened" as M/d/yyyy hh:mm tt (like legacy); everything else exactly as legacy formats it.

Additional points:
- Access: legacy checked BSC access only on the category click; Details.aspx itself was reachable by URL without a check. Enforce the BscAccess policy server-side on all Phase 3 endpoints, and confirm (file:line) that the DatabaseLookup mode follows the same chain as Login.aspx.vb:1155-1250 (employee number → Users → TMSO ID → TMSO assistants). Unknown or not-permitted record → 404; the UI shows "Record not found" with a link back to the portal (legacy redirected silently).
- Paging is new: default newest first (like legacy), page size 50 with options 25/50/100, total count shown. Sorting only on whitelisted columns.
- Keep the Owner inner join with dbo.Users and the open-only rule exactly like legacy.
- Linked emails: list From / Date / Subject ordered by date like legacy; the subject is not a link yet ("Available in Phase 4").

Proceed with Phase 3 implementation as specified in my previous message. Rules as before. VERIFY + REPORT in chat: ADDED/CHANGED/REMOVED with paths, legacy vs new comparison (list counts per grouping and at least 5 record detail pages), security and data-safety checklists, NULL/edge cases, build/test/lint/typecheck/audit results. Do not start servers. End with "Do not commit or push."
