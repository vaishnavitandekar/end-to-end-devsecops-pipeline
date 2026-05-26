# End-to-End DevSecOps Pipeline (Jenkins + SonarQube + Docker + Trivy + OWASP)

## Overview

This project demonstrates a complete **DevSecOps CI/CD pipeline** that automates the entire software delivery lifecycle — from code integration to deployment — while embedding security at every stage.

The pipeline integrates **continuous integration, code quality analysis, containerization, and security scanning** to ensure safe and production-ready deployments.

---

## Key Highlights

* EC2 instance setup for CI/CD environment
* Jenkins installation and pipeline configuration
* Docker setup for containerized builds and deployments
* SonarQube integration for static code analysis
* Trivy integrated for container vulnerability scanning
* OWASP Dependency Check for application security analysis
* Automated build → test → scan → deploy pipeline
* Docker image pushed to DockerHub

---

## Tech Stack

* CI/CD: Jenkins
* Code Quality: SonarQube
* Containerization: Docker
* Security Scanning: Trivy, OWASP Dependency Check
* Version Control: Git & GitHub
* Language: Node.js
* Cloud: AWS EC2
* Artifact Registry: DockerHub

---

## Architecture Flow

```
GitHub (Source Code)
        ↓
Jenkins CI Pipeline (EC2)
        ↓
SonarQube (Code Quality Analysis)
        ↓
OWASP Dependency Check (Security Scan)
        ↓
Trivy (Container Image Scan)
        ↓
Docker Build
        ↓
DockerHub (Image Registry)
        ↓
Deployment (Container Runtime)
```

---

## Step-by-Step Implementation

### 1️⃣ EC2 Setup

* Launched AWS EC2 instance
* Installed Java, Jenkins, Docker
* Configured security groups and ports for Jenkins & SonarQube

---

### 2️⃣ Jenkins Setup

* Installed Jenkins on EC2
* Configured required plugins:

  * Git Plugin
  * Pipeline Plugin
  * Docker Pipeline Plugin
* Created CI/CD pipeline job

---

### 3️⃣ SonarQube Integration

* Installed and configured SonarQube server
* Connected Jenkins with SonarQube using token authentication
* Enabled static code analysis during build stage

---

### 4️⃣ Security Scanning

* Integrated **OWASP Dependency Check** for dependency vulnerabilities
* Integrated **Trivy** for Docker image vulnerability scanning

---

### 5️⃣ Docker Build & Push

* Built Docker image from application source
* Tagged and pushed image to DockerHub

```bash
Docker build -t <image-name> .
Docker push <dockerhub-username>/<image-name>
```

---

### 6️⃣ CI/CD Pipeline Execution

Pipeline stages:

* Code Checkout (GitHub)
* Build
* Unit Tests
* SonarQube Analysis
* OWASP Dependency Scan
* Docker Image Build
* Trivy Scan
* Push to DockerHub
* Deployment

---

## What I Achieved

* Fully automated DevSecOps CI/CD pipeline
* Shift-left security integrated into CI process
* Automated vulnerability scanning for code & containers
* Docker-based deployment automation
* Production-like CI/CD workflow using Jenkins

---

## Key Learnings

* CI/CD pipeline design using Jenkins
* Secure software delivery (DevSecOps principles)
* Static & dynamic security analysis
* Container vulnerability scanning techniques
* Docker image lifecycle management
* AWS EC2-based CI/CD infrastructure setup

---

## Screenshots

<img width="1280" height="719" alt="Image" src="https://github.com/user-attachments/assets/2387f640-1dc1-414e-a52e-9407c237f95b" />


<img width="1280" height="719" alt="Image" src="https://github.com/user-attachments/assets/0c8b83c6-9102-46bc-b342-5786965d52b9" />


<img width="1280" height="719" alt="Image" src="https://github.com/user-attachments/assets/917479bb-87fd-45e6-a503-780e19787103" />


<img width="1280" height="719" alt="Image" src="https://github.com/user-attachments/assets/7a0c282f-85c2-4215-85b1-4f3dd531c7e8" />


---

## Conclusion

This project demonstrates a complete **DevSecOps pipeline implementation** with integrated security scanning, automated CI/CD stages, and containerized deployment.
