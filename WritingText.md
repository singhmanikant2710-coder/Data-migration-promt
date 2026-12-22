The alignment plan (sections 1–6) is approved. Implement it with these decisions:

Q-A: Anonymous /health returning only "Healthy" (liveness, no details) + authenticated /health/ready with the database checks.
Q-B: The Entra app registration does not exist yet. Add a Local-only test sign-in (frontend + API) protected by the same guard as the stubs (startup must fail if enabled outside Local). Also implement the real MSAL/JWT flow exactly as in CASRR, driven by configuration, so we can switch to real Entra sign-in locally as soon as the dev app registration is available.
Q-C: Use the Entra "name" claim for the display name.
Q-D: Follow CASRR's pattern (browser sends the Graph token in a header), behind the IGraphUserProfile interface so an on-behalf-of implementation can replace it later without other changes.
Q-E: Skip CASRR's old root azure-pipelines.yml and pipelines/ scaffold.
Q-F: Split tests into one project per layer, matching CASRR (TMDashboard.Api.Tests, .Application.Tests, .Domain.Tests, .Infrastructure.Tests), each with coverlet.runsettings. Keep all 88 existing tests passing.
Q-G: Yes – add the validation stage (dotnet test, npm run typecheck, lint, npm audit) before the Docker build in CI.

Additional:
- The legacy AD SOAP service (plain HTTP) should not be needed in Azure: use token claims → Graph /me for account name, display name and employee number. Keep the SOAP client behind its interface and disabled by default; document it as a fallback only.
- The Exchange inbox service stays behind IBscInboxClient; document in DEPLOYMENT.md that it needs network connectivity from Azure.
- In DEPLOYMENT.md, add a clear "Network prerequisites" section (on-prem SQL servers per environment, Exchange inbox service) – this is a go-live blocker.
- Keep all existing rules: work only inside C:\Users\CC438\source\repos\TMDashboard, no temp files outside it, never copy CASRR resource names/IDs/URLs/secrets, no schema changes, read-only data access, report in chat only.

Report in the same VERIFY + REPORT format (ADDED / CHANGED / REMOVED with paths, security checklist, data-safety checklist, build/test/lint/typecheck/audit results, git status of the new folder only) and end with "Do not commit or push."
