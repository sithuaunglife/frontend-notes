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
### Terminal tool name 1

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
