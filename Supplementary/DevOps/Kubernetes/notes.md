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
- Kubectl CLI: Used to manage and interact with Kubernetes clusters.
- Kind CLI: Used to create and manage local Kubernetes clusters using Docker containers.
- You need to create a Kubernetes YAML configuration file to define and deploy a Pod.
- Even if a Docker image exists locally, Kind cannot automatically access it because Kind runs Kubernetes nodes inside Docker containers. You need to load the image into your Kind cluster.
- `imagePullPolicy: IfNotPresent`: Uses the local image if it already exists in the cluster. Otherwise, Kubernetes pulls the image from the container registry.
- `replicas: 3`: Specifies the total number of Pod copies to run.
- `kind: Pod`: Runs your application, while `kind: Deployment` manages your application's Pods, including scaling and replacing failed Pods. In production, Deployment is generally preferred over creating standalone Pods. If you want to manage multiple replicas, it is better to use `kind: Deployment`.
- `kind: ServiceAccount` Creates an identity for an application or process running inside a Kubernetes cluster to interact with the Kubernetes API using assigned permissions. 
- HPA (Horizontal Pod Autoscaler): Automatically scales the number of Pod replicas based on resource usage, such as CPU and memory, if configured.
- `minReplicas: 2`: Sets the minimum number of Pod replicas. `maxReplicas: 6`: Sets the maximum number of Pod replicas.
- `desiredCapacity: 2`: Specifies the desired number of instances to run in an Auto Scaling Group.
- Kubernetes Cluster Autoscaler: Automatically scales the number of cluster nodes by adding or removing nodes based on resource requirements, if configured.
- In Kubernetes, if you don't have the correct permissions, you cannot perform the restricted actions.
- Cluster and Pod are different concepts: A Cluster is the entire Kubernetes environment, while a Pod is the smallest deployable unit running inside a Cluster.

## Syntax
**YAML configuration to run Replicas**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: task-api
  name: task-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: task-api
  template:
    metadata:
      labels:
        app: task-api
    spec:
      containers:
      - image: task-api:1.0.0
        name: task-api
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 3000
```
- `apiVersion: apps/v1` — Changed from v1 because Deployment belongs to the apps API group.
- `kind: Deployment` — Changed from Pod to Deployment to manage multiple Pod replicas and maintain the desired number of running Pods.
- `spec.selector` — Added to tell the Deployment which Pods it manages by matching their labels.
- `spec.template` — Added to define the Pod template that the Deployment uses to create and manage replicas.

## Terminal Commands
### PowerShell

- `winget install Kubernetes.kind` Installs Kind on Windows using WinGet.
- `winget install Kubernetes.kubectl` Installs kubectl on Windows using WinGet to communicate with and manage Kubernetes clusters.
- `kubectl version --client` Check the installed kubectl client version.
- `kind create cluster --name <name>` Creates a local Kind Kubernetes cluster with the specified name.
- `kind get clusters` Lists all existing Kind clusters.
- `kind delete cluster --name <name>` Deletes the existing Kind cluster with the specified name.
- `kubectl config get-contexts` Lists all available Kubernetes contexts configured on your machine.
- `kubectl config current-context` Displays the currently active Kubernetes context.
- `kubectl config use-context kind-<name>` Switches the active Kubernetes cluster to another Kind cluster.
- `kubectl get nodes` Lists all nodes in the active Kubernetes cluster.
- `kubectl get pods`: Lists all pods in the active Kubernetes cluster.
- `kubectl get pods -w`: Watches Pods and continuously displays updates when their status changes.
- `kubectl apply -f nginx-pod.yaml`: Runs the Pod using the configuration file. `-f` means file. You need a YAML configuration file to run this command.
- `kubectl run task-api --image=task-api:1.0.0 --port=3000`: Runs a Pod without needing a YAML configuration file.
- `kind load docker-image <IMAGE_NAME>:<TAG> --name <CLUSTER_NAME>`: Loads a local Docker image into the specified Kind cluster. You don't need to include `kind-` in the cluster name.
- `kubectl run task-api --image=task-api:1.0.0 --port=3000 --dry-run=client -o yaml > pod.yaml`: Generates the Pod configuration file and saves it as pod.yaml without actually running the Pod.
- `kubectl delete pod <name>`: Deletes the specified Pod from the cluster.
- `kubectl get hpa` Lists all Horizontal Pod Autoscalers (HPA) in the Kubernetes cluster.
- `kubectl get svc shop-app-service api-app-service shop-dashboard-service` Displays the specified Kubernetes Services to verify that AWS Load Balancers have been assigned hostnames.
- `kubectl port-forward pod/test-api 3000:80` Forward a local port to a port inside a Kubernetes Pod.
- `kubectl delete deployment <deployment-name>` Deletes the Deployment and all Pods managed by it.

**YAML configuration to run a Pod**
```yaml 
kubectl run nginx \
  --image=nginx:latest \
  --port=80 \
  --dry-run=client \
  -o yaml > nginx-pod.yaml
```
- `--dry-run=client`: Generates the YAML configuration without actually creating the Pod.
- `-o yaml > nginx-pod.yaml`: Outputs the YAML configuration and saves it to `nginx-prod.yaml`.
- `--dry-run=client \` `-o yaml > nginx-prod.yaml` Both are optional and not required to run the image.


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
- Prometheus: An open-source monitoring and alerting system that collects and stores metrics to monitor the health and performance of applications and infrastructure.

