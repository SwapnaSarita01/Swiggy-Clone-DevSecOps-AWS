# 🍔 DevSecOps: Blue-Green Deployment of Swiggy-Clone on AWS ECS with CodePipeline

## 📌 Overview
This project demonstrates a **Swiggy-Clone Food Delivery Application** deployed on **AWS ECS** using a **Blue-Green Deployment strategy**.  
The CI/CD pipeline is fully automated with **AWS CodePipeline, CodeBuild, and CodeDeploy**, integrated with **container image scanning (DevSecOps)** to ensure security.  

The goal was to design a **secure, resilient, and production-ready deployment pipeline** on AWS using native DevOps services.

---

## 🏗️ Architecture

- **Application**: Swiggy Clone (containerized using Docker)
- **CI/CD**: AWS CodePipeline orchestrates build, scan, deploy
- **Security**: Trivy image scanning before deployment
- **Deployment**: AWS ECS (Fargate) with Application Load Balancer (Blue-Green strategy)
- **Image Registry**: Amazon ECR
- **Monitoring**: AWS CloudWatch for logs and metrics

```mermaid
flowchart TD
    Dev[Developer] -->|Push Code| GitHub[GitHub Repo]
    GitHub --> CodePipeline[AWS CodePipeline]
    CodePipeline --> CodeBuild[AWS CodeBuild: Build + Trivy Scan]
    CodeBuild --> ECR[Amazon ECR]
    ECR --> CodeDeploy[AWS CodeDeploy: Blue-Green]
    CodeDeploy --> ECS[AWS ECS Cluster]
    ECS --> ALB[Application Load Balancer]
    ALB -->|Route Traffic| Green[Green Environment]
    ALB -.->|Fallback| Blue[Blue Environment]
    ECS --> CloudWatch[AWS CloudWatch Logs/Metrics]
