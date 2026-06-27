# Lessons Learned

## Multi-Tier Architecture Design

This project demonstrated how separating frontend, backend, and database layers improves scalability, maintainability, and security in AWS-based systems.

## Network Segmentation

A key learning was the importance of isolating resources using public and private subnets:

- Public subnets for ALB and Bastion Host
- Private subnets for application and database layers

This significantly reduces the attack surface of the system.

## Auto Scaling Architecture

I gained practical understanding of how Auto Scaling integrates with:

- Launch Templates
- AMI-based deployment
- CloudWatch metrics and alarms
- Target Group health checks

This allows backend capacity to dynamically adjust based on real-time demand.

## Secure Credential Management

Using AWS Secrets Manager provided a secure and scalable approach to handling sensitive configuration data, eliminating the need for hardcoded credentials.

## Deployment Workflow Optimization

Creating a Builder EC2 instance and converting it into a reusable AMI helped me understand a practical image-based deployment workflow, ensuring consistency across Auto Scaling instances.