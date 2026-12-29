# Kubernetes Lab 041

## Student Information
- Name: sundas kanwal
- Roll Number: 041

## Project Description
This project demonstrates a simple website running inside a local Kubernetes cluster.

The website is created using HTML and Docker and deployed using Kubernetes.

## Technologies Used
- HTML
- Docker
- Kubernetes
- Kind
- kubectl
- GitHub
- GitHub Actions

## Docker Image Build
To build the Docker image, use:

```bash
docker build -t myweb:1.0 .
```

## Kubernetes Cluster
Create a local Kubernetes cluster using:

```bash
kind create cluster --name lab041
```

Load the Docker image:

```bash
kind load docker-image myweb:1.0 --name lab041
```

## Deployment
Apply Kubernetes configuration files:

```bash
kubectl apply -f k8s/
```

Check running Pods:

```bash
kubectl get pods
```

## Scaling
Scale the deployment to four replicas:

```bash
kubectl scale deployment web05 --replicas=4
```

## Self-Healing
When a Pod is deleted, Kubernetes automatically creates a replacement Pod to maintain the desired number of replicas.

## Access Website
Access the website locally using port forwarding:

```bash
kubectl port-forward service/web05 8083:80
```

Open http://localhost:8083 in a browser.

## Cloud Deployment Concept
In a real cloud environment, the Docker image can be pushed to a container registry such as Docker Hub or Amazon ECR.

Cloud Kubernetes services such as Amazon EKS, Azure AKS, or Google GKE can then deploy the application.

The GitHub Actions workflow in this project builds the Docker image whenever code is pushed to GitHub.