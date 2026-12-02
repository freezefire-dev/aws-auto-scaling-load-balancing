# AWS Auto Scaling & Load Balancing using EC2

## Project Overview
Built a highly available web application deployment setup using Amazon EC2 Auto Scaling and an Application Load Balancer (ALB).

The project demonstrates how AWS can distribute incoming web traffic across multiple EC2 instances and maintain application availability.

## AWS Services Used
- Amazon EC2
- EC2 Launch Templates
- EC2 Auto Scaling Groups
- Application Load Balancer (ALB)
- Target Groups
- Amazon VPC
- Security Groups
- Ubuntu Linux
- Apache Web Server

## Project Implementation

1. Created an EC2 Launch Template using Ubuntu Server 24.04 LTS.
2. Configured an instance type (`t3.micro`).
3. Configured a security group for SSH and HTTP access.
4. Used EC2 User Data to automatically install and start Apache.
5. Created an Auto Scaling Group with:
   - Desired capacity: 2
   - Minimum capacity: 1
   - Maximum capacity: 3
6. Configured an internet-facing Application Load Balancer.
7. Created and attached a Target Group.
8. Verified both EC2 instances were healthy.
9. Accessed the web application through the Load Balancer DNS endpoint.

## Key Learning Outcomes
- EC2 provisioning using Launch Templates.
- Auto Scaling Group configuration.
- Load balancing and traffic distribution.
- Target Group health checks.
- Linux web server deployment.
- AWS networking and security groups.

## Project Status
Main implementation and Load Balancer testing completed.

## Future Improvements
- Configure CPU-based dynamic scaling policies.
- Implement CloudWatch alarms.
- Test automatic instance replacement.
