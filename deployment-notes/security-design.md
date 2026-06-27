# Security Design

## Network Isolation

Backend EC2 instances are deployed in private application subnets and are not directly accessible from the internet.

The RDS database is deployed in private database subnets and only allows traffic from the backend application layer.

## Access Control

A Bastion Host provides controlled SSH access to private EC2 instances for deployment and troubleshooting purposes, avoiding direct exposure of backend servers.

## Credential Management

Database credentials are securely stored in AWS Secrets Manager and retrieved at runtime by the application. No sensitive information is hardcoded in the source code.

## Security Group Strategy

Security Groups are designed in a layered model:

- **ALB Security Group**: Allows public HTTP/HTTPS traffic
- **Backend Security Group**: Accepts traffic only from the ALB
- **Database Security Group**: Accepts traffic only from backend instances
- **Bastion Security Group**: Restricted administrative SSH access only