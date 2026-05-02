# Cloud-Native DevOps App (Azure + Terraform + Docker)

## 🚀 Overview
This project demonstrates a full DevOps workflow from local development to cloud deployment using modern tools and infrastructure as code.

The application is a containerized web app deployed to Azure using Terraform and Azure Container Apps.

---

## 🌐 Live Demo
https://ca-devops-portfolio.wittyplant-1aabc694.centralus.azurecontainerapps.io

---

## 🏗️ Architecture

- Azure Resource Group
- Azure Container Apps Environment
- Azure Log Analytics Workspace
- Public Ingress Endpoint
- Docker Container (Nginx-based app)

---

## ⚙️ Tech Stack

- Azure Container Apps
- Terraform (Infrastructure as Code)
- Docker (Containerization)
- Linux (CLI + environment)
- GitHub & GitHub Actions

---

## 🔄 Deployment Flow

1. Built application locally using macOS/Linux tools
2. Created Docker container image
3. Defined infrastructure using Terraform
4. Provisioned Azure resources
5. Deployed container to Azure Container Apps
6. Exposed application via public endpoint

---

## 🧠 Skills Demonstrated

- Infrastructure as Code (Terraform)
- Cloud resource provisioning (Azure)
- Containerization (Docker)
- Linux system usage
- Networking and public endpoints
- CI/CD fundamentals (GitHub Actions)

---

## 📁 Project Structure

```text
cloud-devops-portfolio/
├── app/
│   ├── index.html
│   └── Dockerfile
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
└── README.md
