# AWS-Highly-Available-Scalable-Web-Infrastructure
Hands-on AWS project demonstrating scalable and highly available web infrastructure using EC2, VPC, Application Load Balancer, Auto Scaling, CloudWatch, SNS and Apache JMeter
# AWS Highly Available and Scalable Web Infrastructure

## Project Overview

This project demonstrates the design and implementation of a highly available and scalable web infrastructure on Amazon Web Services (AWS), using an Application Load Balancer and EC2 Auto Scaling.

The objective is to deploy a static website on EC2 instances and distribute incoming traffic across multiple instances.

## Technologies Used

- Amazon Web Services (AWS)
- Amazon VPC
- Amazon EC2
- Amazon Machine Image (AMI)
- Amazon EBS Snapshots
- Application Load Balancer (ALB)
- EC2 Auto Scaling Group
- Amazon CloudWatch
- Amazon SNS
- Apache Web Server
- Apache JMeter
- Linux / Amazon Linux 2023
- HTML

## Project Architecture

The infrastructure includes:
1. Custom Virtual Private Cloud.
2. Public and private subnets.
3. Internet Gateway and route tables.
4. EC2 instances hosting a static website.
5. AMI and EBS snapshots.
6. Application Load Balancer and Target Group.
7. Launch Template and Auto Scaling Group.
8. CloudWatch alarms and SNS notifications.
9. Apache JMeter load testing.

## Implementation Workflow

1. Create a custom VPC.
2. Configure public and private subnets.
3. Configure Internet Gateway and route tables.
4. Launch EC2 instances.
5. Install and configure Apache Web Server.
6. Deploy a static website.
7. Create an AMI.
8. Configure Target Group and Application Load Balancer.
9. Create Launch Template.
10. Configure Auto Scaling Group.
11. Configure CloudWatch alarms.
12. Configure SNS email notifications.
13. Perform load testing using Apache JMeter.

## Key Learning Outcomes

- AWS cloud infrastructure deployment.
- VPC networking and subnet configuration.
- Linux server administration.
- Load balancing and traffic distribution.
- Auto Scaling configuration.
- CloudWatch monitoring and SNS alerts.
- Cloud infrastructure scalability and availability.

## Project Documentation

Refer to the Documentation folder for the implementation guide and project presentation.

## Disclaimer

This project was developed for educational and practical cloud computing learning purposes. AWS resource configurations and costs depend on the deployment environment.

