# terraform-multi-env-strategy
Production-ready Terraform setup for multi-environment deployment using workspaces, tfvars, and GitHub Actions.


# 🚀 Terraform Multi-Environment Strategy (Branch vs Workspace)

Managing multiple environments like **Dev, QA, Staging, and Production** is a common challenge in modern DevOps workflows.

In this project, I implemented a **scalable and production-ready Terraform setup** using:

- ✅ Single codebase  
- ✅ Environment-specific configurations  
- ✅ CI/CD automation (GitHub Actions)  
- ✅ EC2 + RDS provisioning  

---

## 📌 Problem Statement

How do we manage multiple environments in Terraform without:

- ❌ Duplicating code  
- ❌ Creating complex folder structures  
- ❌ Risking accidental production deployments  

---

## 🧩 Solution Overview

I explored two common approaches:

### 1️⃣ Branch-per-Environment

| Branch   | Environment |
|----------|------------|
| develop  | dev        |
| qa       | qa         |
| staging  | stage      |
| main     | prod       |

Each branch automatically deploys to its respective environment via CI/CD.

---

### 2️⃣ Single Branch + Workspaces (Implemented ✅)

A **single Terraform codebase** with:

- Environment-specific `.tfvars`
- Terraform **workspaces** for state isolation
- CI/CD pipeline dynamically selecting environment

---

## 📁 Project Structure

terraform-project/
├── .github/workflows/terraform-deploy.yml
├── env/
│ ├── dev.tfvars
│ ├── qa.tfvars
│ ├── stage.tfvars
│ └── prod.tfvars
├── modules/
│ ├── ec2/
│ │ └── main.tf
│ └── rds/
│ └── main.tf
├── main.tf
├── variables.tf
└── outputs.tf


---

## ⚙️ Environment Configuration

Different environments use different resource sizes:

| Environment | EC2 Type   | RDS Type     |
|------------|------------|--------------|
| Dev        | t3.micro   | db.t3.micro  |
| QA         | t3.small   | db.t3.small  |
| Stage      | m5.large   | db.m5.large  |
| Prod       | m5.xlarge  | db.m5.xlarge |

This is managed via:

env/dev.tfvars
env/prod.tfvars


---

## 🔄 CI/CD Workflow (GitHub Actions)

The pipeline:

1. Detects Git branch  
2. Maps branch → environment  
3. Selects Terraform workspace  
4. Applies correct `.tfvars`  

```yaml
case "$GITHUB_REF_NAME" in
  develop) ENV=dev ;;
  qa)      ENV=qa ;;
  staging) ENV=stage ;;
  main)    ENV=prod ;;
esac

🏗️ Infrastructure Created

This project provisions:

🖥️ EC2 instance (application server)
🗄️ RDS instance (PostgreSQL database)

Using reusable Terraform modules.

✅ Key Benefits
✔️ Single source of truth
✔️ No code duplication
✔️ Environment isolation via workspaces
✔️ Easy CI/CD automation
✔️ Scalable for future services
⚖️ Branch vs Workspace — My Take
Criteria	Branch Strategy	Workspace Strategy
Scalability	❌ Medium	✅ High
Maintenance	❌ Complex	✅ Simple
Risk	✅ Low	⚠️ Medium
CI/CD	✅ Easy	✅ Flexible

👉 Final Choice:
I prefer Workspace + tfvars approach for real-world scalable systems.

🚀 Future Improvements
🔐 Remote backend (S3 + DynamoDB)
🔑 Secrets management (AWS Secrets Manager)
🧪 Approval gates for staging/production
📊 Monitoring (CloudWatch / Prometheus)


👨‍💻 Author
Lead System Engineer | DevOps | Multi-Cloud (AWS, Azure, GCP)

If you found this useful, feel free to ⭐ the repo or connect!
