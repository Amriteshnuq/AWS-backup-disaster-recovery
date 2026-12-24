# Amazon EC2 Configuration

## Overview

Amazon Elastic Compute Cloud (EC2) provides scalable virtual servers in AWS.

In this project, EC2 represents the compute infrastructure that can be protected through backup and recovery procedures.

## Objectives

- Launch an EC2 instance.
- Configure instance networking.
- Configure security groups.
- Connect to the instance using SSH.
- Understand EC2 backup and restoration.

## Implementation Steps

1. Open EC2 Console.
2. Launch an EC2 instance.
3. Select the required Amazon Machine Image.
4. Configure instance type.
5. Select the VPC and subnet.
6. Configure the security group.
7. Select or create a key pair.
8. Launch and connect to the instance.
9. Perform backup and recovery operations where configured.

## Configuration Details

| Component | Details |
|---|---|
| Instance Name | EC2 |
| Instance ID | i-075a19589fdec0efc |
| Instance Type | t3.micro |
| Operating System | Linux/UNIX |
| VPC | vpc-0b35b05927ffee9a5 (DR-Project-VPC) |
| Security Group | sg-03efca2a2b445511c (DR-EC2-SG) |

## Screenshots

- EC2 instance details
- Security group
- Instance state
- Backup recovery point
- Restored instance (if completed)

## Outcome

EC2 provides the compute layer and demonstrates how virtual machine infrastructure can be recovered using AWS backup capabilities.
