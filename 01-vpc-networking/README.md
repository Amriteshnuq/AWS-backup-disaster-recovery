# AWS VPC Networking Configuration 
## Region (Mumbai  ap-south-1)

## Overview

Amazon Virtual Private Cloud (VPC) provides an isolated virtual network for deploying AWS resources securely.

In this project, VPC networking provides the foundation for the primary infrastructure and supports secure communication between AWS resources.

## Objectives

- Create an isolated AWS network.
- Configure public and private subnets.
- Configure Internet Gateway.
- Configure route tables and subnet associations.
- Control network traffic.

## Implementation Steps .

1. Open Amazon VPC Console.
2. Create a VPC.
3. Configure the IPv4 CIDR block.
4. Create public and private subnets.
5. Create and attach an Internet Gateway.
6. Configure route tables.
7. Associate subnets with appropriate route tables.
8. Verify network connectivity.

## Configuration Details

| Component | Configuration |
|---|---|
| VPC Name | DR-Project-VPC |
| VPC CIDR | 10.0.0.0/16 |
| Public Subnets | subnet-0373978c5fd7a4cea/PUBLIC-SUBNET-1A |
| Public Subnets | subnet-0bbdf3f6c989c3453/PUBLIC-SUBNET-1B |
| Private Subnets | subnet-03656d5c2d9dc81d8/PRIVATE-SUBNET-1A |
| Private Subnets | subnet-0d97a3e26cba8eaf7/ PRIVATE-SUBNET-1B |
| Internet Gateway | R-Internet-Gateway |
| Route Tables | PUBLIC-ROUTE-TABLE |


## Outcome

The VPC provides the network foundation for deploying and managing AWS infrastructure securely.

## Related Services

Amazon EC2, Amazon RDS, AWS Backup and AWS IAM.
