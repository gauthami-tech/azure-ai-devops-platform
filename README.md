# Terraform Azure Platform Foundation

## Overview

This project demonstrates how to provision a secure, production-ready Azure platform using Terraform.

The solution follows Infrastructure as Code (IaC) principles by deploying reusable Terraform modules for networking, Azure Kubernetes Service (AKS), Azure Container Registry (ACR), Azure Key Vault, Azure Storage, and monitoring.

This repository is part of my Azure DevOps portfolio, showcasing enterprise cloud infrastructure automation using Microsoft Azure.

---

## Architecture

```
                    Azure Subscription
                            │
                            ▼
                    Resource Group
                            │
        ┌───────────────────┼────────────────────┐
        │                   │                    │
        ▼                   ▼                    ▼
   Virtual Network     Azure Key Vault    Storage Account
        │
        ├──────────────┐
        │              │
        ▼              ▼
   Azure AKS      Azure Container Registry
        │
        ▼
   Azure Monitor
        │
        ▼
 Log Analytics Workspace
```

---

## Technologies

- Microsoft Azure
- Terraform
- Azure Kubernetes Service (AKS)
- Azure Container Registry (ACR)
- Azure Key Vault
- Azure Storage Account
- Azure Monitor
- Log Analytics
- Managed Identity
- Azure DevOps (CI/CD)
- Git

---

## Repository Structure

```
terraform-azure-platform/

├── modules/
│   ├── resource-group/
│   ├── networking/
│   ├── storage/
│   ├── keyvault/
│   ├── acr/
│   ├── aks/
│   ├── monitor/
│   ├── loganalytics/
│   └── managedidentity/
│
├── environments/
│   ├── dev/
│   ├── test/
│   └── prod/
│
├── pipelines/
│   └── azure-pipelines.yml
│
├── scripts/
│
├── providers.tf
├── versions.tf
├── backend.tf
└── README.md
```

---

## Features

- Modular Terraform design
- Remote Terraform state
- Multi-environment deployment
- Azure networking
- AKS deployment
- Azure Container Registry
- Azure Key Vault integration
- Azure Storage deployment
- Azure Monitor integration
- Enterprise tagging strategy
- CI/CD ready

---

## Azure Resources

| Resource | Purpose |
|----------|----------|
| Resource Group | Resource container |
| Virtual Network | Network isolation |
| Subnets | AKS, Applications |
| Network Security Groups | Network security |
| Azure Kubernetes Service | Container orchestration |
| Azure Container Registry | Docker image repository |
| Azure Key Vault | Secret management |
| Storage Account | Blob storage and Terraform state |
| Log Analytics | Centralized logging |
| Azure Monitor | Monitoring and alerts |

---

## Terraform Modules

### Resource Group

Creates the Azure Resource Group used by all services.

---

### Networking

Deploys:

- Virtual Network
- Subnets
- Network Security Groups
- Route Tables

---

### Azure Container Registry

Deploys:

- Premium ACR
- Secure image storage
- Private access (optional)

---

### Azure Kubernetes Service

Deploys:

- AKS Cluster
- System Node Pool
- User Node Pool
- Managed Identity
- Azure Policy
- Cluster Autoscaler

---

### Azure Key Vault

Creates:

- Azure Key Vault
- RBAC Authorization
- Soft Delete
- Purge Protection

Stores:

- API Keys
- Database Passwords
- Application Secrets

---

### Storage

Deploys:

- Storage Account
- Blob Containers
- Lifecycle Policies

---

### Monitoring

Creates:

- Azure Monitor
- Log Analytics Workspace
- Diagnostic Settings

---

## Environment Strategy

```
Development
        │
        ▼
Testing
        │
        ▼
Production
```

Each environment uses its own:

- tfvars
- backend
- state file
- variables

---

## Deployment Workflow

```
Developer

        │

Git Push

        │

Azure DevOps Pipeline

        │

Terraform Format

        │

Terraform Validate

        │

Terraform Plan

        │

Manual Approval

        │

Terraform Apply

        │

Azure Infrastructure Ready
```

---

## Security Best Practices

- Infrastructure as Code
- Managed Identity
- Azure RBAC
- Key Vault integration
- No secrets stored in code
- Remote Terraform State
- State locking
- Least privilege access
- Resource tagging
- Private networking (optional)

---

## Prerequisites

- Azure Subscription
- Terraform 1.6+
- Azure CLI
- Git
- Azure DevOps or GitHub

---

## Getting Started

Clone the repository

```bash
git clone https://github.com/<your-username>/terraform-azure-platform.git
```

Initialize Terraform

```bash
terraform init
```

Validate

```bash
terraform validate
```

Create a plan

```bash
terraform plan
```

Deploy

```bash
terraform apply
```

---

## Future Enhancements

- Azure AI Foundry
- Azure OpenAI
- Azure AI Search
- GitHub Actions
- Helm deployment
- Prometheus
- Grafana
- Azure Policy
- Azure Firewall
- Private Endpoints
- Defender for Cloud

---

## Learning Objectives

This project demonstrates practical experience with:

- Infrastructure as Code
- Azure Networking
- AKS
- Azure DevOps
- CI/CD
- Terraform Modules
- Azure Security
- Cloud Automation
- Enterprise Architecture

---

## Disclaimer

This repository is a personal learning project inspired by enterprise Azure cloud engineering practices.

No proprietary code, confidential information, patient data, or employer-specific configurations are included. All names, resources, and examples are fictional and intended solely for demonstration purposes.

---

## Author

**Your Name**

Lead Cloud Engineer | Azure | DevOps | Terraform | Kubernetes

LinkedIn: https://linkedin.com/in/yourprofile

GitHub: https://github.com/yourusername
