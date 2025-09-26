# Azure ML Guide

1. Create resource group:
```bash
az group create -n aas-azure-ml --location westus
``` 

2. Create workspace: 

Creates Storage Account, Key Vault, Log Analytics, Application Insights and Workspace.
```bash
az ml workspace create -n azure-ml-workspace --resource-group aas-azure-ml --location westus
```

3. 
