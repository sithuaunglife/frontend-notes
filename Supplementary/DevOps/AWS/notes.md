# AWS

## Facts
- The three basic building blocks of a typical AWS web application are Application (MVC), S3 Storage, and Database.
- Amazon Lightsail is affordable, fast to get started with, easy to purchase, and easy to use. It is suitable for beginners who want to learn cloud computing and basic DevOps. It is designed to simplify cloud infrastructure management, making it easier than starting directly with more complex AWS services like EC2, VPC, and other configurations.
- AWS Lightsail Instances are similar to DigitalOcean Droplets. They are both VPS.
- Amazon Lightsail: A click-and-build cloud platform that allows me to create VPS instances, databases, storage, and load balancers through a simple graphical interface without manually configuring everything from scratch.
- Amazon Lightsail is pretty much similar to DigitalOcean. Both provide a simplified, click-and-build experience for creating and managing cloud infrastructure without dealing with complex configurations from scratch.
- Amazon Lightsail: Provides a simplified container service for deploying containerized applications without managing the underlying infrastructure directly.
- Amazon Lightsail Database: Provides managed database hosting for applications without requiring a separate Amazon RDS instance. Choose RDS when more database configuration, flexibility, or advanced features are needed.
- Disk: Storage for your server.
- Bucket: Storage for your application's files in the cloud.
- Amazon EC2: Provides customizable computing resources with greater control over server configurations, networking, scaling, and infrastructure. When using EC2, Lightsail is not necessary for the same application because EC2 can handle those infrastructure requirements.
- Amazon ECS (Elastic Container Service): A managed container orchestration service that allows me to deploy, manage, and scale containerized applications using Docker containers on AWS.
- AWS Fargate: A serverless compute engine for running containers with ECS or EKS without having to provision or manage the underlying servers.
- Amazon EKS: A managed Kubernetes service that allows me to run and orchestrate containerized applications using EC2 worker nodes or Fargate without managing the Kubernetes control plane myself.
- AWS Lambda: A serverless compute service that allows me to run backend functions in response to events without managing servers or infrastructure.
- AWS Elastic Beanstalk: A managed application deployment service that simplifies deploying, managing, and scaling applications on AWS without manually configuring the underlying infrastructure. It is conceptually similar to Coolify.
- Database Endpoint: The hostname used by an application to connect to a database. Public accessibility is disabled by default in common private database configurations to prevent direct access from the public internet.
- Database Public Accessibility: Can be temporarily enabled to connect directly from my local computer for quick database access, data export, and downloads. Restrict access to my IP address for security.
- Amazon ECR (Elastic Container Registry): A managed container image registry service for storing, managing, and distributing Docker images. It is conceptually similar to Docker Hub.
- Amazon ECR + EKS: Using both services within the AWS ecosystem can provide faster container image transfers and more private network connectivity compared to relying on an external container registry.
- Amazon RDS: A managed relational database service that allows me to create, operate, and scale databases without manually managing the underlying database infrastructure.
- Amazon RDS is a managed relational database service that can be used with EC2, Lightsail, and other AWS application hosting services. It is useful when I want database management separated from my application server.
- Amazon Aurora: A cloud-native relational database engine developed by AWS that is compatible with MySQL and PostgreSQL, offering high performance, availability, and scalability.
- Aurora is AWS's own cloud-native relational database engine.
- Amazon ElastiCache: A fully managed in-memory caching service that improves application performance by storing frequently accessed data in memory, reducing database queries and response times.
- Messaging and Event Streaming Services: AWS provides services for message queuing, notifications, event routing, and real-time data streaming, although not all services are included in the Free Tier.
- AWS ALB (Application Load Balancer): A managed Layer 7 load balancer that distributes incoming HTTP/HTTPS traffic across multiple application targets. It provides functionality similar to NGINX load balancing.
- AWS NLB (Network Load Balancer): A managed Layer 4 load balancer that distributes incoming TCP, UDP, and TLS traffic across multiple targets, providing high performance and low latency.
- Amazon CloudFront: A global Content Delivery Network (CDN) that delivers website content, images, videos, and other assets through geographically distributed edge locations to reduce latency and improve performance. It can be integrated with S3 to deliver stored files faster to users around the world.
- Amazon Route 53: A scalable DNS (Domain Name System) service that manages domain name resolution and routes incoming requests to the appropriate application endpoints.
- Amazon Route 53: Allows me to purchase new domain names directly through AWS or configure custom domains purchased from other domain registrars.
- For small projects, I can use Cloudflare DNS with AWS Lightsail for simple and convenient domain management. For larger AWS-based projects, I can use Route 53 for deeper integration with AWS services and infrastructure.
- AWS IAM (Identity and Access Management): Used to manage identities, roles, and permissions to control who can access AWS services and resources, such as Amazon S3 and EC2.
- AWS Secrets Manager: A managed service for securely storing, retrieving, rotating, and managing sensitive information such as database credentials, API keys, and application secrets.
- AWS CodeBuild: A managed build service used in the CI process to compile source code, run tests, and produce build artifacts. It is conceptually similar to GitHub Actions.
- AWS CodeDeploy: A deployment service used in the CD process to automate application deployments to supported compute environments.
- Amazon CloudWatch: A monitoring service that collects and tracks metrics, logs, and events from AWS resources and applications. It helps monitor application performance, detect errors, set alarms, and troubleshoot issues.
- IaC (Infrastructure as Code) is the practice of managing and provisioning infrastructure using configuration files or code instead of manually setting everything up through a graphical interface.
- Terraform: An Infrastructure as Code (IaC) tool developed by HashiCorp that allows me to define, provision, and manage infrastructure across multiple cloud providers using HCL (HashiCorp Configuration Language). It offers a free CLI, supports local state management, and uses the Business Source License (BSL) rather than an open-source license.
- AWS CloudFormation: An Infrastructure as Code (IaC) service that allows me to define, provision, and manage AWS resources using YAML or JSON templates. It serves a similar purpose to Terraform but focuses on AWS infrastructure.
- AWS CDK (Cloud Development Kit): An Infrastructure as Code (IaC) framework that allows me to define AWS infrastructure using modern programming languages such as TypeScript and Python. It serves as a code-based alternative to writing CloudFormation templates manually. It does not natively support third-party cloud providers such as Azure or DigitalOcean.
- AWS CLI (Command Line Interface): A command-line tool that allows me to interact with, manage, and automate AWS services directly from the terminal without using the AWS Management Console.
- AWS Region: Copy your AWS account's home region (e.g. us-east-1) from the AWS Console URL in your browser and paste it into the AWS CLI configuration.
- Default Output Format: Choose how AWS CLI displays command results. Available formats include `json` (structured data), `yaml` (human-readable data), `table` (formatted tables), and `text` (tab-separated text). I use `json` as the default format because it is versatile and easy to process programmatically.
- EC2 Setup: Create a VPC, Internet Gateway, subnet, and route table to configure network connectivity for an EC2 instance.
- Delete EC2 Instance: I can terminate an EC2 instance when I no longer need it. Terminating an instance permanently deletes it, although attached resources such as EBS volumes may remain depending on their settings.
- S3 Bucket Deletion: An S3 bucket must be empty before it can be deleted. If it contains objects, they must be deleted first.
- Region Mismatch: An incorrect AWS region configuration in Pulumi can cause deployment errors.

