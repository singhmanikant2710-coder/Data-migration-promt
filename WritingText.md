dotnet user-secrets set "ConnectionStrings:SystemDb" "Server=FEDV2K16SQL01\SQLDEV01;Database=TMSYSTEMSDEV;Integrated Security=true;TrustServerCertificate=true;"

dotnet user-secrets set "ConnectionStrings:BscDb" "Server=FEDV2K16SQL01\SQLDEV01;Database=TMBCSDEV;Integrated Security=true;TrustServerCertificate=true;"


dotnet user-secrets set "ConnectionStrings:OpsDb" "Server=FEDV2K16SQL01\SQLDEV01;Database=OPS_STATUS_DEV;Integrated Security=true;TrustServerCertificate=true;"

dotnet user-secrets list
