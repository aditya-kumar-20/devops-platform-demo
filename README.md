# DevOps Platform Demo 🚀

## Overview
This project demonstrates an end-to-end DevOps workflow including CI/CD, containerization, Kubernetes deployment, and infrastructure provisioning.

## Architecture
Application → Docker → CI/CD Pipeline → Kubernetes Deployment → Terraform Infrastructure

## Tech Stack
- Python (Flask)
- Docker
- GitHub Actions (CI/CD)
- Kubernetes
- Terraform (AWS)

## Features
- Containerized application deployment
- Automated CI/CD pipeline
- Kubernetes-based scalable deployment
- Infrastructure provisioning using Terraform

## How to Run

### Run locally
cd app
docker build -t devops-demo .
docker run -p 5000:5000 devops-demo

### Kubernetes
kubectl apply -f k8s/

### Terraform
cd terraform
terraform init
terraform apply

## Future Improvements
- Add Helm charts
- Integrate GitOps (ArgoCD)
- Add monitoring (Prometheus/Grafana)
- Implement canary deployments