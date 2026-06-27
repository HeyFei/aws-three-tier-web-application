# AWS Three-Tier Web Application Architecture

Production-style AWS architecture demonstrating a scalable, highly available, and secure three-tier web application deployment.

---

## Architecture Overview

![Architecture Diagram](./architecture/architecture-diagram.png)

---

## Implementation Overview

This project was implemented using AWS managed services including VPC, EC2, ALB, Auto Scaling, and RDS.

The backend infrastructure was deployed in private subnets with controlled access via a Bastion Host and secure credential management using AWS Secrets Manager.

## Project Overview

This project demonstrates the design and deployment of a production-style three-tier web application architecture on AWS.

The application consists of:

* React Frontend hosted on Amazon S3
* Backend PHP REST APIs running on EC2
* Amazon RDS MySQL Database

The architecture was designed with a focus on:

* High Availability
* Security
* Scalability
* Operational Reliability

The solution follows a layered architecture approach by separating frontend, application, and database responsibilities into independent tiers.

---

## Key Features

- React frontend hosted on S3 and distributed via CloudFront
- Backend PHP APIs deployed on EC2 instances in private subnets
- Application Load Balancer for traffic routing
- Auto Scaling Group (min 2, max 4 instances)
- Amazon RDS MySQL with Multi-AZ deployment
- Secure credential management using AWS Secrets Manager
- Bastion Host for controlled SSH access
- CloudWatch monitoring for infrastructure visibility
- AMI-based deployment for consistent backend instances

---

## Architecture Topology

### Frontend Layer

The React frontend is hosted on Amazon S3 and distributed globally through CloudFront.

CloudFront provides caching and low-latency content delivery while keeping frontend deployment independent from backend infrastructure.

### Application Layer

Backend PHP APIs run on Amazon EC2 instances located within private application subnets.

Incoming requests are routed through an internet-facing Application Load Balancer.

Backend instances are managed by an Auto Scaling Group, allowing the environment to automatically adjust capacity based on workload demand.

Private EC2 instances use a NAT Gateway for outbound internet access while remaining inaccessible from the public internet.

### Database Layer

Amazon RDS MySQL is deployed inside private database subnets.

The architecture is designed to support Multi-AZ deployment for improved availability and automatic failover in a production environment.

For cost optimization and AWS Free Tier constraints, the current implementation uses a single RDS instance.

Database resources are isolated from direct public access.

### Administrative Access

A Bastion Host is deployed within a public subnet to provide controlled SSH access to private backend instances for maintenance and troubleshooting.

---

## Architecture Decisions

### Why Host React on S3?

React generates static assets that can be efficiently delivered through Amazon S3 and CloudFront.

Benefits:

* Simplified deployment
* Reduced operational overhead
* Lower infrastructure cost
* Global content delivery

### Why Place Backend Instances in Private Subnets?

Application servers should not be directly exposed to the internet.

Benefits:

* Reduced attack surface
* Improved security posture
* Controlled access through the Application Load Balancer

### Why Use AWS Secrets Manager?

Database credentials should not be stored directly in application code.

Benefits:

* Centralized secret management
* Improved security
* Easier credential lifecycle management

### Why Use Auto Scaling?

Application traffic can fluctuate over time.

Benefits:

* Elastic infrastructure capacity
* Improved availability
* Better resource utilization

---

## Security Considerations

The architecture incorporates multiple security controls:

* Backend EC2 instances deployed in private subnets
* Database deployed in isolated private database subnets
* Security Groups enforce least-privilege access
* Bastion Host used for administrative access
* Database credentials stored in AWS Secrets Manager
* Direct internet access to backend servers prohibited
* Direct internet access to databases prohibited
* Only CloudFront and Application Load Balancer exposed publicly

---

## Implementation Highlights

### AWS Secrets Manager Integration

Integrated AWS Secrets Manager with the PHP backend using the AWS SDK.

Database credentials are retrieved dynamically at runtime instead of being stored within application configuration files.

### AMI-Based Deployment Strategy

A dedicated Builder EC2 instance was used to prepare and validate the backend environment.

