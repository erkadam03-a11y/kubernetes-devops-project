# Docker and Kubernetes DevOps Project

## Project Overview

This project demonstrates the deployment and management of a containerized web application using Docker and Kubernetes.

A sample Nginx-based web application is containerized using Docker, pushed to Docker Hub, and deployed on a local Kubernetes cluster using Docker Desktop.

The project includes separate Kubernetes environments (`default` and `development` namespaces), application configuration management, health monitoring, resource management, and automated Kubernetes YAML validation using GitHub Actions.

## Project Objectives

- Containerize a web application using Docker.
- Build and publish Docker images to Docker Hub.
- Deploy applications using Kubernetes.
- Manage multiple application replicas.
- Configure Kubernetes Services and Namespaces.
- Manage application settings using ConfigMaps and Secrets.
- Implement application health checks.
- Configure CPU and memory requests and limits.
- Automate Kubernetes manifest validation using GitHub Actions.

## Technologies Used

| Technology | Purpose |
|---|---|
| Docker | Application containerization |
| Docker Hub | Container image storage |
| Kubernetes | Container orchestration |
| Docker Desktop | Local Kubernetes cluster |
| YAML | Kubernetes configuration |
| PowerShell | Command-line operations |
| Git | Version control |
| GitHub | Source code management |
| GitHub Actions | CI automation |
| Kubeconform | Kubernetes YAML validation |
| Nginx | Web server |

## Project Architecture

The application follows this workflow:

1. Create a sample web application.
2. Build a Docker image using a Dockerfile.
3. Push the image to Docker Hub.
4. Deploy the image to Kubernetes.
5. Create Deployments with three replicas.
6. Expose the application using NodePort Services.
7. Configure ConfigMaps and Secrets.
8. Configure readiness and liveness probes.
9. Set CPU and memory requests and limits.
10. Validate Kubernetes YAML files automatically using GitHub Actions.

## Kubernetes Implementation

### 1. Docker Containerization

- Created a sample HTML web application.
- Used the official Nginx image as the base image.
- Built a custom Docker image.
- Ran and tested the application locally.
- Published the Docker image to Docker Hub.

**Docker Hub image:**

`erkadam03/my-devops-app:v1`

### 2. Kubernetes Deployments

Created a Kubernetes Deployment named `my-devops-app`.

- Configured three replicas.
- Deployed the custom Docker image.
- Verified Pod health and availability.
- Practiced scaling and rolling updates.
- Practiced rollback and self-healing by deleting a Pod and observing its replacement.

### 3. Kubernetes Services

Configured NodePort Services to expose the application.

| Environment | NodePort |
|---|---:|
| Default | 30177 |
| Development | 31568 |

### 4. Namespaces

Created two Kubernetes environments:

- **Default:** Main application deployment.
- **Development:** Separate development application deployment.

Each environment has its own Deployment, Service, ConfigMap, and Secret.

### 5. ConfigMaps and Secrets

Used ConfigMaps to manage application configuration:

- `APP_MESSAGE`
- `APP_ENV`

Used Kubernetes Secrets to manage practice database credentials:

- `DB_USERNAME`
- `DB_PASSWORD`

Sensitive Secret files are excluded from Git using `.gitignore`.

**Security note:** Kubernetes Secrets are not encrypted by default in etcd. Production deployments should use encryption at rest, appropriate RBAC permissions, and secure secret-management practices.

### 6. Health Checks

Configured:

- **Liveness Probe:** Checks whether the application is running.
- **Readiness Probe:** Checks whether the application is ready to receive traffic.

Both probes use HTTP GET requests on port 80.

### 7. Resource Management

Configured container resource requests and limits.

| Resource | Request | Limit |
|---|---:|---:|
| CPU | 100m | 500m |
| Memory | 64Mi | 128Mi |

This helps Kubernetes schedule workloads and restrict excessive container resource consumption.

## CI Pipeline Using GitHub Actions

Created a GitHub Actions workflow:

`.github/workflows/validate-kubernetes.yml`

The workflow runs automatically when changes are pushed to the `main` branch or when a Pull Request targets `main`.

### Pipeline Activities

1. Checks out the GitHub repository.
2. Runs Kubeconform in a Docker container.
3. Validates Kubernetes YAML manifests.
4. Reports validation results.

**Pipeline result:** Successfully executed with a green check mark.

Note: This pipeline validates Kubernetes manifests. It does not automatically deploy the application.

## Project Structure

```text
devops-docker-k8s/
│
├── .github/
│   └── workflows/
│       └── validate-kubernetes.yml
│
├── Dockerfile
├── index.html
├── README.md
│
├── deployment.yaml
├── service.yaml
├── configmap.yaml
│
├── development-deployment.yaml
├── development-service.yaml
├── development-configmap.yaml
│
└── .gitignore
```

Secret manifests are intentionally excluded from the repository.

## How to Run the Project

### Prerequisites

- Docker Desktop
- Kubernetes enabled in Docker Desktop
- kubectl
- Git
- PowerShell
- Internet connection to pull the Docker image

### Step 1: Clone the Repository

```powershell
git clone https://github.com/erkadam03-a11y/kubernetes-devops-project.git
```

### Step 2: Navigate to the Project

```powershell
cd kubernetes-devops-project
```

### Step 3: Check Kubernetes Cluster

```powershell
kubectl get nodes
```

### Step 4: Create the Kubernetes Resources

Create the required ConfigMaps and Secrets in the appropriate namespaces before applying Deployments.

Apply the default environment manifests:

```powershell
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

For the Development environment:

```powershell
kubectl create namespace development
kubectl apply -f development-configmap.yaml
kubectl apply -f development-deployment.yaml
kubectl apply -f development-service.yaml
```

Create the Secrets locally in each namespace using your own practice credentials. Do not commit actual credentials to GitHub.

### Step 5: Verify Deployments

Default namespace:

```powershell
kubectl get all -n default
```

Development namespace:

```powershell
kubectl get all -n development
```

Check Pods:

```powershell
kubectl get pods --all-namespaces
```

## Final Project Verification

The following results were verified on the local Kubernetes cluster:

| Component | Default | Development |
|---|---:|---:|
| Deployment replicas | 3/3 | 3/3 |
| Running Pods | 3 | 3 |
| Service type | NodePort | NodePort |
| Application port | 80 | 80 |
| Health probes | Configured | Configured |
| Resource limits | Configured | Configured |
| ConfigMap | Connected | Connected |
| Secret | Connected | Connected |

GitHub Actions Kubernetes YAML validation completed successfully.

## Skills Demonstrated

- Docker image building and containerization
- Kubernetes deployment and orchestration
- Kubernetes YAML configuration
- Pod scaling and self-healing
- Services and Namespaces
- ConfigMaps and Secrets
- Health checks and resource management
- Git and GitHub
- GitHub Actions CI automation
- Basic DevOps troubleshooting

## Repository

**GitHub:** https://github.com/erkadam03-a11y/kubernetes-devops-project

**Docker Hub:** https://hub.docker.com/r/erkadam03/my-devops-app

## Project Summary

Successfully built and deployed a containerized web application using Docker and Kubernetes on a local Kubernetes cluster. Implemented separate environments, application configuration management, health monitoring, resource limits, and automated Kubernetes YAML validation through GitHub Actions.

This project provided practical experience with containerization, orchestration, configuration management, and CI automation.