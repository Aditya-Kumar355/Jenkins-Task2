# Task 2: Automated CI/CD Pipeline with Jenkins and Docker

## Objective
Set up an automated CI/CD pipeline using **Jenkins** and **Docker** that pulls application code from GitHub, builds a Docker image, runs a container smoke test, and deploys the live web application automatically.

## Tech Stack & Tools
- **CI/CD Server:** Jenkins (Declarative Pipeline via `Jenkinsfile`)
- **Containerization:** Docker (`nginx:alpine` base image)
- **Source Control:** Git & GitHub (`https://github.com/Aditya-Kumar355/Jenkins-Task2`)
- **Host Environment:** AWS EC2 (Linux)

## Repository Structure
```text
Jenkins-Task2/
├── index.html       # Static web page served by Nginx
├── Dockerfile       # Instructions to build the Nginx Docker image
├── Jenkinsfile      # Declarative Jenkins pipeline (Build, Test, Deploy)
├── screenshots/     # Pipeline execution and live browser verification screenshots
└── README.md        # Project documentation
