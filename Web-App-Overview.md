✅ Solution Structure

StockManagement.sln  
│  
├── src/  
│   ├── Modules/  
│   │   ├── Polisher/  
│   │   │   ├── Polisher.Domain/  
│   │   │   ├── Polisher.Application/  
│   │   │   ├── Polisher.Infrastructure/  
│   │   │   └── Polisher.API/  
│   │   ├── BagType/  
│   │   │   ├── BagType.Domain/  
│   │   │   ├── BagType.Application/  
│   │   │   ├── BagType.Infrastructure/  
│   │   │   └── BagType.API/  
│   │   ├── Item/  
│   │   │   ├── Item.Domain/  
│   │   │   ├── Item.Application/  
│   │   │   ├── Item.Infrastructure/  
│   │   │   └── Item.API/  
│   │   └── ... other modules ...  
│   │  
│   ├── Identity/  
│   │   ├── Identity.Domain/  
│   │   ├── Identity.Application/  
│   │   ├── Identity.Infrastructure/  
│   │   └── Identity.API/  
│   │  
│   ├── BuildingBlocks/  
│   │   ├── SharedKernel/         # Common base entities, interfaces, abstractions  
│   │   └── Common/               # Utilities, constants, exceptions, etc.  
│   │  
│   └── StockManagement.API/      # Composition Root / Entry Point (Hosting layer)  
│       ├── Program.cs  
│       ├── appsettings.json  
│       └── Middlewares/  
│           └── ExceptionHandlingMiddleware.cs  
  
  


✅ Technologies & Tools

* .NET 8 Web API
* EF Core with Code-First
* CQRS + MediatR
* AutoMapper
* FluentValidation
* JWT Authentication
* Swagger + API Versioning
* Serilog or ILogger
* xUnit for Testing

# Setup - Solution

# Step 1: Create the root folder and solution  
mkdir StockManagement  
cd StockManagement  
dotnet new sln -n StockManagement  

# Step 2: Create Polisher Module  
mkdir -p src/Modules/Polisher  
dotnet new classlib -n Polisher.Domain -o src/Modules/Polisher/Polisher.Domain  
dotnet new classlib -n Polisher.Application -o src/Modules/Polisher/Polisher.Application  
dotnet new classlib -n Polisher.Infrastructure -o src/Modules/Polisher/Polisher.Infrastructure  
dotnet new webapi -n Polisher.API -o src/Modules/Polisher/Polisher.API --no-https  

# Step 3: Add to solution  
dotnet sln add src/Modules/Polisher/Polisher.API/Polisher.API.csproj 

# Step 4: Add references  
dotnet add src/Modules/Polisher/Polisher.Application reference src/Modules/Polisher/Polisher.Domain  
dotnet add src/Modules/Polisher/Polisher.Infrastructure reference src/Modules/Polisher/Polisher.Application  
dotnet add src/Modules/Polisher/Polisher.Infrastructure reference src/Modules/Polisher/Polisher.Domain  
dotnet add src/Modules/Polisher/Polisher.API reference src/Modules/Polisher/Polisher.Application  
dotnet add src/Modules/Polisher/Polisher.API reference src/Modules/Polisher/Polisher.Infrastructure  

# Step 5: Identity Module  
mkdir -p src/Identity  
dotnet new classlib -n Identity.Domain -o src/Identity/Identity.Domain  
dotnet new classlib -n Identity.Application -o src/Identity/Identity.Application  
dotnet new classlib -n Identity.Infrastructure -o src/Identity/Identity.Infrastructure  
dotnet new webapi -n Identity.API -o src/Identity/Identity.API --no-https  

dotnet sln add src/Identity/Identity.API/Identity.API.csproj 
 
dotnet add src/Identity/Identity.Application reference src/Identity/Identity.Domain  
dotnet add src/Identity/Identity.Infrastructure reference src/Identity/Identity.Application  
dotnet add src/Identity/Identity.Infrastructure reference src/Identity/Identity.Domain  
dotnet add src/Identity/Identity.API reference src/Identity/Identity.Application  
dotnet add src/Identity/Identity.API reference src/Identity/Identity.Infrastructure  

# Step 6: Shared Kernel & Common  
mkdir -p src/BuildingBlocks  
dotnet new classlib -n SharedKernel -o src/BuildingBlocks/SharedKernel  
dotnet new classlib -n Common -o src/BuildingBlocks/Common  
dotnet sln add src/BuildingBlocks/*/*.csproj  

# Step 7: Composition Root  
dotnet new webapi -n StockManagement.API -o src/StockManagement.API --no-https  
dotnet sln add src/StockManagement.API/StockManagement.API.csproj  


# DB Migrations

## Unblock execution policy
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process

## Add initial migration for Polisher module
.\PSScripts\Add-ModuleMigration.ps1 -ModuleName "Polisher" -MigrationName "InitialCreate" -DbContext "PolisherDbContext"

## Add later migration for Polisher
.\PSScripts\Add-ModuleMigration.ps1 -ModuleName "Polisher" -MigrationName "AddEmailToPolisher"

## Run migration for another module (future)
.\PSScripts\Add-ModuleMigration.ps1 -ModuleName "Inventory" -MigrationName "InitialCreate"

## Remove the Last Migration
dotnet ef migrations remove --project source/src/Modules/Polisher/Polisher.Infrastructure --startup-project source/src/StockManagement.API

or

.\PSScripts\Manage-ModuleMigrations.ps1 -Action RemoveLast -ModuleName "Polisher"


## Roll Back Database to a Previous Migration
dotnet ef database update PreviousMigrationName --project source/src/Modules/Polisher/Polisher.Infrastructure --startup-project source/src/StockManagement.API

or

.\PSScripts\Manage-ModuleMigrations.ps1 -Action Rollback -ModuleName "Polisher" -TargetMigration "InitialCreate"


## Drop the Database Completely
dotnet ef database drop --project source/src/Modules/Polisher/Polisher.Infrastructure --startup-project source/src/StockManagement.API

or 

.\PSScripts\Manage-ModuleMigrations.ps1 -Action DropDatabase -ModuleName "Polisher"




