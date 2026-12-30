# DevOps

## Facts
- DevOps involves writing code, but focuses more on automation, infrastructure, configuration, deployment, and system operations rather than application feature development.
- MVC = Model, View, Controller
- MVC is an architectural pattern that separates an application's responsibilities into three main components:
 - Model: Manages data and business logic.
 - View: Handles the user interface and presentation.
 - Controller: Handles user input and coordinates communication between the Model and View.
- The 3 Levels of Software Architecture
 - Software architecture can be understood across three distinct levels of abstraction.
 - Level 1: Physical Infrastructure (Tiers)
 - Question: Where does the software physically run across network boundaries?
 - Describes how application components are distributed across physical or logical machines.
 - 1-Tier · 2-Tier · 3-Tier · N-Tier
 - Level 2: Deployment Topology
 - Question: How are application components packaged, deployed, and distributed?
 - Describes how deployable application units are structured and deployed.
 - Monolith · Modular Monolith · Microservices
 - Level 3: Internal Code Architecture
 - Question: How is the code organized internally, and how do its components interact?
 - UI / Presentation Patterns: MVC (Model–View–Controller), MVP (Model–View–Presenter), MVVM (Model–View–ViewModel)
 - Domain & Business Logic Patterns: Layered Architecture, Hexagonal Architecture (Ports & Adapters), Clean Architecture
- Tier means the amount of physical hardware being used. If you run all application components on one physical machine, it is considered 1-Tier. If you distribute them across two physical machines, it is considered 2-Tier.
- If you run all three MVC components on one physical machine, it can be considered a 1-Tier deployment.
- Remote servers are considered separate computing machines from your local computer. When application components are distributed across these machines, they form separate deployment tiers.
- If you run the application and database locally on the same machine instead of using remote servers, it is considered a 1-Tier deployment.
- VPC (Virtual Private Cloud): A logically isolated virtual network in the cloud that allows servers to communicate with each other securely. Think of it as a virtual container or private network that wraps all those servers inside.
- Layer refers to the logical separation of application responsibilities within the code.
- Tier refers to the physical or deployment separation of application components across machines, servers, or environments.
- N-tier refers to an architecture that has multiple tiers and is also called Multi-tier Architecture.
- N represents any number of tiers.
- A service can run on one server or across multiple servers.
- In Software Architecture, MVC is a design pattern that separates application responsibilities into three components: Model, View, and Controller. It can be used inside a monolithic application.
- In System Architecture, 3-tier architecture separates an application into three tiers: Presentation Tier, Application / Business Logic Tier, and Data Tier. MVC is a design pattern that can be used to organize these tiers.
- System Architecture focuses on the overall structure of a system, including servers, networks, databases, infrastructure, and how components communicate.
- Software Architecture focuses on the internal structure of software applications, including how components are organized and interact.
- We need more tiers if we want to separate the system for scaling.
- We need more layers if we want to organize our code and separate responsibilities.
- Docker Engine uses images to create and run containers for an MVC application, MySQL, and S3-compatible storage.
- Kubernetes (K8s) uses a Control Plane to manage and orchestrate containers across multiple machines instead of managing containers directly with Docker Engine.
- Docker → Builds images and runs containers. Commonly used for local development and deployment.
- Kubernetes (K8s) → Orchestrates containers across multiple machines. Commonly used for production environments, including cloud infrastructure.
- Kind (Kubernetes IN Docker) is a tool for creating and running local Kubernetes clusters using Docker containers. It is commonly used for local Kubernetes development and testing.
- Microservices run independently but can communicate with each other through APIs or messaging when needed.
- gRPC (Google Remote Procedure Call) is a communication framework that allows services to communicate with each other over a network.
- You need to understand basic networking to understand production environments and Kubernetes because they involve networking concepts such as VPC, IP addresses, subnets, and routing.
- In real-world networking, the TCP/IP 4-layer model is commonly used to understand how devices communicate over networks.
- Network transmission can use wired or wireless connections. Wired connections use physical cables, such as Ethernet cables, to transmit data. Wired connections generally provide faster and more stable speeds with lower latency than wireless connections.
- IPv4 addresses consist of 4 segments (octets) separated by dots. Each segment has a value ranging from 0 to 255.
- IPv6 addresses consist of 8 groups (hextets) separated by colons.
- Private IP addresses are used within private networks and are not directly accessible from the public internet.
- Public IP addresses are globally routable and can be used to communicate over the internet.
- Public IP addresses are usually assigned by an ISP or cloud provider.
- When you rent a cloud server or VPS, the provider may assign a public IP address so people can access your server over the internet.
- Private IPv4 addresses are divided into three reserved ranges, historically associated with Class A, Class B, and Class C. Class A: 10.0.0.0/8, Class B: 172.16.0.0/12, Class C: 192.168.0.0/16.
- When using a personal PC on a home or office network, it usually receives a private IP address from the router.
- The router uses NAT (Network Address Translation) to allow devices with private IP addresses to communicate with the internet through its public IP address.
- When you buy or rent a server from a provider, they can assign a dedicated public IP address to your server. Other customers cannot use the same IP as their own dedicated public IP while it is assigned to your server. You can use that public IP to route internet traffic to your server.
- When using Docker and Kubernetes on my own local machine, they usually use private IP addresses to communicate with each other.
- On my local machine, I can still separate services using private IP addresses. However, I don't automatically get a dedicated public IP address for each service to make them reachable from the internet.
- When running services on my local machine, I need to configure port forwarding, a reverse proxy, or another method to expose them to the internet.
- You can use Supervisor or PM2 to keep your server running even after closing the terminal or browser, as long as your computer is still running. You can also configure them to automatically start your server when you boot up your computer.
- Serverless architectures often use services such as AWS Lambda or similar platforms to run backend functions without managing servers. AWS Lambda requires code to follow its supported runtimes and handler requirements. DigitalOcean App Platform allows me to deploy standard applications or containers without writing code specifically for App Platform. DigitalOcean also provides a separate serverless Functions service. Cloudflare provides Cloudflare Workers, a serverless platform that allows me to run backend code without managing servers.
- Serverless architecture looks similar to N-tier architecture, but uses managed cloud services to run application logic without managing servers.
- Subnetting is represented using / followed by a prefix length. For example: `1.0.0.0/24`.
- An IPv4 address has 4 octets (1.0.0.0), and each octet contains 8 bits, making a total of 32 bits.
- Subnetting is used to divide networks into smaller networks and determine which IP addresses belong to the same network.
- In Subnetting, `8/8/8/8` represents the 4 octets of an IPv4 address. When multiple octets are combined, it becomes `/16`, `/24`, and `/32`. `/16` means the first two octets must be the same. `/24` means the first three octets must be the same. `/32` means all four octets must be the same. For Example: `1.0.0.1/24` and `1.0.0.2/24` belong to the same network because the first three octets are the same. `1.0.1.0/16` and `1.0.2.0/16` belong to the same network because the first two octets are the same. `1.0.0.1/24` and `1.0.1.0/24` belong to different networks because the first three octets are not the same. `1.0.0.0/16` and `1.1.0.0/16` belong to different networks because the first two octets are not the same.
- If two devices use the exact same IP address, it creates an IP address conflict, not a different network.
- A VPC (Virtual Private Cloud) can contain both public and private subnets.
- Public Subnet: Uses an Internet Gateway directly to communicate with the internet.
- Private Subnet: Cannot access the Internet Gateway directly. It usually uses a NAT Gateway located in a public subnet to access the internet.
- The Internet Gateway (IGW) is the component that connects your VPC to the internet.
- Firewall: Filters network traffic based on rules to allow or block incoming and outgoing connections.
- DNS (Domain Name System) is the phone book of the internet. Humans remember domain names (`api.mycompany.com`), but computers communicate using numerical IP addresses (`142.250.190.46`). DNS translates human-friendly domain names into IP addresses so devices can locate servers.
- DNS Record Types:
 - A (Address): Maps a domain name to an IPv4 address.
 - Example: api.example.com → 54.210.88.99
 - CNAME (Canonical Name): Creates an alias that points to another domain name.
 - Example: www.example.com → example.com
 - ALIAS / ANAME: Allows CNAME-like routing at the root domain (@).
 - Example: example.com → my-alb-123.us-east-1.elb.amazonaws.com
 - MX (Mail Exchange): Directs emails to the destination mail server.
 - Example: example.com → 10 mail.google.com
 - TXT (Text): Stores text information such as SPF, DKIM, and domain verification records.
 - Example: "v=spf1 include:_spf.google.com ~all"
 - PTR (Pointer): Maps an IP address back to a hostname (Reverse DNS).
 - Example: 54.210.88.99 → ec2-54-210-88-99.compute.amazonaws.com
 - NS (Name Server): Specifies the authoritative nameservers responsible for a DNS zone.
 - Example: example.com → ns-1.awsdns.com
