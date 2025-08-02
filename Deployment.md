✅ Deployment Plan: Azure Setup (Prod + UAT)

🔧 1. Architecture Overview

Frontend: React (Vite) app

Backend: .NET Web API (Clean Architecture + DDD)

Database: SQL Server (Azure SQL DB)


🟦Azure (Best Overall for .NET + SQL Server + React) 

Feature | Azure App Service + SQL
-- | --
.NET Backend Hosting | ✅ Azure App Service (Web API)
-- | --
React Frontend Hosting | ✅ Azure Static Web Apps or App Service
-- | --
SQL Server | ✅ Azure SQL Database
-- | --
CI/CD | ✅ With GitHub Actions or Azure DevOps
-- | --
Test Environment | ✅ Create a staging slot or separate app
-- | --
Free Tier | ✅ Available with limits
-- | --
Cost Control | ✅ Pay-as-you-go, with scale options
-- | --


✅ Finalized 
* Frontend → Azure Static Web App (or App Service if dynamic)
* Backend API → Azure App Service
* SQL Server → Azure SQL Database (basic tier)
* Testing/UAT → Duplicate the above into a new resource group or use a staging slot
* CI/CD → GitHub Actions to deploy on push to main or dev

