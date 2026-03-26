# MLOps CI Pipeline Project - BSES 6th Semester

## Goal
CI pipeline that containerizes an application using Docker and deploys it automatically through Jenkins after code is pushed to GitHub.

## Tools Used
- WSL2 Ubuntu
- Docker
- Jenkins
- GitHub

## Pipeline Stages
1. Clone Repository - Pull code from GitHub
2. Build Docker Image - docker build -t mlops-app .
3. Run Docker Container - docker run -d -p 80:80
4. Verify Deployment - confirm container is running

## Commands
docker build -t mlops-app .
docker run -d -p 80:80 --name mlops-container mlops-app
docker ps | grep mlops-container