# John Rugge

### Cloud DevOps Engineer | AWS · Azure · Terraform · GitHub Actions CI/CD · Docker · Kubernetes

London, UK · Open to Cloud DevOps Engineer and Cloud Architect roles

[![LinkedIn](https://img.shields.io/badge/LinkedIn-John%20Rugge-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jrugge/)

---

## Experience Highlights

- Standardised **AWS** and **Azure** on CIS Benchmarks, with automated checks in **CI/CD** pipelines, reducing misconfigurations by 80%.
- Rolled out **DevSecOps** across every delivery pipeline, with automated code scanning and compliance gates, increasing deployment speed by 30%.
- Led the redesign of an **AWS** and **Azure** security architecture, cutting critical vulnerabilities by 40%.
- Brought monitoring together in **Microsoft Sentinel** with automated response playbooks, halving incident response times.
- Standardised IT across four regions with central endpoint management, reducing infrastructure costs by 20%.

---

## Project Portfolio

| Project | What it shows | Stack |
| --- | --- | --- |
| [Landing Zone & Hub-and-Spoke Network](https://github.com/jrrugge/landing_zone_and_hub_spoke_network) | Four-account AWS network that keeps Prod and Dev apart. Every change is scanned for secrets and misconfigurations, planned, and approved before it is applied, using OIDC (no stored credentials) | Terraform · AWS Transit Gateway · GitHub Actions · Trivy · Gitleaks |
| [Smart Lead on ECS Fargate](https://github.com/jrrugge/smartlead-ecs) | Containerised app with blue/green releases to dev, then prod after approval, and automatic rollback. Tested by deploying faults on purpose | Terraform · ECS Fargate · RDS · GitHub Actions |
| [Smart Lead on EC2 with Auto Scaling](https://github.com/jrrugge/smartlead-ec2-asg) | Three-tier app that replaces a failed server by itself, with a private database, a web application firewall and no SSH | Terraform · EC2 Auto Scaling · RDS · WAF |
| [Infrastructure as Code with Terraform](https://github.com/jrrugge/lab04-terraform-azure-network) | Azure network built from code, then changed safely while running, with the plan reviewed before every apply | Terraform · Azure Virtual Network · NSGs |
| [Modernize to PaaS & Secure Secrets](https://github.com/jrrugge/lab03-Modernize-to-SQL-PaaS) | Self-managed database replaced with Azure SQL Database, and its password secured with Key Vault, a managed identity and least-privilege RBAC | Azure SQL · Key Vault · Managed Identity · Azure Monitor |
| [Secure 2-Tier Web Application](https://github.com/jrrugge/lab02-secure-2-tier-web-application) | Public web server with a private database server, kept apart by subnets and firewall rules | Azure Virtual Network · NSGs · Linux |
| [Static Website on Blob Storage](https://github.com/jrrugge/azure-static-website-lab) | Public website served over HTTPS, with no server to build, patch or pay for | Azure Blob Storage · HTML |

More projects are on the way, including cloud governance and an AWS to Azure migration.

---

## Tech Stack

**AWS:** Organizations · VPC · Transit Gateway · EC2 · Auto Scaling · ECS Fargate · RDS · SQS · IAM · WAF · CloudWatch

**Azure:** Virtual Network · NSGs · Virtual Machines · Azure SQL Database · Key Vault · Managed Identity · RBAC · Azure Monitor · Blob Storage

**Infrastructure as Code & CI/CD:** Terraform · Terraform Remote State · GitHub Actions · Git · AWS CLI · Azure CLI

**Containers:** Docker · Amazon ECS · Amazon ECR

**Security:** OIDC short-lived credentials · Least privilege · Secrets management · Trivy · Gitleaks · Microsoft Sentinel
