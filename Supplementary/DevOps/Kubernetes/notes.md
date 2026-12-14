# Kubernetes

## Facts
- Kubernetes: A container orchestration platform that manages, deploys, and scales containers, similar to how a music orchestra conductor coordinates musicians.
- Kubernetes manages containerized applications with networking, multi-container deployment, self-healing, auto-scaling, load balancing, automated rollouts and rollbacks, secret and configuration management, storage orchestration, resource optimization, and cluster management.
- Kubernetes: Manages and runs containers but does not build container images. Use Docker or another image-building tool to build them.
- Pod: The smallest deployable unit in Kubernetes. It can contain one or more containers running application components such as MVC services or databases, while connecting to external storage like Amazon S3.
- Local Kubernetes: I can run a local Kubernetes cluster using Minikube, Kind, or Docker Desktop for development and testing.
- There are many Pods inside a Node, and many Nodes inside a Cluster.
- Control Plane controls and manages all the Nodes and Pods, like a pilot controlling an aircraft.
- You can enable Kubernetes directly from Docker Desktop settings.
- Nodes are like physical or virtual computers that run Pods.
- You can enable virtual Nodes inside Docker Desktop Kubernetes settings.
- Kubernetes Cluster is the entire Kubernetes environment containing the Control Plane and Worker Nodes. Worker Nodes contain Pods, and Pods contain one or more containers.
- You can create multiple Kubernetes clusters.

## Syntax
**Heading 1**
```js 
 <!-- code here -->
```
- Description


**Heading 2**
```js 
 <!-- code here -->
```
- Description

## Terminal Commands
### PowerShell

- `winget install Kubernetes.kind` Installs Kind on Windows using WinGet.
- `winget install Kubernetes.kubectl` Installs kubectl on Windows using WinGet to communicate with and manage Kubernetes clusters.
- `kind create cluster --name <name>` Creates a local Kind Kubernetes cluster with the specified name.
- `kind get clusters` Lists all existing Kind clusters.
- `kind delete cluster --name <name>` Deletes the existing Kind cluster with the specified name.


**Heading 2**
```bash
 <!-- code here -->
```
- Description


### Terminal tool name 2

**Heading 1**
```bash
 <!-- code here -->
```
- Description


**Heading 2**
```bash
 <!-- code here -->
```
- Description

## Tools
- Kind: Runs a local Kubernetes cluster, including the control plane, for development and testing.
- Amazon EKS (Elastic Kubernetes Service): A managed Kubernetes service on AWS. AWS manages the control plane.
- Google Kubernetes Engine (GKE): A managed Kubernetes service on Google Cloud. Google manages the control plane.
- Azure Kubernetes Service (AKS): A managed Kubernetes service on Microsoft Azure. Azure manages the control plane.

