- [Set environment to Development](#Set-environment-to-Development)
- [Set up database](#Set-up-database)
- [Set up AWS Cognito](#Set-up-AWS-Cognito)
- [Set up Auth0](#Set-up-Auth0)
- [](#)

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

## Set up AWS Cognito
- Create an AWS account
- Go to Cognito console page
- Create a user pool
- Create a new App client (for testing)
- Under "App integration" -> "Resource servers"
    - Add the following scopes
        - `ideas:read`
        - `ideas:write`
        - `comments:read`
        - `comments:write`
        - `lookUpValues:read`

For more info, see [here](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-app-integration.html)

## Set up Auth0
- Create an account at [Auth0](https://auth0.com/)
- Create a new Application
- Create a new API
    - Add the following permissions
        - `add:ideas`
        - `delete:ideas`
        - `read:ideas`
        - `update:ideas`
        - `add:comments`
        - `delete:comments`
        - `read:comments`
        - `update:comments`
        - `read:lookUpValues`
    - Give the Application access to the API, including all permissions
- Update the following config/settings in the code

|Location |Key |Value |
|---------|----|------|
|appsettings.json| `Auth0.Domain` | Auth0 Application's `Domain`|
|appsettings.json| `Auth0.ApiIdentifier` | Auth0 API's `Identifier`|
|Postman| `auth0.apiIdentifier` | Auth0 API's `Identifier`|
|Postman| `auth0.domain` | Auth0 Application's `Domain`|
|Postman| `auth0.clientId` | Auth0 Application's `Client ID`|
|Postman| `auth0.clientSecret` | Auth0 Application's `Client Secret`|