## Syntax
**Create CloudFormation JSON Template**
```json
{
  "Resources": {
    "MyBucket": {
      "Type": "AWS::S3::Bucket"
    }
  }
}
```
- Create a `sample-minimal.json` file containing the AWS infrastructure configuration. This example defines an Amazon S3 bucket that CloudFormation will create when deploying the stack.
- Write the JSON template file and use it with the AWS CloudFormation deploy command to create an S3 bucket on AWS.


**AWS CDK Minimal Stack**
```ts
import * as cdk from 'aws-cdk-lib';
import * as s3 from 'aws-cdk-lib/aws-s3';

export class MinimalStack extends cdk.Stack {
  constructor(scope: cdk.App, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    // Minimal L2 Construct: creates a fully managed S3 bucket
    new s3.Bucket(this, 'MyFirstBucket');
  }
}
```
- Creates a `lib/minimal-stack.ts` file containing the TypeScript code that defines the AWS infrastructure resources for the CDK stack.
- Defines a minimal AWS CDK stack using TypeScript. It uses the S3 L2 Construct (`s3.Bucket`) to define an Amazon S3 bucket, which AWS CDK synthesizes into a CloudFormation template for deployment.

## Terminal Commands
### AWS CLI

- ```irm https://awscli.amazonaws.com/v2/install.ps1 | iex``` Downloads and installs AWS CLI on Windows through PowerShell.
- ```aws configure``` Log in to your AWS account and configure your access credentials, default region, and output format.
- `rm -f ~/.aws/credentials ~/.aws/config`: Remove the saved AWS credentials and configuration files to log out of your AWS CLI account. This also removes your saved default region and output format.
- `aws configure list`: Check your configured AWS credentials, default region, and output format.
- `aws sts get-caller-identity`: Check which AWS account and IAM identity you're currently logged in as.
- `aws configure --profile <name>`: Create and configure a named AWS CLI profile with its own credentials, default region, and output format. This allows me to manage multiple AWS accounts or configurations on the same machine.
- `aws configure list-profiles`: List all configured AWS CLI profiles on my machine.
- `aws s3 ls`: List all S3 buckets in my AWS account that my configured credentials have permission to access.
- `aws s3 mb s3://<bucket-name> --region <region-name>`: Create a new S3 bucket in the specified AWS region. I can also omit `--region` to use my default AWS CLI region. `mb` stands for make bucket.
- `npx cdk init app --language typescript` Initializes a new AWS CDK application using TypeScript and generates the starter project structure.
- `npx cdk bootstrap` Bootstrap your AWS environment (one-time per account/region).
- `npx cdk synth`: Previews and inspects the infrastructure configuration before deployment.
- `npx cdk deploy`: Deploys the CDK stack to AWS.
- `npx cdk destroy`: Deletes the deployed CDK stack and its resources.

