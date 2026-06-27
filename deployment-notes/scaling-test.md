# Scaling Test

## Objective

Validate that the Auto Scaling Group responds correctly to increased traffic load and scales backend capacity automatically.

## Test Method

A load testing tool was used to generate sustained API traffic against the Application Load Balancer.

During the test, the following metrics were monitored:

- EC2 CPU Utilization (CloudWatch)
- Auto Scaling Activity History
- Target Group Health Status

## Scaling Configuration

- Minimum Capacity: 2 instances
- Desired Capacity: 2 instances
- Maximum Capacity: 4 instances
- Scaling Trigger: CPU Utilization threshold (CloudWatch Alarm)

## Expected Behavior

When CPU utilization exceeds the configured threshold, Auto Scaling should:

1. Launch a new EC2 instance
2. Register it to the Target Group
3. Pass health checks
4. Begin serving traffic

## Result

The Auto Scaling Group successfully launched additional EC2 instances during peak load.

New instances were automatically registered with the Target Group and became active after passing health checks, confirming correct scaling behavior.