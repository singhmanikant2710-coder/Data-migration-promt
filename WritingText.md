ROLE
You are a senior .NET architect performing a READ-ONLY discovery of a legacy application that we will rebuild as a modern app (.NET 8 Clean Architecture backend + Next.js/React/TypeScript frontend + SQL Server), the same way we rebuilt CASRR.

APPLICATION
- Name: TMDashboard_WebApp (Treasury Management sign-in portal and BSC request dashboard)
- Tech: ASP.NET Web Forms, VB.NET, .NET Framework 4.7.2, hosted on IIS, Windows Authentication
- Code: the folder provided (solution TMDashboard_WebApp.sln, project folder TMDashboard_WebApp, configs/dev|qa|prod/Web.config, cicd.properties)

STRICT RULES
1. READ-ONLY. Do not modify, create, delete, rename or format any file. Do not commit or push.
2. Do not write any report or notes into a file (.txt, .md or any other). Return everything in this chat only.
3. Do not try to build or run the app (it needs Windows/IIS/.NET Framework 4.7.2). Static analysis only.
4. NEVER print secrets. Mask every password, uid/pwd, connection-string credential, API key or token as "***". Show server and database names only.
5. Every claim must have evidence as file:line. If something is not in the code, write "NOT FOUND IN CODE". Do not guess; mark assumptions as "ASSUMPTION".
6. Note dead or commented-out code separately; do not treat it as live behaviour.

DELIVERABLE: return one structured report with these sections

1. Executive summary
   - What the app does, in 5–8 lines, for a non-technical reader.

2. File and component inventory
   - Table: File | Type (page/code-behind/user control/class/service reference/config) | Purpose | Live or Dead (with evidence).
   - Confirm which .aspx pages are actually compiled (listed in TMDashboard_WebApp.vbproj).

3. Screen-by-screen functional spec (for every live page)
   - URL/page name, purpose, who can access it.
   - Every UI control (dropdowns, grids, buttons, links, labels) and what it shows.
   - Every event handler (Page_Load, button clicks, grid events) with step-by-step logic in plain English.
   - Navigation: where each action redirects to, and under what condition.
   - Session/ViewState/query-string values used.

4. Authentication and authorization
   - How the Windows user is obtained (AUTH_USER etc.).
   - Full table of the application drop-down → appSettings key → AD group checked (IsInRole) → redirect URL key. Include EVERY Case in the Select Case.
   - Any other role or user checks (e.g. BSC Users / TMSO tables).
   - Behaviour when the user is not in a group or a lookup fails.

5. Data access (most important)
   For each connection (SYSTEM_DB, BSC_DB, OPS_DB, APT_DB, DOC_DB, PI_DB, any other):
   - Which config key, and whether it is actually used by live code.
   - Every SQL statement and stored procedure call: file:line, exact SQL (or proc name + parameters), tables, columns, READ or WRITE.
   - Table/column inventory per database: table | columns used | read/write | used by which page.
   - Any dynamic SQL or string concatenation (flag as SQL-injection risk).
   - Transactions, if any.

6. External integrations
   - Web service references (ADServices.asmx, ExchangeEmails.asmx, others): endpoint, operations called, inputs/outputs, retry logic, error handling.
   - File system usage (e.g. Emails attachment folder): path, read/write, cleanup.
   - Any other downstream site URLs (all appSettings site keys) and how they are used.

7. Configuration
   - Full list of appSettings keys and connectionStrings (names only, secrets masked) with dev / qa / prod differences in a table.
   - IIS/Web.config settings that affect behaviour (auth, session, custom errors, httpRuntime, etc.).
   - Build and deploy: what cicd.properties and the project file tell us (CloudBees/Jenkins/Ansible, artifacts).

8. Business rules and edge cases
   - Every validation, calculation, filter, sort, status mapping, and hard-coded value.
   - NULL handling and error handling per page; what the user sees on errors.

9. Dependencies
   - NuGet packages and assembly references with versions; flag anything outdated or unsupported in .NET 8.
   - Third-party controls/libraries (grids, AJAX toolkit, jQuery etc.).

10. Technical debt, security and risk findings
   - Plain-text credentials in config, HTTP (non-TLS) calls, SQL injection, missing error handling, missing logging/audit, files never cleaned up, commented-out code, hard-coded URLs/emails.
   - Severity: High / Medium / Low, with file:line.

11. Target design proposal (.NET 8 Clean Architecture + Next.js, same pattern as CASRR)
   - Proposed backend layers: Domain / Application / Infrastructure / Api, with the main entities, services, repositories and API endpoints (method + route + purpose) needed to cover ALL current functionality.
   - Proposed frontend pages/components mapped 1:1 to current screens.
   - Auth approach (Windows/AD group based policies) mapping every current AD check.
   - What can be dropped (dead features), what must be kept exactly (like-for-like), and suggested improvements (clearly marked optional).
   - Data: reuse existing databases/tables as-is (no schema change assumed); list any schema change that would be needed and why.

12. Effort estimate
   - Work breakdown (backend, frontend, auth, integrations, testing, deployment) with complexity (Low/Medium/High) and estimated days for ONE developer using AI-assisted coding. State assumptions.

13. Open questions for the business/technical team
   - Everything that cannot be confirmed from code (e.g. who else uses the OPS_STATUS tables, missing Report.aspx, Auth "TO CONFIRM" items), each with why it matters.

14. Test checklist
   - Regression scenarios the new app must pass to match current behaviour (per page, per AD group, per error case).

FORMAT
- Use headings and tables. Keep it factual and complete; do not skip any page, SQL statement or AD group.
- End with: "Analysis complete – no files were modified."
