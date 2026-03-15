# High Availability Architecture: ALB + Auto Scaling

![AWS](https://img.shields.io/badge/AWS-Cloud-orange)
![EC2](https://img.shields.io/badge/EC2-Compute-blue)
![ALB](https://img.shields.io/badge/ALB-Load%20Balancer-green)
![AutoScaling](https://img.shields.io/badge/AutoScaling-ASG-yellow)

🚧 **Work in progress**

This project demonstrates how to build a **highly available architecture on AWS** using an **Application Load Balancer (ALB)** distributing traffic across **EC2 instances managed by an Auto Scaling Group (ASG)** deployed across multiple Availability Zones.

## Overview

The goal of this project is to practice designing cloud infrastructure that improves **availability, scalability, and fault tolerance** using core AWS services.

### Architecture Diagram

> See [diagrams/architecture.md](diagrams/architecture.md) for the full architecture diagram.

## Architecture Components

- **Application Load Balancer (ALB)** – distributes incoming traffic across EC2 instances
- **Auto Scaling Group (ASG)** – automatically manages the number of EC2 instances
- **EC2 instances** – host the application
- **Multi-AZ deployment** – increases reliability and resilience
- **Health checks** – ensure traffic is only routed to healthy instances

## AWS Services Used

- Amazon EC2  
- Application Load Balancer (ALB)  
- Auto Scaling Group (ASG)  
- Amazon VPC  
- Availability Zones  

## Current Status

This repository is currently being prepared as part of a cloud infrastructure portfolio project.

Next steps:
- Finalize infrastructure configuration
- Add architecture diagram
- Add screenshots of the deployment
- Document deployment steps

## Architecture Summary

User requests are routed through an **Application Load Balancer**, which distributes traffic across multiple **EC2 instances** managed by an **Auto Scaling Group** deployed in multiple Availability Zones.

This architecture improves:

- Availability
- Scalability
- Fault tolerance

## Key Cloud Concepts Demonstrated

- High Availability
- Load Balancing
- Horizontal Scaling
- Health Checks
- Multi-AZ Resilience