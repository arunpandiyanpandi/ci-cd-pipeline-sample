# CI/CD Pipeline Sample

This project demonstrates a simple CI/CD pipeline using Jenkins, GitHub, and Docker.

## What is included
- A small Node.js web app
- Automated tests with Node's built-in test runner
- A Dockerfile for containerization
- A Jenkins pipeline that runs install, test, build, and deploy stages

## Local run
```bash
npm install
npm test
node server.js
```

## Docker build
```bash
docker build -t ci-cd-sample-app:latest .
docker run -p 3000:3000 ci-cd-sample-app:latest
```

## Jenkins pipeline
The Jenkinsfile defines the CI/CD stages:
1. Checkout
2. Install Dependencies
3. Run Tests
4. Build Docker Image
5. Deploy

## GitHub integration
Connect this repository to Jenkins and configure a GitHub webhook so each push triggers the pipeline.
