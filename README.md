# AI Task Platform - Infrastructure Repository

## Overview
This repository serves as the dedicated Infrastructure Repository for the AI Task Platform. It operates strictly as the GitOps "source of truth" and contains all the declarative Kubernetes manifests required to deploy and manage the application infrastructure. 

## Repository Contents
This repository contains the Kubernetes configuration files necessary for a complete production-ready deployment. The manifests define the following resources:
* **Namespace**: Configuration for the dedicated `ai-task-platform` logical isolation environment.
* **Deployments**: Workload management configurations for the Frontend, Backend API, Python Worker, MongoDB, and Redis components.
* **Services**: Internal ClusterIP routing to enable secure service discovery between the microservices.
* **Ingress**: External routing rules acting as an API Gateway to handle inbound browser traffic.
* **ConfigMaps & Secrets**: Secure management of environment variables, database URIs, and non-sensitive configuration data.
* **Resource Limits & Probes**: Strict CPU/Memory allocations and defined Liveness/Readiness probes to guarantee cluster stability and self-healing.

## GitOps Workflow
This repository is deeply integrated into an automated CI/CD and GitOps pipeline:
1. **Source of Truth**: Argo CD continuously monitors this repository for any changes to the deployment manifests.
2. **CI/CD Integration**: When a new Docker image is built and pushed by the application pipeline, the GitHub Actions workflow automatically updates the respective image tags within this repository.
3. **Auto Sync**: Upon detecting an updated image tag or modified manifest, Argo CD's automatic synchronization (Auto Sync) triggers instantly.
4. **Deployment**: Argo CD applies the new state to the Kubernetes cluster, executing rolling updates without manual intervention.

## Setup Instructions for Argo CD
To link this infrastructure repository to your cluster:
1. Ensure your Kubernetes cluster is running and Argo CD is fully installed.
2. Create a new Application in the Argo CD Dashboard.
3. Set the **Repository URL** to this Git repository's URL.
4. Set the **Path** to the directory containing your YAML manifests.
5. Set the **Destination Namespace** to `ai-task-platform`.
6. Enable **Auto Sync** in the Argo CD application settings.
