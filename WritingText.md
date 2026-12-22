Plan A1–A8 is approved with the changes and answers below. Then start Phase B.

ANSWERS TO OPEN QUESTIONS
Q1. You may run READ-ONLY queries against INFORMATION_SCHEMA on the DEV databases (FEDV2K16SQL01\SQLDEV01) to confirm System_Names columns. SELECT only, nothing else. Use explicit column names, never SELECT *.
Q2. Implement BscAccess with Mode = DatabaseLookup (legacy rule, default) and AdGroups, selectable by configuration. Do not add the combined mode yet. Final rule is pending business confirmation.
Q3. Use bare group names exactly as in the legacy config (IsInRole). Keep group names in configuration per environment.
Q4. /health must also require authentication (the IIS site will have anonymous access disabled). Return only "Healthy"/"Unhealthy", no details.
Q5. Hosting is not confirmed yet. Design for on-premise IIS on Windows with Windows authentication (same as legacy, servers dc0dtmu02/03). Recommended option: Next.js static export (output: "export") served by IIS, with the API as an IIS application under the same site (e.g. /TMDashboard for UI and /TMDashboard/api for the API). This removes Node from the server and the need for CORS in QA/Production. Keep CORS configuration-driven for local development only. Move the CSP from the per-request nonce proxy to IIS response headers (web.config) using a strict policy compatible with static export. If static export blocks any planned feature, STOP and explain before choosing another option.
Q6. Yes – use a separate least-privilege connection string (ConnectionStrings:OpsSubscriptionWriteDb) only for the subscription write. If AD returns no display name, reject the request with a clear error and make NO change (do not delete the existing subscription).
Q7. 3 attempts with exponential back-off, plus a timeout, all configurable.
Q8. Do not implement the ?REC= deep link now. Keep it out of scope until confirmed.
Q9. Use the SAME major versions as fhn-casrr for Next.js, React, TypeScript, Tailwind CSS and ESLint (read its package.json; do not modify it). Run npm audit and report any finding.
Q10. Footer: "© {current year} First Horizon National Corporation. All Rights Reserved." with the year computed at build/runtime.
Q11. Stay on SQL logins for now; credentials only via user-secrets/environment variables, never in files.
Q12. XML/TSDoc comments only. No legacy-style file header blocks.

ADDITIONAL REQUIREMENT – COMPLETE, REPO-READY FOLDER
This folder will be copied as-is into a new Bitbucket repository, so it must contain every file needed from local development through deployment. In addition to A1, add:

Root
- README.md – overview, architecture diagram (text), prerequisites, local setup step by step, how to run tests, environment configuration, troubleshooting.
- AGENTS.md – rules for any AI/developer working in this repo: the NON-NEGOTIABLE RULES from my brief (read-only DB except subscription, no schema changes, no secrets, parameterised SQL only, no commits by agents, like-for-like behaviour), layering rules, coding conventions and the definition of done (build, tests, lint, tsc pass).
- .gitignore – must exclude bin/, obj/, node_modules/, .next/, out/, coverage, *.user, .vs/, .env, .env.local, any appsettings.*.local.json, publish output and any secrets file.
- .gitattributes, .editorconfig
- CHANGELOG.md (start at 0.1.0)

backend
- appsettings.json (placeholders only) plus appsettings.Development.json, appsettings.QA.json, appsettings.Production.json containing ONLY non-secret values (environment-specific AD group names from the discovery report, service endpoints, timeouts, CORS for Development only). Connection strings and passwords must NOT appear in any file.
- web.config for IIS (ASP.NET Core Module V2, hostingModel="inprocess", Windows authentication enabled, anonymous disabled, security headers, request limits, stdout logging off by default).
- Properties/launchSettings.json for local IIS Express / Kestrel with Windows auth.

frontend
- .env.example, .env.development, .env.qa, .env.production containing only non-secret values (API base path).
- next.config with static export settings and basePath for the IIS sub-path.
- web.config for the static site on IIS (Windows auth, anonymous disabled, CSP and other security headers, URL rewrite for client-side routes, MIME types).

deploy (new folder)
- docs/DEPLOYMENT.md – IIS prerequisites (.NET 8 Hosting Bundle, URL Rewrite), app pool settings (No Managed Code, identity), site/application layout, Windows authentication setup, how to set secrets on the server (environment variables), database permissions required per environment (read-only logins for SYSTEM/BSC/OPS, write only on OPS_STATUS.dbo.Subscription), AD groups required per environment, smoke-test checklist, rollback steps.
- scripts/publish.ps1 – builds and publishes backend and frontend into one release folder (Release configuration, runs tests first, fails on any error).
- ci/README.md – what a CI pipeline must run (restore, build, test, lint, tsc, publish, artifact). Do NOT invent CloudBees/Ansible configuration; leave clear TODO placeholders for the DevOps team, referencing the legacy cicd.properties format only as information.

sql
- scripts/sql/README.md stating that this application requires NO schema changes, and listing the exact permissions (GRANT statements as documentation only, not executed) the DBA must give to the application logins per database.

docs
- docs/ARCHITECTURE.md – layers, request flow, auth flow, data access rules, error handling, logging.
- docs/LEGACY-MAPPING.md – every legacy page/feature/query (S1–S16) → new endpoint/component/phase, plus features intentionally dropped.
- docs/SECURITY.md – how each security rule is implemented, and the legacy issues fixed (from discovery section 10).

Everything else in your plan stays as approved. Keep all Phase 1 rules: work only inside C:\Users\CC438\source\repos\TMDashboard, no commits, report in chat only, and end with the full VERIFY + REPORT section ("Do not commit or push.").