- The Evolution to Container Orchestration: The Manual Era (Zip, FTP & cPanel) => The Version Control Era (Git & Remote Repositories) => The Automation Era (CI/CD Pipelines) => The Container Era (Docker) => The Orchestration Era (Kubernetes)
- In the future, CI/CD processes may increasingly be handled by AI. AI agents could review code, generate tests, detect pipeline failures, troubleshoot issues, and assist with deployment.
- Infrastructure complexity:
 - 1. Vercel / Railway
 - Easiest
 - Platform-as-a-Service (PaaS)
 - The platform handles most server provisioning, deployment, and infrastructure management.
 - 2. AWS Lightsail / DigitalOcean
 - Virtual Private Server (VPS)
 - You manage the operating system, runtime, deployment, web server, and security.
 - 3. AWS EC2 / Cloud Infrastructure
 - Infrastructure-as-a-Service (IaaS)
 - More control over compute, networking, storage, security, and infrastructure configuration.
 - 4. Kubernetes
 - Advanced
 - Container orchestration
 - Manage containerized applications across clusters of machines, including scaling, scheduling, service discovery, and recovery.
- Cloud-Based Development: Some companies use cloud development environments instead of local machines to provide shared, consistent development environments for their teams.
- CI/CD pipelines can often encounter issues during deployment.
- Build time consumes server resources (CPU and memory), which can increase infrastructure costs, especially when builds run on paid cloud servers or CI/CD platforms.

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
- Notes