**AWS EC2 Launch**
```bash
aws ec2 run-instances \
  --image-id ami-0be7d1b5b9749d43a \
  --instance-type t4g.small \
  --key-name my-ec2-key \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=my-quick-server}]' \
  --query "Instances[0].[InstanceId, PublicIpAddress]" \
  --output table
```
- Launch a new EC2 instance using the specified AMI, instance type, and key pair. Assign a Name tag to the instance and display its Instance ID and Public IP address in a table format.
- The `--key-name` option is optional. If I launch an instance without a key pair, I need another access method, such as AWS Systems Manager Session Manager, to connect to it.
- `--image-id`: Specifies the Amazon Machine Image (AMI), which contains the operating system and other software configuration for the EC2 instance. I can find the AMI ID by going to the EC2 page → AMI Catalog and selecting my preferred operating system.
- `--instance-type`: Specifies the EC2 instance size and resources. I can choose an available instance type from the EC2 page when launching an instance.
- `Value=my-quick-server`: Specifies the value of the EC2 instance's Name tag, which helps me identify the instance in the AWS Console.


**Deploy Minimal CloudFormation Stack to AWS**
```bash
aws cloudformation deploy \
  --template-file sample-minimal.yaml \
  --stack-name my-first-cfn-stack
```
- Deploys a minimal AWS CloudFormation stack using the specified YAML template. CloudFormation reads the template and creates or updates the AWS resources defined in it.
- You can check the deployment status and created resources in the AWS Management Console under CloudFormation → Stacks.


**AWS ECR Docker Login**
```bash
aws ecr get-login-password --region ap-southeast-2 | \
  docker login --username AWS --password-stdin 542601847638.dkr.ecr.ap-southeast-2.amazonaws.com
```
- `aws ecr get-login-password`: Gets an authentication token from AWS ECR.
- `--region ap-southeast-2`: Specifies the AWS region.
- `docker login`: Logs in to the Docker registry.
- `--username AWS`: Uses AWS as the username.
- `--password-stdin`: Passes the password through standard input.
- `542601847638.dkr.ecr.ap-southeast-2.amazonaws.com`: Your AWS ECR registry URL.
- Authenticates Docker with your AWS ECR registry so you can push and pull container images.


**AWS ECR Create Repositories**
```bash
aws ecr create-repository --repository-name example-shop-api --region ap-southeast-2 || true
aws ecr create-repository --repository-name example-shop-app --region ap-southeast-2 || true
aws ecr create-repository --repository-name example-shop-dashboard --region ap-southeast-2 || true
```
- `aws ecr create-repository`: Creates a new ECR repository. You only need to run this command once when setting up a new repository.
- `--repository-name`: Specifies the repository name.
- `--region`: Specifies the AWS region.
- `|| true`: Prevents the command from stopping if repository creation fails. For example, if the repository already exists.


**AWS – Building and Pushing Docker Images to ECR**
```bash
docker buildx build --platform linux/amd64 --target prod \
  -t 542601847638.dkr.ecr.ap-southeast-2.amazonaws.com/example-shop-api:latest \
  ./services/api-app --push
```
- `docker buildx build`: Builds a Docker image using Buildx.
- `--platform linux/amd64`: Specifies the target CPU architecture.
- `--target prod`: Builds the prod stage from the Dockerfile.
- `-t`: Assigns a name and tag to the image. It also specifies the registry where the image will be pushed.
- `./services/api-app`: Specifies the build context directory.
- `--push`: Pushes the built image directly to AWS ECR repository.
- `-t username/my-api:latest` → Docker Hub (default registry).
- `-t 542601847638.dkr.ecr.ap-southeast-2.amazonaws.com/my-api:latest` → AWS ECR (AWS ECR registry).
- Builds a production Docker image for the API and pushes it directly to AWS ECR.


**Switching to Another EKS Cluster**
```bash
aws eks update-kubeconfig --region ap-southeast-2 --name shop-eks-cluster kubectl get nodes
```
- Updates your kubeconfig and switches to another EKS cluster.
- `kubectl get nodes`: Lists the nodes in the connected EKS cluster.


