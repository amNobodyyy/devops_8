# Node.js Container Orchestration Lab

## Overview
This project demonstrates containerization and orchestration of a Node.js application using **Docker Compose** and **Kubernetes**. The main objectives were to:

- Containerize a Node.js backend application.
- Deploy and manage it using Docker Compose.
- Deploy and manage it using Kubernetes.
- Compare Docker Compose and Kubernetes for development and production environments.

---
```

## Project Structure
├── index.js            # Node.js application
├── package.json        # Node.js dependencies and scripts
├── Dockerfile          # Docker image definition
├── docker-compose.yml  # Docker Compose setup
├── deployment.yaml     # Kubernetes Deployment definition
├── service.yaml        # Kubernetes Service definition
└── README.md           # Project documentation
```

## Steps Performed

### Node.js Application
- Created a simple Express app that responds with `Docker + Kubernetes`.
- Tested locally using `node index.js`.

### Docker Setup
- Created a `Dockerfile` to containerize the Node.js app.
- Built the Docker image:

```bash
docker build -t amnobodyy/orchestration .
```
### Ran the container locally:
```
docker run -d -p 3000:3000 amnobodyy/orchestration
```

### Pushed the Docker image to Docker Hub:
```
docker push amnobodyy/orchestration
```

### Docker Compose
Created docker-compose.yml to define services.
Ran the app using Docker Compose:
```
docker-compose up -d
docker-compose ps
```

### Kubernetes Deployment
Enabled Kubernetes on Minikube or Docker Desktop.
Created deployment.yaml for the Node.js app with 2 replicas.
Applied the deployment:
```
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get pods
```

### Kubernetes Service
Created service.yaml to expose the app via NodePort.
Applied the service:
```
kubectl apply -f service.yaml
kubectl get services
```
Accessed the app in browser via NodePort: http://localhost:30080