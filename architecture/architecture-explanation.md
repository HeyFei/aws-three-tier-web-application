# Architecture Explanation

This project implements a highly available three-tier architecture on AWS, separating the system into presentation, application, and data layers.

## Frontend Layer

The React frontend is hosted on Amazon S3 and distributed globally using Amazon CloudFront. This design ensures low-latency content delivery and reduces load on the origin server.

## Application Layer

The backend PHP API runs on Amazon EC2 instances deployed in private application subnets. These instances are not directly accessible from the internet and are placed behind an Application Load Balancer.

The Application Load Balancer routes incoming API requests only to healthy instances distributed across multiple Availability Zones. An Auto Scaling Group manages backend capacity dynamically based on traffic demand.

## Data Layer

The database layer uses Amazon RDS for MySQL deployed in private database subnets with Multi-AZ enabled to ensure high availability and automatic failover.

Database credentials are securely managed using AWS Secrets Manager instead of being hardcoded in the application.

## Security & Operations

A Bastion Host is used for controlled administrative access to private EC2 instances.

A Builder EC2 instance was used during deployment to configure the backend environment and create a reusable Amazon Machine Image (AMI), ensuring consistent deployments across Auto Scaling instances.