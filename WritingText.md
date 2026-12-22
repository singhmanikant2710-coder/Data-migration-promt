$env:ConnectionStrings__SystemDb="Server=FEDV2K16SQL01\SQLDEV01;Database=TMSYSTEMSDEV;Integrated Security=true;TrustServerCertificate=true;"

$env:ConnectionStrings__BscDb="Server=FEDV2K16SQL01\SQLDEV01;Database=TMBCSDEV;Integrated Security=true;TrustServerCertificate=true;"

$env:ConnectionStrings__OpsDb="Server=FEDV2K16SQL01\SQLDEV01;Database=OPS_STATUS_DEV;Integrated Security=true;TrustServerCertificate=true;"

dotnet run --project backend/src/TMDashboard.Api/TMDashboard.Api.csproj

Running the API from my own terminal (`dotnet run --project backend/src/TMDashboard.Api/TMDashboard.Api.csproj` from the TMDashboard root) still fails with "ConnectionStrings:SystemDb/BscDb/OpsDb is not configured", so the user-secrets fix for the Local environment is not in place yet.

Please implement it now:
- Load user-secrets ONLY when the environment is "Local" (never in Development/QA/Production).
- Add a test proving user-secrets load in Local and not in any other environment.
- Confirm the default launch profile sets ASPNETCORE_ENVIRONMENT=Local.
- Do not start any servers; I run them myself.
Report the change (file:line) and build/test results. Do not commit or push.
