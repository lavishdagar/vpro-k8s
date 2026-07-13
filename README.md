# 🚀 VProfile - End-to-End GitOps Deployment on Amazon EKS

## 📖 Overview

This project demonstrates a complete **cloud-native CI/CD and GitOps deployment pipeline** for the VProfile application on **Amazon EKS**.

The infrastructure is provisioned using **Terraform**, the application is packaged using **Helm**, deployments are managed by **Argo CD**, and the application is built, tested, and published through **GitHub Actions**.

The architecture follows modern DevOps practices by separating infrastructure, deployment manifests, and application source code into dedicated repositories.

---

# 🏗️ Architecture

```
                    GitHub
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        │              │              │
vprofile-infra   vprofile-app   vprofile-helm
        │              │              │
        │              │              │
 Terraform      GitHub Actions     Helm Chart
        │              │              │
        │              │        Argo CD watches
        │              │              │
        │        Push Docker Image    │
        │          to Amazon ECR      │
        │              │              │
        └──────────────┴──────────────┘
                       │
                   Amazon EKS
                       │
              Kubernetes Cluster
                       │
                  VProfile Application
```

---

# 📂 Repository Structure

## 1. vprofile-infra

Responsible for provisioning the complete AWS infrastructure using Terraform.

### Infrastructure Includes

* Amazon EKS Cluster
* VPC
* Public Subnets
* Internet Gateway
* NAT Gateway
* Route Tables
* Security Groups
* IAM Roles
* Node Groups
* Networking Configuration

This repository provisions everything required for running Kubernetes workloads securely on AWS.

---

## 2. vprofile-helm

Contains the Kubernetes deployment configuration packaged as a Helm Chart.

### Includes

* Deployment
* Service
* Ingress
* Configurable values
* Helm templates

This repository is connected to **Argo CD**, enabling GitOps-based deployments.

Whenever the Helm repository is updated, Argo CD automatically synchronizes the Kubernetes cluster to match the desired state.

---

## 3. vprofile-app

Contains the application source code along with the CI pipeline.

### GitHub Actions Pipeline

The workflow automatically:

* Builds the application
* Runs tests
* Builds a Docker image
* Pushes the Docker image to Amazon ECR
* Updates deployment information for GitOps

This repository focuses entirely on the application lifecycle.

---

# 🔄 CI/CD Workflow

```
Developer Push
       │
       ▼
GitHub Repository
       │
       ▼
GitHub Actions
       │
       ├── Build
       ├── Test
       ├── Docker Build
       └── Push Image to Amazon ECR
                     │
                     ▼
             Helm Repository Updated
                     │
                     ▼
                 Argo CD Sync
                     │
                     ▼
              Amazon EKS Cluster
                     │
                     ▼
             Updated Application
```

---

# ☁️ Infrastructure Overview

The Kubernetes cluster is deployed inside an AWS VPC consisting of:

* 2 Public Subnets
* Internet Gateway
* NAT Gateway
* Route Tables
* Amazon EKS Control Plane
* Managed Worker Nodes

This provides secure networking while allowing workloads to communicate with the internet when required.

---

# 🛠️ Technologies Used

* AWS
* Amazon EKS
* Terraform
* Kubernetes
* Helm
* Argo CD
* GitHub Actions
* Docker
* Amazon ECR
* GitOps
* IAM
* VPC Networking

---

# 📦 Deployment Flow

1. Terraform provisions the AWS infrastructure.
2. Amazon EKS cluster is created.
3. Argo CD is installed on the cluster.
4. Helm repository is connected to Argo CD.
5. Developer pushes code to the application repository.
6. GitHub Actions builds and tests the application.
7. Docker image is pushed to Amazon ECR.
8. Argo CD detects changes in the Helm repository.
9. Helm chart is synchronized.
10. Kubernetes deploys the latest version of the application automatically.

---

# 🔒 Repository Notes

This repository serves as the central project overview.

Some infrastructure bootstrap scripts, automation commands, and initialization files are intentionally kept private.

---

# 📌 Project Highlights

* Infrastructure as Code using Terraform
* Complete AWS networking setup
* Amazon EKS managed Kubernetes cluster
* Helm-based Kubernetes deployments
* GitOps workflow with Argo CD
* Automated CI pipeline using GitHub Actions
* Docker image publishing to Amazon ECR
* Fully automated deployment pipeline

---

# 📄 License

This project is intended for educational and learning purposes.

# Contributions

All thanks to github.com/hkhcoder and Imran Teli for all the guidance in building this project and helping me learn it all.
