Next batch – Geoff's marked-up files (read-only, do not copy, do not print data rows, do not scan other folders):
- <path>\CRM Summary for Management_new format.xlsx
- <path>\CRM Findings and Observations_new format.xlsx
- <path>\CRM Findings for Management_new format.xlsx
- <path>\CRM Summary ... .xlsx  (if found – otherwise tell me)

My reading (verify against the files – the files win if different):
1. CRM Summary for Management
   - Reviews tab: NEW Portfolio Segment (CORE_Reviews.Portfolio_sub_segment); MOVED Market, Portfolio, Portfolio Manager; any date columns at the far right (Completed / Approved / Finalized – use Review_approval_date for Approved).
   - Findings tab: NEW Customer #, Relationship Manager, Portfolio Manager, Portfolio, Portfolio Segment (CORE_Reviews fields).
   - CRM Summary and CRM Summary for Management share one Reviews layout today; if Geoff's two files now differ, split them using the existing per-report hook. Do not change CRM Summary unless its own file shows changes.
2. CRM Findings and Observations – Finding Counts tab: NEW Finding Description (CORE_Findings.Finding_description).
   - First check in the Dev DB (read-only) whether Finding_description is the same for every row of a Finding_code or is free text per finding. If it varies, adding it must NOT change the counts – tell me the options (e.g. standard description from the Selections/lookup for that code) and stop for my decision.
3. CRM Findings for Management – Findings tab: NEW Customer #, Relationship Manager, Portfolio Manager, Portfolio, Portfolio Segment (CORE_Reviews fields), Bank PD = MAX(CORE_Accounts.Bank_PD) and CAS PD = MAX(CORE_Accounts.CAS_PD) per review.
   - Reuse the existing Bank PD / CAS PD logic and percent format if another report (e.g. CRM Summary) already calculates it the same way; tell me if it differs.
4. The yellow "Review Status – Completed" row on each Filters tab is already done – no change.

Same rules as before: Phase 1 (exact required vs current column order per sheet, source availability file:line, any backend/SQL/model/type change needed, DB data types, questions) – then STOP for my confirmation. Then Phases 2–4: Excel only, real MM/DD/YYYY dates, empty cell for NULL, row counts unchanged, PDFs and other reports unaffected, builds, git status. Do not commit or push.



Next batch – Geoff's marked-up files are attached to this message:
- CRM Summary for Management_new format.xlsx
- CRM Findings and Observations_new format.xlsx
- CRM Findings for Management_new format.xlsx
- CRM Summary (new format) – attached if found; if not attached, tell me and leave CRM Summary unchanged.
Read them only (do not copy them into the repo, do not print data rows, do not scan other folders).
