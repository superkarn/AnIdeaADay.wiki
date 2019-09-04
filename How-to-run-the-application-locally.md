## Set environment to Development
Run the following command to set environment variable ASPNETCORE_ENVIRONMENT to "Development".  
```Powershell
PM> $Env:ASPNETCORE_ENVIRONMENT = "Development"
```

## Set up databases
### A3D
```Powershell
PS> cd <path-to-AIAD.Library.Data>
PS> dotnet ef migrations add InitialCreate --startup-project "../AIAD.Web" --context "ApplicationDbContext" --output-dir "Data/Migrations"
PS> dotnet ef database update --startup-project "../AIAD.Web" --context "ApplicationDbContext"
```
