# Traffic Flow

## Frontend Delivery Flow

User requests are routed through Amazon CloudFront, which serves cached static assets of the React application.

If the requested content is not cached, CloudFront retrieves it from the S3 origin bucket.

The React application is then executed in the user's browser, enabling interaction with backend APIs.

---

## API Request Flow

API requests from the frontend are sent to the Application Load Balancer.

The ALB distributes traffic across healthy EC2 instances running in private application subnets.

Backend services process the request and interact with Amazon RDS for data persistence.

The response is returned through the ALB back to the frontend application.

---

## Backend Network Egress Flow

EC2 instances in private subnets access external resources (such as package updates or dependencies) through a NAT Gateway.

The NAT Gateway forwards traffic to the Internet Gateway while maintaining private subnet isolation.