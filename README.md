## DevOps Final Project - Cloud-Native CI/CD Platform on AWS

## Solution Overview

This project provisions and deploys a complete cloud-native DevOps environment on AWS.
The infrastructure and platform include the following components:

- Networking: a dedicated AWS VPC with both public and private subnets distributed across two Availability Zones
- Container Platform: Amazon EKS with a managed node group for running Kubernetes workloads
- Image Storage: Amazon ECR used as the container registry for application images
- Database Layer: Amazon RDS MySQL for persistent Django application data
- Continuous Integration: Jenkins installed in Kubernetes using Helm
- Continuous Delivery / GitOps: Argo CD deployed with Helm and set up to track the application Helm chart
- Observability: kube-prometheus-stack providing Prometheus and Grafana
- Workload: a sample Django application packaged and deployed with Helm

## Repository Layout

- bootstrap/backend/ — Terraform configuration for creating the remote state backend (S3 bucket and DynamoDB table)
- modules/ — reusable Terraform modules for AWS resources and Kubernetes-related components
- charts/django-app/ — Helm chart for deploying the sample Django application
- Django/ — sample Django project containing the Dockerfile, dependencies, and Jenkins pipeline definition
- backend.hcl.example — sample backend configuration for Terraform remote state
- terraform.tfvars.example — sample Terraform variable definitions

## Deployment Steps

### 1. Create the Terraform backend

cd bootstrap/backend
terraform init
terraform apply

After the backend resources are created, use the generated outputs to prepare a backend.hcl file based on backend.hcl.example.

### 2. Create local configuration files from examples

cp backend.hcl.example backend.hcl
cp terraform.tfvars.example terraform.tfvars

Adjust the example values to match your AWS account, selected Git branch, and deployment environment before applying the infrastructure.

### 3. Initialize and deploy the main infrastructure

terraform init -backend-config=backend.hcl -reconfigure
terraform plan
terraform apply

### 4. Update your local Kubernetes context

aws eks update-kubeconfig --region eu-central-1 --name $(terraform output -raw eks_cluster_name)

### 5. Check the platform namespaces

kubectl get all -n jenkins
kubectl get all -n argocd
kubectl get all -n monitoring

### 6. Access the main services using port-forwarding

kubectl port-forward svc/jenkins 8080:8080 -n jenkins
kubectl port-forward svc/argocd-server 8081:443 -n argocd
kubectl port-forward svc/kube-prometheus-stack-grafana 3000:80 -n monitoring

## CI/CD Workflow

The expected delivery process works as follows:

1. A new change is committed and pushed to the Git repository.
2. Jenkins pulls the latest code and builds a Docker image for the Django application.
3. The image is tagged and pushed to Amazon ECR.
4. Jenkins updates the image tag in charts/django-app/values.yaml.
5. Argo CD notices the Git update and applies the new version to the EKS cluster.
6. Prometheus collects application metrics from the /metrics endpoint, and Grafana displays them through dashboards.

## Teardown

To remove all provisioned infrastructure, run:

terraform destroy
"""