**Create the Database Secret in Kubernetes**
```bash
DATABASE_URL=$(pulumi stack output databaseUrl --show-secrets)

kubectl create secret generic postgres-secret \
  --from-literal=POSTGRES_DB=shop \
  --from-literal=POSTGRES_USER=shop \
  --from-literal=POSTGRES_PASSWORD="asdffdsa" \
  --from-literal=DATABASE_URL="$DATABASE_URL" \
  --dry-run=client -o yaml | kubectl apply -f -
```
- `DATABASE_URL=$(pulumi stack output databaseUrl --show-secrets)`: Retrieves the database URL from Pulumi stack outputs and stores it in a variable.
- `kubectl create secret generic postgres-secret`: Creates a Kubernetes Secret named postgres-secret.
- `--from-literal`: Adds key-value pairs to the Secret.
- `--dry-run=client`: Generates the Secret configuration without creating it immediately.
- `-o yaml`: Outputs the Secret configuration in YAML format.
- `| kubectl apply -f -`: Pipes the generated YAML into kubectl apply to create or update the Secret in Kubernetes.
- Retrieves the database URL and creates or updates a Kubernetes Secret containing the database credentials and connection URL.


**Install Kubernetes Metrics Server (Prerequisite for HPA)**
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Verify metrics collection (wait ~30 seconds for initial collection):
kubectl top nodes
kubectl top pods
```
- `kubectl apply -f`: Installs Metrics Server using the YAML configuration from the URL.
- `kubectl top nodes`: Displays resource usage (CPU and memory) of Kubernetes nodes.
- `kubectl top pods`: Displays resource usage (CPU and memory) of Kubernetes Pods.
- Installs Metrics Server to collect resource usage metrics, which are required for HPA to scale Pods based on CPU or memory usage.


- `kubectl apply -k k8s/eks` Deploys all application workloads and auto-scalers using Kustomize.
- `kubectl apply -f k8s/eks/cluster-autoscaler.yaml` Deploys Cluster Autoscaler to automatically scale EC2 worker nodes. Use this command if you need automatic node scaling.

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
- An AWS account is required to use Amazon EKS (Elastic Kubernetes Service), as EKS is AWS's managed Kubernetes service.
- Amazon Lightsail VPS (Instances) Plans & Purchasing Recommendations:
 - Plan 1: 
 - 4 GB RAM
 - 2 vCPUs / 80 GB SSD / 2 TB Transfer
 - Suitable for:
 - Hosting Next.js applications.
 - Running Laravel backend applications.
 - Running PostgreSQL or MySQL databases.
 - Docker and Docker Compose.
 - Hosting multiple lightweight services.
 - Small business applications.
 - Recommendation: Choose this plan when I want to host a complete web application with frontend, backend, and database services on the same server.
 - Plan 2: 
 - 2 GB RAM
 - 2 vCPUs / 60 GB SSD / 1.5 TB Transfer
 - Suitable for:
 - Hosting small Next.js applications.
 - Running lightweight Laravel APIs.
 - NGINX reverse proxy.
 - Learning Docker and Docker Compose.
 - Hosting personal projects.
 - Running a few lightweight services.
 - Recommendation: Choose this plan when I want to learn deployment and host personal frontend projects without spending too much.
 - Plan 3: 
 - 1 GB RAM
 - 2 vCPUs / 40 GB SSD / 1 TB Transfer
 - Suitable for:
 - Hosting static websites.
 - Running NGINX.
 - Lightweight backend APIs.
 - Basic Docker experiments.
 - Learning SSH and Linux administration.
 - Practicing basic server deployment.
 - Recommendation: Choose this plan when I mainly want to learn Linux, SSH, NGINX, and basic deployment or host lightweight websites.
 - Plan 4:
 - 512 MB RAM
 - 2 vCPUs / 20 GB SSD / 512 GB Transfer
 - Suitable for:
 - Basic Linux administration.
 - SSH practice.
 - Simple static websites.
 - Lightweight NGINX services.
 - Basic networking experiments.
 - Recommendation: Choose this plan when I only need a cheap environment for basic Linux and server administration practice. Avoid using it for multiple applications or resource-heavy Docker workloads.
- Amazon Lightsail managed database Plan & Purchasing Recommendation:
 - 1 GB RAM
 - 2 vCPUs / 40 GB SSD / 100 GB Transfer
 - Recommendation: Suitable for personal projects, lightweight applications, development, and testing. It may also support small business applications with modest workloads, but I should consider a larger encrypted plan for production business data. Choose a High Availability plan when business operations require greater uptime and database redundancy.
- Bucket Storage: 5 GB storage with 25 GB transfer is generally enough for learning and personal projects, while 100 GB storage with 250 GB transfer can be a reasonable starting point for small business applications, depending on file sizes and usage.
