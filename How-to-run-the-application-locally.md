## Set environment to Development
Run the following command to set environment variable ASPNETCORE_ENVIRONMENT to "Development".  
```Powershell
PM> $Env:ASPNETCORE_ENVIRONMENT = "Development"
```

## Set up database
### Create the database
1. Create a database with the name `aiad`
1. Create a user `aiad_app` with password `Password1`
1. Grant the user read/write access to the database

### Run EF Migration to create and seed the database
If you have `dotnet-ef` installed, skip this step.
```Powershell
PS> dotnet tool install --global dotnet-ef --version 3.0.0
```

Run the following:
```Powershell
PS> cd src\AIAD.Library.Data\
PS> dotnet ef migrations add InitialCreate --startup-project "../AIAD.Api" --context "ApplicationDbContext" --output-dir "Data/Migrations"
PS> dotnet ef database update --startup-project "../AIAD.Api" --context "ApplicationDbContext"
```
