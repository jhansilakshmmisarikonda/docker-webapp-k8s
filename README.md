# Dockerized Web Application Deployment on Kubernetes

## Project Overview

This is a hands-on DevOps learning project based on the VProfile web application. The repository contains a Maven-based Java application, Docker build configuration, Docker Compose configuration, and Kubernetes/kOps deployment resources.

The project was forked from a trainer-provided repository for practical learning. I used the available application code and infrastructure configuration to practise containerization, deployment, and validation, making environment-specific changes where required.

## Tools and Technologies

- Git and GitHub — source control
- Maven — Java application build
- Docker — application containerization
- Docker Compose — local multi-container setup
- Kubernetes — application and database deployment resources
- Amazon EKS/kOps — cluster provisioning practice using kOps on AWS
- kubectl — Kubernetes deployment and troubleshooting

> Retain only the tools you personally used. This repository contains kOps-related configuration; do not describe a cluster as EKS unless you actually used Amazon EKS.

## Project Structure

| Path | Purpose |
|---|---|
| `Dockerfile` | Multi-stage Maven build and Tomcat runtime image |
| `Docker-app/` | Application-related Docker resources |
| `Docker-db/` | Database container resources |
| `compose.yml` | Local multi-container configuration |
| `k8s/` | Kubernetes resource definitions |
| `kops/` | kOps cluster creation configuration/scripts |
| `manifests/` | Additional Kubernetes manifests |
| `src/` | Java web application source |
| `pom.xml` | Maven project/build configuration |
| `DEPLOYMENT.md` | Deployment notes and steps |

## Architecture at a High Level

The project is organised around a Java web application and a MySQL database:

1. Maven builds the Java application into a WAR package.
2. Docker packages the application into a container image.
3. A separate database image/configuration is provided for MySQL.
4. Docker Compose can be used for a local multi-container run.
5. Kubernetes manifests describe the application, database, configuration, storage, and supporting resources.
6. kOps configuration is provided for creating a Kubernetes cluster on AWS.
7. Kubernetes resources can be checked with `kubectl`.

The exact resources enabled in your deployment depend on the manifests and environment-specific settings you applied.

## Deployment Workflow

Use the repository's `DEPLOYMENT.md` as the source of truth for the exact commands and configuration.

Typical workflow:

1. Review the application configuration and Maven `pom.xml`.
2. Build the application Docker image using the repository's Dockerfile.
3. Build or configure the database image if required.
4. Run the application and database locally with Docker Compose for a smoke test, if used.
5. Configure the AWS and kOps settings for the target environment, if using a cloud cluster.
6. Update image names and environment-specific Kubernetes settings.
7. Configure secrets locally. Never commit real credentials.
8. Apply the Kubernetes manifests.
9. Verify pods, services, persistent volume claims, and application access.

Example verification commands (adjust the namespace to the one in your manifests):

```bash
kubectl get nodes
kubectl get pods --all-namespaces
kubectl get deployments --all-namespaces
kubectl get services --all-namespaces
kubectl get pvc --all-namespaces
```

## Screenshots

Create a `screenshots/` folder in this repository and upload your own captured screenshots. Update the image filenames below to match the uploaded files.

| Screenshot | What it demonstrates |
|---|---|
| `docker-build.png` | Docker image build |
| `docker-images.png` | Built Docker images |
| `kubernetes-pods.png` | Kubernetes pod status |
| `kubernetes-services.png` | Kubernetes services |
| `application-running.png` | Application running in a browser |
| `jenkins-pipeline.png` | CI/CD pipeline, only if used in this project |

### Docker Build
![Docker Build](screenshots/docker-build.png)

### Docker Images
![Docker Images](screenshots/docker-images.png)

### Kubernetes Pods
![Kubernetes Pods](screenshots/kubernetes-pods.png)

### Kubernetes Services
![Kubernetes Services](screenshots/kubernetes-services.png)

### Application Running
![Application Running](screenshots/application-running.png)

## What I Practised

- Building a Java web application using Maven.
- Understanding and building a multi-stage Docker image.
- Working with Docker Compose for a local application/database setup, if used.
- Deploying application and database resources using Kubernetes manifests.
- Using `kubectl` to inspect and validate Kubernetes resources.
- Practising kOps-based Kubernetes cluster provisioning on AWS, if used.
- Capturing deployment evidence and documenting the workflow.

Update this section to list the exact changes you made, the commands you ran, and the issues you resolved during your own practice.

## Learning Reference and Attribution

This repository was forked from a trainer-provided learning repository and used for hands-on DevOps practice. The original source is:

- Original repository: https://github.com/devops0014/docker-webapp-k8s

The application source and initial project structure are retained where applicable. My practical work focused on understanding the Docker/Kubernetes deployment configuration, making the required environment-specific changes, running the deployment steps, and validating the results.

## Security and Cost Notes

- Never commit AWS access keys, kubeconfig files, passwords, Kubernetes Secret values, or Docker Hub credentials.
- Use placeholders or example files for sensitive configuration.
- Remove or stop cloud resources after practice to avoid unexpected charges.
- A screenshot is evidence of the state at the time it was captured; it does not imply that the cloud environment is still running.

## Further Details

See [`DEPLOYMENT.md`](DEPLOYMENT.md) for the repository's detailed deployment notes and configuration guidance.
