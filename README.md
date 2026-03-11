# Azure Storage Deployment using ARM Templates

This project demonstrates deploying an Azure Storage Account using an ARM template.

## 🚀 Features
- Infrastructure as Code using ARM
- Parameterized deployment
- Reusable template
- Security-focused resource group naming

## 📦 Deployment

```bash
az deployment group create \
  --resource-group rg-security-dev \
  --template-file template.json \
  --parameters storageAccountName=<unique-name>
