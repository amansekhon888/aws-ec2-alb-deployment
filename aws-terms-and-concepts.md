# AWS Terms and Concepts Guide

This file explains common AWS terms in a simple `why, what, how, and when` format so the deployment guide is easier to understand.

Use this together with [guide.md](./guide.md) when you want both theory and implementation.

---

## 1. What is AWS?

[Amazon Web Services](https://aws.amazon.com/what-is-aws/) is a cloud computing platform provided by Amazon.

### Why AWS is used

- it lets you rent infrastructure instead of buying physical servers
- it gives services for computing, storage, databases, networking, monitoring, and security
- it supports small projects as well as large production systems

### What AWS gives you

- virtual servers
- storage
- networking
- security controls
- deployment and automation tools

### How AWS works

You create cloud resources such as servers, storage buckets, and networking rules inside your AWS account. AWS manages the physical data centers, and you manage the cloud resources you create.

### When to use AWS

Use AWS when you want:

- faster deployment than traditional on-premise servers
- infrastructure that can scale
- managed services instead of maintaining everything manually
- hands-on cloud experience for real-world projects

---

## 2. What is Cloud Computing?

Cloud computing means using computing resources such as servers, storage, and databases over the internet instead of owning all hardware yourself.

Reference:
[What is cloud computing?](https://aws.amazon.com/what-is-cloud-computing/)

### Why it matters

- reduces upfront hardware cost
- makes scaling easier
- allows faster experimentation

### When it helps most

- student projects
- startup products
- production systems with changing traffic

---

## 3. AWS Global Basics

AWS organizes infrastructure in a few important layers.

### Region

A [Region](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html) is a physical geographic area such as `ap-south-1` or `us-east-1`.

Why it matters:

- affects latency
- affects pricing
- affects compliance and data location choices

When to choose carefully:

- when your users are mostly in one country or area
- when a service is only available in selected regions

### Availability Zone

An [Availability Zone](https://docs.aws.amazon.com/global-infrastructure/latest/regions/az-ids.html) is one or more isolated data centers inside a region.

Why it matters:

- improves fault tolerance
- helps distribute workloads across separate infrastructure

When to use multiple AZs:

- when uptime matters
- when you want a more production-like architecture

---

## 4. Core AWS Terms for This Project

## 4.1 EC2

[Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) stands for Elastic Compute Cloud.

### What it is

A virtual machine in AWS.

### Why it is used

- to run backend code
- to install custom software
- to have full control over the server

### How it works

You launch an instance, choose an operating system, configure networking and security, and then connect or deploy your application to it.

### When to use it

Use EC2 when:

- you need full control over the machine
- you want to manage Node.js, PM2, Nginx, or Docker yourself
- you want to learn real server administration

---

## 4.2 S3

[Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) stands for Simple Storage Service.

### What it is

An object storage service used to store files.

### Why it is used

- to store static frontend build files
- to host images, documents, and assets
- to provide durable storage

### How it works

You create a bucket, upload files into it, and control access using bucket policies, IAM, or CloudFront.

### When to use it

Use S3 when:

- your frontend becomes static files after build
- you need low-cost storage
- you want simple static website hosting or origin storage

---

## 4.3 CloudFront

[Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) is AWS's content delivery network.

### What it is

A service that caches and delivers content from edge locations closer to users.

### Why it is used

- to make frontend delivery faster
- to reduce load on the origin
- to support HTTPS and caching

### How it works

CloudFront sits in front of an origin such as S3 or an Application Load Balancer. Users hit CloudFront, and CloudFront fetches or caches the content.

### When to use it

Use CloudFront when:

- users are distributed across locations
- you want better frontend performance
- you want one entry point for frontend delivery

---

## 4.4 ALB

[Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) is part of Elastic Load Balancing.

### What it is

A load balancer that routes HTTP and HTTPS traffic to backend targets.

### Why it is used

- to spread traffic across multiple servers
- to avoid overloading one instance
- to improve availability

### How it works

The ALB listens for requests, checks routing rules, forwards traffic to a target group, and uses health checks to avoid unhealthy instances.

### When to use it

Use an ALB when:

- you have more than one backend instance
- you need path-based routing such as `/api`
- you want a more production-ready backend setup

---

## 4.5 Target Group

[Target groups](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html) are collections of backend resources registered behind a load balancer.

### Why they matter

- they define where traffic goes
- they let the ALB run health checks
- they separate listener rules from backend instances

### When they are useful

- when you have multiple EC2 instances
- when different routes should go to different services

---

## 4.6 IAM

[AWS Identity and Access Management](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) controls authentication and permissions in AWS.

### What it is

A service for managing users, roles, and policies.

### Why it is used

- to control who can access AWS resources
- to avoid sharing root account credentials
- to grant limited permissions to GitHub Actions or EC2

### How it works

You attach policies to users or roles, and AWS checks those permissions whenever an action is requested.

### When to use it

Always use IAM when working with AWS resources.

Best practice:

- avoid daily use of the root account
- prefer least-privilege access
- prefer roles over long-lived credentials where possible

---

## 4.7 VPC

[Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) stands for Virtual Private Cloud.

### What it is

A logically isolated network inside AWS.

### Why it is used

- to control networking boundaries
- to place servers in public or private subnets
- to manage secure communication between resources

### How it works

A VPC contains subnets, route tables, internet gateways, NAT gateways, and security rules.

### When to think about it carefully

- when designing secure deployments
- when deciding whether a backend should be public or private
- when using load balancers and multiple instances

---

## 4.8 Security Group

[Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) act like virtual firewalls for AWS resources.

### Why they matter

- they control inbound and outbound traffic
- they reduce unnecessary public exposure

### Typical use in this project

- ALB security group allows `80` and `443` from the internet
- EC2 security group allows backend traffic only from the ALB security group

### When to be careful

- never open every port unless absolutely necessary
- restrict SSH to trusted IPs only

---

## 4.9 Subnet

[Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) divide a VPC into smaller network ranges.

### Public subnet

A subnet where resources can have a route to the internet through an internet gateway.

### Private subnet

A subnet without direct public internet access.

### When to use which

- place the ALB in public subnets
- place private app or database resources in private subnets when possible

---

## 4.10 Internet Gateway

[Internet Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html) connects a VPC to the public internet.

### Why it matters

- public-facing services depend on it
- public subnets usually route internet traffic through it

---

## 4.11 Route Table

[Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) define where network traffic should go.

### Why it matters

- they decide whether traffic stays internal or goes to the internet
- they are required for public and private subnet design

---

## 4.12 SSM

[AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) helps manage infrastructure securely.

### What it is

A service for running commands, managing instances, storing parameters, and automating operations.

### Why it is used in deployment

- safer than opening SSH broadly
- useful for remote command execution from workflows
- centralizes operational tasks

### How it works here

GitHub Actions can call AWS CLI commands, and AWS Systems Manager can run deployment commands on EC2 instances through `send-command`.

### When to use it

Use SSM when:

- you want safer remote management
- you want automation without manual login to every server

---

## 4.13 Elastic Beanstalk

[AWS Elastic Beanstalk](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html) is a managed deployment service.

### What it is

A service that helps deploy applications without managing every infrastructure detail manually.

### Why it is used

- simpler than configuring EC2, ALB, and scaling yourself
- useful for learning application deployment before deep infrastructure work

### When to use it

Use Elastic Beanstalk when:

- you want faster setup
- infrastructure management is not your main learning goal

Avoid it when:

- you want fine-grained control over every AWS component

---

## 5. Common AWS Words You Will See Often

### Instance

An individual virtual server, usually referring to an EC2 machine.

### Bucket

A top-level container in S3 that stores objects.

### Object

A file stored in S3, along with metadata.

### Listener

A process on the load balancer that checks for incoming traffic on a port such as `80` or `443`.

### Health Check

A repeated test used by the load balancer to verify whether an application instance is responding properly.

### Policy

A JSON permission document used in IAM or S3 to allow or deny actions.

### Role

An AWS identity intended to be assumed by a user, service, or resource such as an EC2 instance.

### Secret

A sensitive value such as an API key or password, commonly stored in GitHub Actions secrets, AWS Secrets Manager, or Parameter Store.

Reference:
[AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)

---

## 6. Why This AWS Setup Makes Sense for Full-Stack Deployment

For the setup in [guide.md](./guide.md):

- S3 is good for the built React frontend
- CloudFront makes frontend delivery faster and cleaner
- EC2 runs the Express backend
- ALB distributes backend traffic
- IAM controls permissions
- SSM helps automate deployments more safely

This split is common because frontend and backend have different hosting needs.

---

## 7. How the Full Flow Works

1. developers push code to GitHub
2. GitHub Actions runs CI checks
3. frontend build files are uploaded to S3
4. CloudFront serves the updated frontend
5. backend code is deployed to EC2
6. ALB sends traffic only to healthy backend instances

This is the practical application of the AWS services described above.

---

## 8. When to Choose Simpler vs Harder AWS Setups

### Choose a simpler setup when

- you are just learning deployment
- you only need one backend server
- speed matters more than infrastructure depth

Examples:

- S3 only for static frontend
- EC2 only for simple backend
- Elastic Beanstalk for easier app deployment

### Choose a harder setup when

- you want high availability
- you want multiple backend servers
- you want to understand production-style infrastructure
- you want to practice real DevOps concepts

Examples:

- CloudFront + S3 for frontend
- ALB + multiple EC2 instances for backend
- SSM-driven deployment automation

---

## 9. Quick Comparison Table

| Term | What it does | Best used when |
| --- | --- | --- |
| EC2 | Runs servers | You need control over backend machines |
| S3 | Stores static files | You host frontend build output |
| CloudFront | Delivers cached content globally | You want faster frontend delivery |
| ALB | Distributes HTTP/HTTPS traffic | You have multiple backend targets |
| IAM | Manages permissions | You need secure AWS access |
| VPC | Provides network isolation | You design secure cloud networking |
| SSM | Manages instances remotely | You want safer automation than SSH |
| Elastic Beanstalk | Simplifies app deployment | You want managed deployment |

---

## 10. Viva and Interview Style Questions

1. What is the difference between S3 and EC2?
2. Why is CloudFront used in front of S3?
3. Why do we use an ALB instead of sending traffic directly to one EC2 instance?
4. What is the purpose of IAM in deployment?
5. Why are security groups important?
6. What is the difference between a region and an availability zone?
7. Why might Systems Manager be safer than SSH?
8. When would Elastic Beanstalk be a better choice than EC2 + ALB?

---

## 11. Final Revision Tip

If you are studying this topic:

- read this file first for theory
- read [guide.md](./guide.md) next for implementation
- review [CI-CD-Pipeline](https://github.com/amansekhon888/CI-CD-Pipeline) for CI/CD background

That order usually makes the full deployment flow much easier to understand.
