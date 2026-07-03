# CSPM Scanner — DevSecOps Pipeline on EKS

Deploys the AI-Powered CSPM Scanner to AWS EKS using a complete DevSecOps pipeline with GitOps, SAST, and DAST baked in.

## Pipeline Components

| Tool | Purpose |
|---|---|
| Terraform | Provisions VPC, EKS cluster, node groups |
| Docker | Containerises the CSPM Scanner |
| Kubernetes | Deploys and manages the scanner workload |
| ArgoCD | GitOps — syncs k8s manifests from GitHub automatically |
| SonarQube | SAST — static analysis of the codebase |
| OWASP ZAP | DAST — baseline security scan against the live endpoint |

## Architecture

    GitHub (k8s manifests)
           |
           v (GitOps sync)
        ArgoCD
           |
           v
      EKS Cluster (ap-southeast-2)
      |-- cspm namespace
      |   |-- CSPM Scanner pod (rvijay2398/cspm-scanner:latest)
      |       |-- Exposed via AWS Load Balancer
      |-- argocd namespace
          |-- ArgoCD server and controllers

## What broke and how it was fixed

- Kubernetes 1.29 deprecated in ap-southeast-2 — updated to 1.31
- Single t3.small node hit pod limit — scaled node group to 2 nodes
- Terraform provider binary committed to git at 674MB — rewrote git history with filter-branch to remove it
- ArgoCD application controller stuck Pending due to insufficient node capacity — resolved by scaling before deploying ArgoCD

## DAST Results

OWASP ZAP baseline scan against live EKS endpoint:
- 66 checks passed
- 0 failures
- 1 warning (cacheable content on 404 — not a vulnerability)

## Production improvements

- Replace Kubernetes secrets with External Secrets Operator pulling from AWS Secrets Manager
- Add Horizontal Pod Autoscaler for the scanner deployment
- Add CloudWatch Container Insights for cluster observability
- Use S3 backend for Terraform state with DynamoDB locking
