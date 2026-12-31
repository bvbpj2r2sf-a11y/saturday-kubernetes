# Saturday Kubernetes Project

## Project Overview

This is a hands-on DevOps learning project demonstrating the deployment and management of a containerised Nginx web application using Kubernetes on Amazon Elastic Kubernetes Service (EKS).

The project focuses on Kubernetes deployments, container orchestration, networking, IAM permissions and application testing.

## Technologies Used

- Amazon Web Services (AWS)
- Amazon Elastic Kubernetes Service (EKS)
- Kubernetes
- Docker container images
- Nginx
- AWS CLI
- kubectl
- Git and GitHub
- Ubuntu Linux (WSL2)
- YAML

## Infrastructure

The Kubernetes environment was configured with:

- AWS Region: eu-west-2 (London)
- EKS Cluster: saturday-eks-cluster
- Kubernetes Version: 1.37
- Worker Nodes: 2
- EC2 Instance Type: t3.medium
- Application Replicas: 2

## Project Structure

```text
saturday-kubernetes/
├── deployment.yaml
├── service.yaml
└── README.md
```

## Kubernetes Deployment

The deployment.yaml file defines:

- An Nginx application deployment
- Two application replicas
- The nginx:stable container image
- Container port 80
- Pod labels and selectors

Deploy the application:

```bash
kubectl apply -f deployment.yaml
```

Verify the deployment:

```bash
kubectl get deployments
kubectl get pods
```

## Kubernetes Service

The service.yaml file creates a ClusterIP Service named saturday-web-service.

The Service provides internal networking and routes traffic to the Nginx application pods.

Create the Service:

```bash
kubectl apply -f service.yaml
```

Verify the Service:

```bash
kubectl get services
kubectl get endpointslices
```

## Application Testing

The application was tested using Kubernetes port forwarding.

```bash
kubectl port-forward service/saturday-web-service 8080:80
```

The Nginx welcome page was successfully accessed through localhost on port 8080.

## IAM Authentication and Access

AWS IAM access entries and EKS access policies were configured to allow kubectl to communicate with the cluster.

The project included troubleshooting Kubernetes authentication and authorisation errors.

## Learning Outcomes

Through this project, I gained practical experience in:

1. Creating and configuring an Amazon EKS cluster.
2. Configuring Kubernetes worker nodes.
3. Managing Kubernetes IAM access permissions.
4. Writing Kubernetes Deployment and Service YAML files.
5. Deploying containerised applications.
6. Managing multiple application replicas.
7. Understanding Kubernetes Services and EndpointSlices.
8. Testing applications using kubectl port-forward.
9. Using Git and GitHub for version control.

## Cost Management

Amazon EKS and its associated AWS infrastructure can incur charges while running.

Resources should be reviewed and deleted when they are no longer required for training.

## Author

Qudus Alaka

DevOps Learning and Hands-on Projects