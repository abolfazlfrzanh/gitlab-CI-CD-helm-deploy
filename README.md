# gitlab-CI-CD-Kubernetes-helm-deploy
json app ci/cd with gitlab and deploy with helm...

## Features

- Dockerized Node.js application
- Kubernetes deployment using Helm charts
- CI/CD pipeline for build, test, and deployment

## File Structure

```
.
├── app/
│   ├── package.json
│   ├── package-lock.json
│   ├── server.js
├── charts/
│   └── web-app/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── deployment.yaml
│           ├── service.yaml
│           ├── ingress.yaml
├── .gitlab-ci.yml
├── Dockerfile
└── README.md
```

## CI/CD Pipeline

The pipeline includes the following stages:

1. **Build:** Builds and pushes the Docker image.
2. **Test:** Runs application tests.
3. **Package:** Packages the Helm chart.
4. **Deploy:** Deploys the application to Kubernetes.
5. **Notify:** Sends a deployment notification.

## Requirements

- GitLab CI/CD
- Docker
- Kubernetes
- Helm