After configuration was completed, a reusable Amazon Machine Image (AMI) was created and integrated with the Launch Template used by the Auto Scaling Group.

Benefits:

* Consistent deployments
* Faster instance provisioning
* Reduced configuration drift
* Simplified operational management

### Auto Scaling Infrastructure

Configured an Auto Scaling Group with CloudWatch-based scaling policies.

Environment configuration:

* Minimum Capacity: 2 Instances
* Desired Capacity: 2 Instances
* Maximum Capacity: 4 Instances

Additional backend instances are launched automatically when demand increases.

### Monitoring & Observability

Amazon CloudWatch was implemented to monitor:

* EC2 CPU Utilization
* Auto Scaling Events
* Instance Health Status
* Infrastructure Performance Metrics

---

## Challenges & Solutions

### Challenge: Secure Database Credential Storage

Initially, database credentials were stored directly within application configuration files.

#### Solution

Integrated AWS Secrets Manager and modified the PHP application to retrieve credentials dynamically through the AWS SDK.

---

### Challenge: Maintaining Consistency Across Auto Scaled Instances

New EC2 instances launched by Auto Scaling required identical application configurations.

#### Solution

Created a reusable AMI and integrated it with the Launch Template used by the Auto Scaling Group.

This ensured consistent deployments across all instances.

---

### Challenge: Secure Administrative Access

Backend servers were intentionally isolated within private subnets.

#### Solution

Implemented a Bastion Host to provide controlled administrative access while maintaining network isolation.

---

## Deployment Validation

### Application Validation

* Frontend successfully delivered through CloudFront
* Backend APIs accessible through Application Load Balancer
* Database connectivity verified
* Secrets Manager integration verified

### Infrastructure Validation

* Multi-AZ deployment successfully implemented
* Security Group rules validated
* Target Group health checks confirmed healthy backend instances

### Scaling Validation

Load testing was performed against backend APIs to generate sustained traffic.

CloudWatch metrics showed increased CPU utilization, triggering Auto Scaling policies and launching additional EC2 instances automatically.

Scale-out events were verified through:

* CloudWatch Metrics
* Auto Scaling Activity History
* EC2 Instance Launch Events
* Target Group Health Checks

---

## Screenshots

### CloudFront

![CloudFront](./screenshots/cloudfront-1.png)

![CloudFront](./screenshots/cloudfront-2.png)

### VPC Architecture

![VPC](./screenshots/vpc.png)

### Application Load Balancer

![ALB](./screenshots/alb.png)

### Auto Scaling Group

![ASG](./screenshots/asg.png)

### EC2 Backend Instances

![EC2](./screenshots/ec2.png)

### RDS Multi-AZ Deployment

![RDS](./screenshots/rds.png)

### Secrets Manager Integration

![Secrets Manager](./screenshots/secrets-manager.png)

### Load Test Execution

![Load Test](./screenshots/load-test-execution.png)

### CloudWatch Metrics During Test

![CloudWatch CPU](./screenshots/cloudwatch-cpu-spike.png)

### Auto Scaling Validation

![Scale Out](./screenshots/asg-scale-out-event-1.png)

![Scale Out](./screenshots/asg-scale-out-event-2.png)

---

## Future Improvements

Potential future enhancements include:

* Infrastructure as Code using Terraform
* CI/CD pipeline using GitHub Actions
* Route 53 custom domain configuration
* Containerized deployment using Amazon ECS
* Kubernetes deployment using Amazon EKS

---

## Lessons Learned

This project provided hands-on experience designing and deploying a production-style AWS architecture.

Key areas of learning included:

* Three-tier application architecture design
* Network segmentation using public and private subnets
* CloudFront content delivery and caching
* Load balancing and traffic routing
* Auto Scaling and infrastructure elasticity
* Secure credential management with Secrets Manager
* Multi-AZ database deployment
* Monitoring and operational visibility
* AMI-based deployment workflows
* Secure administrative access through Bastion Hosts

The project reinforced the importance of balancing scalability, security, maintainability, and operational simplicity when designing cloud infrastructure.
