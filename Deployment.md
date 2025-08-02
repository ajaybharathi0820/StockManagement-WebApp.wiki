# 🚀 Azure Deployment Plan for Stock Management Application

## ✅ Architecture Overview
- **Frontend**: React (Vite)
- **Backend**: .NET Web API (DDD + Clean Architecture)
- **Database**: SQL Server (Azure SQL DB)

---

## 📁 Environment Structure

| Environment | Services Used          | Purpose                |
|-------------|------------------------|------------------------|
| UAT         | App Service + SQL DB   | Testing & QA           |
| PROD        | App Service + SQL DB   | Live production usage  |

---

## 🧱 Azure Services Used

| Service                 | Purpose                                 |
|-------------------------|-----------------------------------------|
| App Service (Web App)   | Host both React + API with CI/CD        |
| Azure SQL Database      | Cloud-hosted MS SQL DB                  |
| Application Insights    | Logging, monitoring, performance metrics|
| Azure Key Vault         | Secure storage for connection strings   |
| Resource Group          | Logical grouping of Azure resources     |
| Storage Account (opt.)  | File/blob backup if needed              |

---

## 💰 Estimated Monthly Cost

| Item                       | UAT        | PROD       |
|----------------------------|------------|------------|
| App Service Plan (B1)      | ₹600–900   | ₹900–1,400 |
| Azure SQL DB (S0/S1)       | ₹500–1,200 | ₹1,000–1,500|
| App Insights (basic usage) | ₹0–200     | ₹0–400     |
| **Total Estimate**         | ₹1,200–2,000 | ₹2,000–3,200 |

> You can scale services up/down as needed.

---

## 🔒 Security & DevOps Practices

- ✅ Authentication with Azure AD or Identity + JWT
- ✅ HTTPS with secure API endpoints
- ✅ Role/Policy-based authorization
- ✅ Store secrets in Azure Key Vault
- ✅ Use GitHub Actions or Azure DevOps for CI/CD

---

## 📊 Monitoring & Logging

- Enable **Application Insights** in your API
  - Track logs, exceptions, request performance
  - View real-time logs in Azure Portal

---

## ⚙️ CI/CD Options

| Tool            | Description                        |
|-----------------|------------------------------------|
| GitHub Actions  | Easy to use, free-tier available   |
| Azure Pipelines | Full-featured CI/CD pipelines      |
| Manual Deploy   | Not recommended for production     |

---

