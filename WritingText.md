Veracode static scan casrr/api-20261124.3 (app webapp-casrr, sandbox casrr/api-qa) reports 37 flaws, mostly on code added in recent UAT work. Triage ALL 37 and fix the real ones. Do not break any existing behaviour.

Known flaws (see Veracode for the full list):
- CWE-89 (High) page.tsx:29 – identify which page.tsx.
- CWE-80 XSS: ChecklistSection.tsx:202, CollateralSection.tsx:247, CovenantsSection.tsx:972, CrmRatingsSection.tsx:287, CustomerInfoSection.tsx:471, KeyRisksSection.tsx:144, PolicyExceptionsSection.tsx:691, RegulatoryTrackingSection.tsx:207, RepaymentSection.tsx:151 (ScorecardsSection.tsx:704 is already "Mitigation Approved" – same pattern).
- CWE-601 Open Redirect: ReviewInfoSection.tsx:156, TransactionsSection.tsx:271, review-info page.tsx 752/1336/1475/1545, reportExcelSheets.ts 276/317/357, CroProductionSummaryPDF.tsx:201, CrmFindingsForManagementPDF.tsx:322.

FOR EACH FLAW (read-only first): show the exact flagged line (file:line), the data flow from source to sink, and classify it:
A) REAL – fix with the smallest change using the existing safe patterns: lib/navigation.ts safe navigation helper for any router.push/replace/window.location with a built URL (same as the earlier CWE-601 fix); lib/htmlSanitize.ts (DOMPurify) for any HTML rendered with dangerouslySetInnerHTML/innerHTML (incl. the #262 paste clean-up and RichTextEditor); parameterised queries for any SQL.
B) FALSE POSITIVE – explain why, in Veracode "Mitigate by Design" wording (technique + specifics + remaining risk), ready to paste. Reuse the approved ScorecardsSection.tsx:704 wording where the pattern is the same.

Fix all A items. No functional change on screen; same URLs, same rendering.
Report in chat: a table of all 37 (ID, CWE, file:line, A/B, fix or mitigation text), CHANGED (file:line), npx tsc --noEmit, npm run build, unit tests, git status. Do not commit or push.
