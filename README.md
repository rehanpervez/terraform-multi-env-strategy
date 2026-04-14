# terraform-multi-env-strategy
Production-ready Terraform setup for multi-environment deployment using workspaces, tfvars, and GitHub Actions.

# 🚀 Terraform Multi-Environment Strategy (Branch vs Workspace)

Managing multiple environments like Dev, QA, Staging, and Production is a common challenge in modern DevOps workflows.

This project demonstrates a production-ready Terraform setup using:

- Single codebase  
- Environment-specific configurations  
- Terraform workspaces for isolation  
- CI/CD automation using GitHub Actions  
- EC2 + RDS provisioning  

---

## Problem Statement

How can we manage multiple environments in Terraform without:

- Duplicating code  
- Creating complex folder structures  
- Risking accidental production deployments  

---

## Solution Overview

### Approach 1: Branch-per-Environment

| Branch   | Environment |
|----------|------------|
| develop  | dev        |
| qa       | qa         |
| staging  | stage      |
| main     | prod       |

Each branch is mapped to an environment and deployed via CI/CD.

---

### Approach 2: Single Branch + Workspaces (Implemented)

- One Terraform codebase  
- Environment-specific tfvars files  
- Terraform workspaces for state isolation  
- CI/CD dynamically selects environment  

---

## Project Structure

terraform-project/
├── .github/workflows/terraform-deploy.yml  
├── env/  
│   ├── dev.tfvars  
│   ├── qa.tfvars  
│   ├── stage.tfvars  
│   └── prod.tfvars  
├── modules/  
│   ├── ec2/  
│   │   └── main.tf  
│   └── rds/  
│       └── main.tf  
├── main.tf  
├── variables.tf  
└── outputs.tf  

---

## Environment Configuration

| Environment | EC2 Type | RDS Type |
|------------|----------|----------|
| Dev        | t3.micro | db.t3.micro |
| QA         | t3.small | db.t3.small |
| Stage      | m5.large | db.m5.large |
| Prod       | m5.xlarge | db.m5.xlarge |

Configuration is handled using:

env/dev.tfvars  
env/qa.tfvars  
env/stage.tfvars  
env/prod.tfvars  

---

## CI/CD Workflow (GitHub Actions)

Pipeline steps:

1. Detect Git branch  
2. Map branch to environment  
3. Select Terraform workspace  
4. Apply correct tfvars  

Example logic:

case "$GITHUB_REF_NAME" in  
  develop) ENV=dev ;;  
  qa) ENV=qa ;;  
  staging) ENV=stage ;;  
  main) ENV=prod ;;  
esac  

---

## Infrastructure Created

- EC2 instance (application server)  
- RDS instance (PostgreSQL database)  

---

## Key Benefits

- Single source of truth  
- No code duplication  
- Environment isolation using workspaces  
- Simple and scalable CI/CD  
- Easy to extend  

---

## Branch vs Workspace Comparison

| Criteria     | Branch Strategy | Workspace Strategy |
|-------------|----------------|------------------|
| Scalability | Medium         | High             |
| Maintenance | Complex        | Simple           |
| Risk        | Low            | Medium           |
| CI/CD       | Easy           | Flexible         |

Final Choice: Workspace + tfvars approach is more scalable and production-friendly.

---

## Future Improvements

- Remote backend (S3 + DynamoDB)  
- Secrets management (AWS Secrets Manager)  
- Approval gates for production  
- Monitoring integration  

---

## Author

Lead System Engineer | DevOps | AWS | Azure | GCP  

If you found this useful, feel free to star the repo.
