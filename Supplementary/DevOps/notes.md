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

