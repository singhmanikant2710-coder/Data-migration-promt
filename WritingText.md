Subject: TM Dashboard Rebuild – Progress Update, Timeline and Open Points

Hi Srinivas,

I hope you are doing well. Please find below a summary of the progress on the TM Dashboard rebuild.

1. Code setup (completed)
- The new application is set up following the CASRR standard: .NET 8 Clean Architecture API (Domain / Application / Infrastructure / API layers) and a Next.js frontend, containerised for Azure App Service, with Microsoft Entra ID sign-in.
- Data access uses parameterised, read-only SQL (Dapper), with structured logging, correlation IDs, standard error handling and security headers.
- Azure DevOps pipeline YAML (build, test, lint, Veracode) is prepared as a reference for Gangai.
- The application runs locally against the DEV databases (TMSYSTEMS, TMBCS, OPS_STATUS) using the approved access. The code will be pushed once the Azure DevOps repository is created.

2. Legacy analysis
- I reviewed the legacy Web Forms code (release/5.5.1) and mapped every live page, query and AD group check. The live functionality is in 3 pages: Login (portal), Details (BSC records) and Emails (email viewer). Several pages are no longer in use and will not be migrated.
- During the analysis I found security gaps in the legacy code (dynamic SQL open to SQL injection, missing authorisation on the Details and Emails pages, plain-text connection strings, and customer documents stored in the source code). These are being fixed in the new application, without changing the business behaviour.

3. Screens and progress
| Screen | Scope | Status |
|---|---|---|
| Sign-in and app shell | Entra sign-in, header, navigation (CASRR look and feel) | Done |
| Home – Application Launcher | AD group-based application list | Done (Log In redirect in Phase 6) |
| Home – BSC Request Statistics | Today / MTD / YTD statistics, averages, inbox count | Done |
| Home – Open Requests Summary | Grouped by Status / TMSO / Product / Owner | Done |
| BSC Requests list | Category list with filters, paging and sorting | In progress |
| BSC Record details | Record information and linked emails | In progress |
| Email Viewer | Email body and attachments (Exchange service) | Pending |
| Daily Operations Status | Active / archived issues and subscription (the only write) | Pending |
| Quick Links, session warning, final hardening | Remaining portal items, Veracode, documentation | Pending |

- Every completed screen is checked against the legacy SQL on the DEV data. For example, the statistics and open-requests numbers match legacy in all 29 comparisons (1529 open requests in each grouping).
- Quality so far: 194 automated tests passing, 0 build warnings, 0 known package vulnerabilities.

4. Timeline (tentative)
- Development complete on DEV: Monday, 15 Feb 2027
- QA / UAT support: 16 – 26 Feb 2027
- PROD target: 12 Mar 2027 (depends on infrastructure, network access and change approval)

Reasons for the 15 Feb date:
- I will be on leave from 25 Dec to 3 Jan (organisation holiday), so active development resumes on 4 Jan.
- Each screen is rebuilt like-for-like and checked against the legacy SQL on DEV, so that no business logic or data is lost.
- The legacy security gaps listed above need to be fixed and tested, not just copied.
- The Email Viewer depends on the Exchange service, and the subscription feature is the only database write, so both need careful handling and testing.
- Final steps (Entra integration test, pipeline run, Veracode scan and fixes) depend on the infrastructure setup.
- I am using AI-assisted tooling to speed up coding, but the analysis, design decisions, verification and security review are done manually.

5. Blockers / dependencies
- Gangai: Azure DevOps repository, pipelines, App Service hosting, Entra app registration and the Azure subscription.
- Network: connectivity from Azure App Service to the on-prem SQL Servers and the Exchange email service. This is the main dependency for go-live.

6. Points needing your guidance (follow-up on the points shared earlier)
- Can the 14 applications marked as moved to the TMIS Portal be removed from the launcher?
- Is it fine to restrict the Details and Emails pages to BSC users only (security fix)?
- Could you please suggest a business or application contact for a few behaviour confirmations? For example, which time zone the "today" statistics should use (legacy uses the PROD SQL Server clock).

Please let me know if you would like a quick walkthrough of the application on my screen. I would be happy to show the progress.

Thank you for your support.

Regards,
Manikant Singh
