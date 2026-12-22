Hi Srinivas,

I hope you are doing well. Here is a quick update on the TM Dashboard migration, along with a few points where I need your guidance.

Analysis done:
- Completed the full code analysis of the current TM Dashboard Web App (ASP.NET Web Forms, VB.NET, .NET Framework 4.7.2, hosted on IIS).
- It has 3 active screens: the application launcher (AD group check and redirect), the BSC request dashboard with record details and emails, and the Daily Operations Status list with email subscription.
- It uses 3 databases (TMSYSTEMS, TMBCS, OPS_STATUS) and 2 services (AD and Exchange). No database schema changes are needed.
- I also ran the current application locally against the DEV databases to review all screens.

Work done so far:
- Set up the new application foundation locally, following the same pattern as CASRR (.NET 8 Clean Architecture backend + Next.js frontend).
- The base project builds successfully with all tests passing, and the first screen (welcome + application list) is in place.
- Nothing has been committed yet; I am waiting for the points below before finalising the setup.

Points where I need your guidance:
1. Hosting and deployment: should the new application follow the same standard as CASRR (Azure DevOps pipelines, container-based hosting and Entra ID login), or stay on IIS with Windows authentication like the current application?
2. Repository and environment setup: if you approve, I will reach out to Gangai to create the new Azure DevOps repository and pipeline, and to Ashok for the database access/logins needed for the new application (DEV/QA/PROD), the same way as for CASRR. Please let me know if anyone else should be involved.
3. Application launcher: 14 of the 24 applications in the drop-down now only show a "moved to TMIS Portal" message. Can these be removed from the new application?
4. The Home/Report page and the demo download links (Lockbox, First Deposit Plus) are not working in the current application. Are they still required?
5. Should the record Details and Emails pages be restricted to BSC users only? Currently any user can open them.
6. Who would be the business contact for any functional questions during development?

Blockers:
- No access blockers for development. Repository, DEV database and AD group access are in place. Thank you for your help with these.
- Point 1 (hosting/deployment standard) is the main item I need before continuing, as it affects the login method and deployment setup. The business logic work is not affected.

Thank you for your time and support.
