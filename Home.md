Welcome to the azure-modern-web wiki!

## Goals of the project
Create a 'Starter' project for modern web applications that can be used to stand up a modern web application in a few minutes that demonstrates: 
- Hosting a Single Page Application (e.g. React, Vue, Angular, VanillaJs) on Azure Front Door
- Using Azure APIM (serverless ) to manage APIs endpoints that will be called by the SPA
- Using Azure Functions to create the API code that talks to data stored in geo-replicated Azure Storage and CosmosDB
- Using ARM templates to deploy infrastructure as code
- Using Key Vault for secret storage
- Using Application Insights for logging and telemetry
- Using GitHub repositories and actions for DevOps

Components of the starter project
- Azure Front Door - Hosting a simple Single Page Application with two pages - Products List and Service Status (written in Vue.js)
- Azure APIM (serverless ) to manage APIs endpoints that will be called by the SPA
- Azure Functions + Json data on an Azure storage account to provide approaching free, massively scalable API calls
  Suggested end-point: [Consumer Data Standards - Get Products API](https://consumerdatastandardsaustralia.github.io/standards/#get-products) 
  Note: full endpoint does not need to be implemented, simply enough to indicate a similar response.
- Azure Functions + CosmosDB to provide multi-region read API calls (no write required for demonstration)
  Suggested end-point: [Consumer Data Standards - Get Products API](https://consumerdatastandardsaustralia.github.io/standards/#get-status)
  Note: full endpoint does not need to be implemented, simply enough to indicate a similar response.
- KeyVault for secrets
- App Insights for logging and telemetry
- GitHub repos & Actions for DevOps

![Architecture Overview](https://github.com/azure-modern-apps/azure-modern-web/blob/master/docs/assets/architecture-overview.jpg)

Design Goals
- Keep it as simple as possible to demonstrate the goals of the project articulated above 