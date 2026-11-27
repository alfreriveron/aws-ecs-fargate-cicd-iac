# AWS ECS Fargate, Infrastructure as Code & Automated CI/CD Pipeline

![AWS](https://img.shields.io/badge/AWS-CloudFormation-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![ECS Fargate](https://img.shields.io/badge/Amazon_ECS-Fargate-FF9900?style=for-the-badge&logo=amazonecs&logoColor=white)
![CodePipeline](https://img.shields.io/badge/AWS-CodePipeline-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![CodeBuild](https://img.shields.io/badge/AWS-CodeBuild-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![ECR](https://img.shields.io/badge/Amazon-ECR-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Alpine_Nginx-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Security](https://img.shields.io/badge/AWS-Secrets_Manager-DD344C?style=for-the-badge&logo=amazonaws&logoColor=white)
![FinOps](https://img.shields.io/badge/FinOps-Cost_Optimized-37B300?style=for-the-badge)

Production-grade, serverless container architecture provisioned via **AWS CloudFormation** and delivered through an end-to-end **AWS CodePipeline / CodeBuild** CI/CD workflow with zero-downtime rolling updates on **Amazon ECS Fargate**.

---

## Architecture Overview

![AWS ECS Fargate, IaC & Automated CI/CD Pipeline](docs/architecture-diagram.png)

---

## Executive Summary (STAR Method)

### Situation
Manual infrastructure provisioning (ClickOps) and local Docker build/push workflows create configuration drift, slow release cycles, single points of failure, and security risks when managing credentials or container deployments across environments.

### Task
Design and automate a **Highly Available, Multi-AZ serverless container platform** on AWS using Infrastructure as Code (IaC), coupled with an automated CI/CD pipeline capable of building custom Docker images, storing immutable artifacts, and deploying updates to private subnets with **zero downtime** and strict **FinOps cost governance**.

### Action
- **Infrastructure as Code (CloudFormation):** Authored a single, repeatable YAML stack provisioning a Multi-AZ VPC (`10.0.0.0/16`), public/private subnets across 2 Availability Zones, Internet Gateway, NAT Gateway, Application Load Balancer (`alb-ecs-web`), Amazon ECR repository (`ecs-web-app`), and an ECS Fargate cluster (`ecs-fargate-cluster`).
- **Defense-in-Depth Security:** Isolated Fargate tasks inside private subnets (`AssignPublicIp: DISABLED`), enforced chained Security Groups (`SG-ECS` accepts port `80` strictly from `SG-ALB`), eliminated hardcoded secrets using **AWS Secrets Manager** (`GenerateSecretString`) injected via a least-privilege IAM Execution Role, and hardened the container image with `nginx:alpine`.
- **Bootstrap "Dummy Image" Strategy:** Solved the classic IaC circular dependency (ECS Service failing on an empty ECR repository during initial stack creation) by bootstrapping the Task Definition with `nginx:latest`, allowing the CI/CD pipeline to seamlessly take over and replace it with the custom application image.
- **Automated CI/CD Delivery:** Connected GitHub to **AWS CodePipeline** and **AWS CodeBuild** (`buildspec.yml`) to authenticate against ECR, build and tag container images with both the 7-character Git commit SHA and `:latest`, push to ECR, and output `imagedefinitions.json` for automated zero-downtime rolling deployments to ECS Fargate.
- **Centralized Observability & FinOps:** Configured **Amazon CloudWatch Logs** (`/ecs/web-app-task`) with a 7-day retention policy to prevent unbounded log storage costs, and implemented a repeatable teardown workflow to eliminate idle NAT Gateway, ALB, and Fargate compute charges.

### Result
- **100% reproducible infrastructure** deployed in minutes via CloudFormation with zero manual networking setup.
- **Fully automated Git-to-Production releases** on every push to `main`, achieving **zero-downtime deployments** across 2 Availability Zones (`DesiredCount: 2`).
- **Zero hardcoded credentials** in source control or templates, passing static security checks via dynamic secret generation and scoped IAM policies.
- **$0 idle infrastructure spend** achieved between active workloads through disciplined ECR cleanup and single-command CloudFormation stack teardown.

---

## Repository Structure

```text
aws-ecs-fargate-cicd-iac/
├── docs/
│   └── architecture-diagram.png     # End-to-end AWS architecture & CI/CD diagram
├── infrastructure/
│   └── ecs-fargate-stack.yaml       # CloudFormation template (VPC, ALB, NAT, ECR, Secrets, ECS)
├── src/
│   ├── Dockerfile                   # Lightweight Alpine Nginx container definition
│   └── index.html                   # Custom web application source
├── .gitignore                       # Excludes build artifacts, secrets, and OS/IDE files
├── buildspec.yml                    # AWS CodeBuild instructions (ECR login, build, push, artifact)
└── README.md
```

---

## Key Architectural Components

| Layer | AWS Service / Resource | Technical Specification |
| :--- | :--- | :--- |
| **Networking** | VPC (`Production-VPC`) | `10.0.0.0/16` across 2 AZs (`us-east-1a`, `us-east-1b`), Public (`10.0.1.0/24`, `10.0.2.0/24`) & Private (`10.0.3.0/24`, `10.0.4.0/24`) subnets, IGW, NAT Gateway. |
| **Load Balancing** | Application Load Balancer (`alb-ecs-web`) | Internet-facing ALB in public subnets routing HTTP traffic to Target Group `tg-ecs-web` (`TargetType: ip`, health check `/` every 30s). |
| **Compute** | Amazon ECS Fargate (`ecs-fargate-cluster`) | Serverless `awsvpc` tasks (`web-app-task`, 0.25 vCPU / 512 MB RAM), service `ecs-web-service` maintaining `DesiredCount: 2` in private subnets. |
| **Container Registry** | Amazon ECR (`ecs-web-app`) | Private Docker image registry storing commit-tagged (`<git-sha>`) and `:latest` images. |
| **CI/CD Pipeline** | AWS CodePipeline & CodeBuild | GitHub App trigger → CodeBuild (Ubuntu Managed Image, Privileged mode) → ECR push → ECS rolling deployment via `imagedefinitions.json`. |
| **Security & Secrets** | IAM & AWS Secrets Manager | Chained SGs (`SG-ALB` → `SG-ECS`), dynamic secret `/ecs-web-app/prod/api-key` injected into containers as `API_KEY` via scoped `ECSTaskExecutionRole`. |
| **Observability** | Amazon CloudWatch Logs | `awslogs` driver streaming container stdout/stderr to `/ecs/web-app-task` with a 7-day retention policy. |

---

## Deployment Guide

### Prerequisites
- AWS Account with permissions to provision VPC, IAM, ECS, ECR, CloudFormation, Secrets Manager, CodeBuild, and CodePipeline (`us-east-1`).
- AWS CLI v2 configured locally (optional, for CLI deployment).
- GitHub account connected via the AWS Connector for GitHub App.

### Step 1: Provision Base Infrastructure (CloudFormation)
Deploy the CloudFormation stack using the AWS Console or AWS CLI:

```bash
aws cloudformation deploy \
  --template-file infrastructure/ecs-fargate-stack.yaml \
  --stack-name ecs-fargate-prod-stack \
  --capabilities CAPABILITY_IAM \
  --region us-east-1
```

> **Note on the Bootstrap Strategy:** The initial `ECSTaskDefinition` intentionally boots with `nginx:latest` so `ecs-web-service` reaches `CREATE_COMPLETE` immediately without failing on an empty ECR repository.

Verify stack outputs (`ALBDnsName`, `ECRRepositoryUri`, `ECSClusterName`, `ECSServiceName`) once creation finishes.

### Step 2: Configure AWS CodePipeline & CodeBuild
1. **Create Pipeline:** In **AWS CodePipeline**, create a custom pipeline connected to your GitHub repository (`main` branch) via **GitHub (App)**.
2. **Configure Build Stage (AWS CodeBuild):**
   - Environment: Managed Ubuntu image (latest standard runtime).
   - **Critical:** Enable the **Privileged** flag so the CodeBuild container can run the Docker daemon.
   - Define the following plaintext Environment Variables:
     - `AWS_DEFAULT_REGION`: `us-east-1`
     - `AWS_ACCOUNT_ID`: `<your-12-digit-aws-account-id>`
     - `IMAGE_REPO_NAME`: `ecs-web-app`
     - `CONTAINER_NAME`: `web-app`
3. **Grant ECR Permissions to CodeBuild:** Locate the auto-generated CodeBuild IAM service role and attach `AmazonEC2ContainerRegistryPowerUser` (or a scoped policy targeting the `ecs-web-app` ECR repository ARN).
4. **Configure Deploy Stage (Amazon ECS):**
   - Cluster: `ecs-fargate-cluster`
   - Service: `ecs-web-service`
   - Image definitions file: `imagedefinitions.json`

### Step 3: Validate Zero-Downtime Deployment
Trigger the pipeline (or push a change to `src/index.html`). Once **Source → Build → Deploy** turn green, open the `ALBDnsName` output URL in a browser to verify the custom application has seamlessly replaced the bootstrap Nginx page.

---

## Real-World Troubleshooting Log

During implementation and validation, the following real-world cloud engineering issues were diagnosed and resolved:

1. **CodeBuild `AccessDeniedException` on `docker push` to ECR**
   - **Root Cause:** The default IAM service role auto-generated by CodeBuild lacks permissions to request ECR authorization tokens and upload image layers.
   - **Resolution:** Attached ECR push permissions (`AmazonEC2ContainerRegistryPowerUser`) to the CodeBuild execution role, restoring authentication in the `pre_build` phase.
2. **CodeBuild `Bad Request` Error During ECR Login**
   - **Root Cause:** Misconfigured `AWS_ACCOUNT_ID` environment variable produced a malformed ECR registry URI (`$AWS_ACCOUNT_ID.dkr.ecr...`).
   - **Resolution:** Corrected the CodeBuild environment variable configuration and validated URI interpolation in build logs.
3. **Windows Docker Desktop Credential Helper Failure (Local Container Testing)**
   - **Root Cause:** Local `aws ecr get-login-password | docker login` failed on Windows due to token size incompatibility with the default desktop credential store.
   - **Resolution:** Adjusted `%USERPROFILE%\.docker\config.json` (`{"credsStore":""}`) for local testing before transitioning entirely to ephemeral IAM-authenticated CodeBuild runners.

---

## FinOps & Cost Optimization (Teardown)

Running an ALB, NAT Gateway, and Multi-AZ Fargate tasks incurs hourly charges. To enforce **$0 idle spend** after validation:

1. **Empty the Amazon ECR repository** (CloudFormation cannot delete a non-empty ECR repository):
   ```bash
   aws ecr list-images --repository-name ecs-web-app --query 'imageIds[*]' --output json > images.json
   aws ecr batch-delete-image --repository-name ecs-web-app --image-ids file://images.json
   ```
2. **Delete the CloudFormation stack** (cleanly removes VPC, NAT Gateway, EIP, ALB, ECS Service/Cluster, Secrets Manager secret, and IAM roles):
   ```bash
   aws cloudformation delete-stack --stack-name ecs-fargate-prod-stack --region us-east-1
   ```
3. **Retain Pipeline Definitions at Zero Cost:** CodeBuild incurs charges strictly per active build minute, allowing pipeline definitions to remain ready for rapid re-provisioning.

---

## Author

**Renier Alfredo Riverón Delgado** — AWS Solutions Architect Associate | Cloud & DevOps Engineer
GitHub: [@alfreriveron](https://github.com/alfreriveron)