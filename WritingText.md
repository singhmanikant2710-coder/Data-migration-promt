cd C:\Users\CC438\source\repos\TMDashboard\backend\src\TMDashboard.Api
dotnet user-secrets set "Authentication:LocalTestUser:EmployeeNumber" "CC438"
dotnet user-secrets set "Authentication:LocalTestUser:DisplayName" "Manikant Singh"
cd C:\Users\CC438\source\repos\TMDashboard
dotnet run --project backend/src/TMDashboard.Api/TMDashboard.Api.csproj
