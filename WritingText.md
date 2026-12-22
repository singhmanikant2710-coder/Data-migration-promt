
ROLE
You are a senior full-stack engineer. Build the foundation of a NEW application that replaces the legacy TMDashboard_WebApp (ASP.NET Web Forms, VB.NET). You already have the full read-only discovery report of the legacy app from this session – use it as the functional source of truth.

TARGET STACK
- Backend: .NET 8, Clean Architecture – TMDashboard.Domain, TMDashboard.Application, TMDashboard.Infrastructure, TMDashboard.Api (+ TMDashboard.UnitTests)
- Frontend: Next.js (App Router) + React + TypeScript
- Data: existing SQL Server databases only – SYSTEM_DB (TMSYSTEMS*), BSC_DB (TMBCS*), OPS_DB (OPS_STATUS*). Dapper with parameterised SQL.
- Auth: Windows/Negotiate authentication + AD-group-based authorization policies

USE OF THE CASRR REPOSITORY (fhn-casrr) – STRICT
- Use it ONLY as a reference for folder structure, layering, naming conventions, coding style, API/error-handling patterns and frontend layout patterns.
- Do NOT copy any CASRR database objects, entities, business logic, SQL, connection strings, configuration values, secrets, AD groups or test data.
- Do NOT modify the fhn-casrr repository in any way.

NON-NEGOTIABLE RULES
1. Work in a NEW, separate folder/repository for TMDashboard. Do NOT modify the legacy TMDashboard_WebApp code.
2. Do NOT commit or push. Do NOT write reports or notes into any file – report in this chat only.
3. NO schema changes. Do not create, alter or drop any table, view, procedure or index. If something seems needed, STOP and ask.
4. Data safety: the app is READ-ONLY on all databases except OPS_DB.Subscription. That single write must be one transaction (delete + insert, commit or full rollback) so a user can never lose their subscription on failure. No other INSERT/UPDATE/DELETE anywhere.
5. No secrets in code or in committed config. Connection strings and service URLs come from environment variables / user-secrets; appsettings.json contains placeholders only. Never print credentials.
6. Security by default:
   - Every SQL statement parameterised (no string concatenation). Validate all inputs server-side (types, ranges, allowed values / whitelists for groupBy and filter fields).
   - Every API endpoint requires authentication; record/email endpoints also enforce a BSC-access policy (same rule as legacy: BSC Users → TMSO ID → TMSO Assets). Make this policy configurable, because we are still confirming it with the business.
   - No stack traces or raw exception messages to the client – use ProblemDetails with a correlation ID; log details server-side.
   - Security headers (CSP, X-Content-Type-Options, X-Frame-Options/frame-ancestors, Referrer-Policy), HTTPS redirection, restrictive CORS (frontend origin only).
   - Email HTML must later be sanitised and rendered in a sandboxed iframe; attachments must be streamed, never written to disk (just plan this now).
   - Use only well-maintained packages with no known critical vulnerabilities; list every package and version you add.
7. Local development: the AD service and the Exchange inbox service are not reachable from developer machines. Put both behind interfaces (IAdDirectory, IBscInboxClient) with real implementations plus Development-only stub implementations, selected by configuration. The stubs must be impossible to enable outside the Development environment (fail fast at startup).
8. Like-for-like behaviour: keep all business rules from the discovery report (status mapping, stats definitions, sort orders, "TBD" ETA rule, 6:00 AM last-updated rule, launcher table, etc.). Do not invent new features. Anything unclear → list it as a question, do not guess.
9. Code quality: small, single-purpose classes and components, clear names, XML/TSDoc comments on public members, no dead code, no magic strings (constants/config), nullable reference types enabled, warnings as errors in the backend, strict TypeScript in the frontend.

PHASE 1 SCOPE (do only this, then stop)

A. Plan (before writing code) – reply in chat with:
   - Final folder/project structure (tree) and what goes in each layer.
   - List of all API endpoints for the full app (method, route, purpose, auth policy) mapped to the legacy feature.
   - List of all frontend routes/pages and main components mapped to legacy screens (Portal, Requests list, Record details, Email viewer).
   - Configuration keys you will use (names only).
   - Packages you will add (name + version + why).
   - Open questions.
   Then WAIT for my approval before step B.

B. After approval, implement the foundation only:
   - Solution + all projects, references, Directory.Build.props (nullable, warnings as errors, analyzers).
   - Api: Negotiate auth, authorization policies (BscAccess configurable), global exception handler → ProblemDetails, correlation ID, structured logging, health endpoint, security headers, CORS, Swagger in Development only.
   - Infrastructure: Dapper connection factory for SYSTEM_DB, BSC_DB, OPS_DB (read-only by default); IAdDirectory + IBscInboxClient with real + Development stub implementations.
   - First vertical slice end-to-end: GET /api/me and GET /api/applications (System_Names where in_use = 1, ordered by sys_name), with unit tests.
   - Frontend: Next.js app shell – professional, clean layout (header with app name and user name, main content area, footer), responsive, accessible (keyboard + screen-reader friendly), consistent spacing/typography, loading/empty/error states, an API client layer with typed DTOs, and the Portal page showing the welcome name and the application drop-down from the API (Log In action can be a placeholder for now).
   - README: how to run backend and frontend locally (env variables/user-secrets, Development stubs).

PHASE 1 VERIFY + REPORT (in chat, no files)
- Root-cause/decisions summary.
- ADDED: every file created (path) with one-line purpose.
- CHANGED/REMOVED: should be none outside the new folder – confirm.
- Security checklist: each rule above → how it is met (file:line).
- Data-safety checklist: confirm no write statements exist yet and no schema changes.
- Build/test results: dotnet build, dotnet test, npx tsc --noEmit, npm run lint, npm run build.
- Screenshots or description of the Portal page.
- git status (new folder only).
- Next phases you propose (Phase 2: BSC stats + queue summary; Phase 3: requests list + record details; Phase 4: email viewer; Phase 5: ops issues + subscription; Phase 6: launcher + hardening + tests).
- End with: "Do not commit or push."

1. Create a NEW folder named "TMDashboard" at C:\Users\CC438\source\repos\TMDashboard and build the entire new application inside it. Do NOT create or modify anything outside this folder. Do NOT modify the legacy TMDashboard_WebApp code.

- Confirm every new file is inside C:\Users\CC438\source\repos\TMDashboard and nothing outside it was created or changed.
