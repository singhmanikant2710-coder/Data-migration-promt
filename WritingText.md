Confirmed by the client: TMDashboard must follow the SAME hosting, authentication and deployment standard as fhn-casrr. The infrastructure (Azure DevOps repo, pipeline, hosting resources, app registration) will be set up by the cloud team.

PHASE 1-ALIGN – PLAN ONLY (no file changes yet)

1. Read fhn-casrr (READ ONLY – do not modify anything there) and summarise exactly how it does:
   - Authentication and authorization (Entra ID / Azure AD JWT: token validation, app registration settings, scopes, how roles/AD groups reach the API, how the frontend signs in and calls the API – e.g. MSAL).
   - Hosting: how backend and frontend are built and run (Dockerfiles, container/App Service, Next.js output mode, ports, base paths, health checks).
   - CI/CD: azure-pipelines.yml, azure-pipelines/ and pipelines/ folders – stages, templates, variables/variable groups, environments, artifact and deployment steps.
   - Configuration and secrets: which settings come from pipeline variables / Key Vault / app settings, and per-environment files.
   - Repo-level files: .dockerignore, coverlet.runsettings, UI-PATTERNS.md, .vscode/, root .sln location, README/AGENTS conventions.

2. Produce a gap table: CASRR has | TMDashboard currently has | Change needed | Impact.

3. Produce the change plan to align TMDashboard with CASRR:
   - Replace Windows/Negotiate auth with CASRR's Entra ID approach. Keep the BscAccess policy (DatabaseLookup default) and plan how the employee number / display name will now be obtained (token claims vs AD service) – flag anything that needs the cloud team (app registration, group claims).
   - Replace the IIS-specific parts (both web.config files, static export + CSP hash script, IIS sections of DEPLOYMENT.md) with CASRR's hosting model. Keep query-string detail URLs only if still required; otherwise propose CASRR's routing.
   - Add Dockerfile(s), .dockerignore, azure-pipelines.yml and pipeline templates mirroring CASRR's structure, with TMDashboard names and clear PLACEHOLDERS for every resource the cloud team must provide (service connections, registry, resource names, variable groups, environments). Never copy CASRR resource names, IDs, secrets or URLs.
   - Add coverlet.runsettings, UI-PATTERNS.md (TMDashboard's own UI rules based on CASRR's style), .vscode/ launch/tasks, root .sln if CASRR uses that pattern.
   - List everything we must request from the cloud team (Gangai) as a clear checklist (app registration + redirect URIs + API scope, group claims for the AD groups, hosting resources per environment, pipeline/service connections, Key Vault/secrets, DNS/URLs).
   - List what stays unchanged (domain/application/infrastructure layers, SQL safety, tests, business rules).

RULES: plan only – do not create, change or delete any file in either repo; no temp files outside C:\Users\CC438\source\repos\TMDashboard; report in chat only; wait for my approval before implementing. "Do not commit or push."
