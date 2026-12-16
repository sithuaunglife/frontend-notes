# Pulumi

## Facts
- Pulumi: An open-source Infrastructure as Code (IaC) platform that allows me to define, provision, and manage infrastructure using programming languages such as TypeScript, Python, Go, and C#. It supports multiple cloud providers, including AWS, Azure, Google Cloud, and DigitalOcean.

## Syntax
**Pulumi Minimal Stack**
```ts
import * as aws from "@pulumi/aws";

// 1-line declaration of an Amazon S3 Bucket
const bucket = new aws.s3.BucketV2("my-first-bucket");

// Export the bucket identifier as a stack output
export const bucketId = bucket.id;
```
- Defines an AWS S3 bucket using Pulumi TypeScript and exports its ID as a stack output.


**Heading 2**
```js 
 <!-- code here -->
```
- Description

## Terminal Commands
### Pulumi CLI

- `pulumi new aws-typescript --yes` Initializes a new Pulumi AWS project using TypeScript with default settings.
- `pulumi preview` Previews and inspects the infrastructure configuration before deployment.
- `pulumi up --yes` Deploys or updates the Pulumi stack on AWS without prompting for confirmation.


**Feeding Load Balancer Hostnames into Pulumi Config**
```bash
pulumi config set shopElbHost $(kubectl get svc shop-app-service -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
pulumi config set apiElbHost $(kubectl get svc api-app-service -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
pulumi config set dashboardElbHost $(kubectl get svc shop-dashboard-service -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
```
- `kubectl get svc`: Retrieves the specified Kubernetes Service.
- `-o jsonpath=...`: Extracts the AWS Load Balancer hostname from the Service output.
- `pulumi config set`: Saves the retrieved hostname as a Pulumi configuration value.
- Retrieves the AWS Load Balancer hostnames from Kubernetes Services and stores them in Pulumi configuration for later use.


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

