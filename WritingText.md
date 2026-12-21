## Human-curated facts (overrides workspace.generated.md)

### Stack
- Backend: .NET 8, Clean Architecture — `backend/` (Casrr.Domain, Casrr.Application, Casrr.Infrastructure, Casrr.Api). Solution: `casrr.sln` at repo root.
- Frontend: Next.js / React / **TypeScript** — `frontend/` (the probe's "javascript" label is wrong).
- Database: Azure SQL Managed Instance (SQL Server). App does not run migrations.
- PDFs: @react-pdf, one .tsx per report in `frontend/src/components/pdf/`, shared `pageSetup.ts` + `HtmlRichText.tsx`.
- Read `AGENTS.md` and `UI-PATTERNS.md` at repo root before changing code.

### Build / verify commands
- Backend: `dotnet build casrr.sln` ; tests: `dotnet test casrr.sln`
- Frontend (run in `frontend/`): `npx tsc --noEmit` ; `npm run lint` ; `npm run build`
- After a frontend build, restore `frontend/next-env.d.ts` and `frontend/tsconfig.tsbuildinfo` if rewritten.

### Rules
- Branch: `develop`. Never commit or push unless the developer explicitly asks.
- Never use `git add .` — commit with an explicit file list.
- Never commit: `test-data/`, `legacy/` (*.accdb), `devin-output/`, `frontend/tsconfig.tsbuildinfo`, `frontend/next-env.d.ts`, diagnostic SQL or temp harness files.
- Database changes: never change schema or data from the app. Write SQL only as idempotent scripts in `scripts/sql/` (with a matching rollback script) for the DBA team to run.
- Existing functionality must not break: smallest generic change, backward-compatible API contracts, NULL-safe saves, no edits to shared helpers unless discovery proves it is needed.
- Output reports and discovery stay in chat — do not write them into .txt or other files.
- `legacy/` is the old MS Access app (reference only). `discovery/`, `deliverables/`, `docs/` are documentation, not runtime code.
