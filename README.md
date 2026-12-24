# AWS Backup, Disaster Recovery and Business Continuity

## Project Overview

This project demonstrates the implementation of an AWS-based Backup and Disaster Recovery solution designed to protect critical infrastructure and business data against accidental deletion, server failures, database failures, and regional outages.

The solution uses AWS Backup to automate resource backups and replicate recovery points from the primary AWS Region (Mumbai) to a secondary Disaster Recovery Region (Singapore).

The project also demonstrates the restoration of EC2 and RDS resources in the secondary Region to validate disaster recovery capabilities.

## Problem Statement

Organizations depend on cloud infrastructure to run their business applications and store important data. Infrastructure failures, accidental data deletion, database corruption, and regional outages can cause data loss and business downtime.

A reliable backup and disaster recovery strategy is required to ensure data protection and business continuity.

## Project Objectives

- Implement automated daily backups using AWS Backup.
- Protect EC2 instances and Amazon RDS databases.
- Configure backup vaults in two AWS Regions.
- Implement cross-Region backup replication.
- Enable Amazon S3 versioning for file recovery.
- Configure IAM permissions for backup operations.
- Configure SNS notifications for backup events.
- Monitor backup operations.
- Perform disaster recovery testing by restoring resources in Singapore.

## AWS Architecture

**Primary Region:** Asia Pacific (Mumbai) – `ap-south-1`

**Disaster Recovery Region:** Asia Pacific (Singapore) – `ap-southeast-1`

![AWS Disaster Recovery Architecture](architecture/architecture-diagram.png)

### Architecture Workflow

1. An application server runs on Amazon EC2 in Mumbai.
2. Amazon EBS provides storage for the EC2 instance.
3. Amazon RDS MySQL stores customer information.
4. Amazon S3 stores important company files with versioning enabled.
5. AWS Backup performs scheduled backups of supported resources.
6. Recovery points are stored in the primary backup vault.
7. Backup copies are transferred to the Singapore backup vault.
8. SNS sends notifications about backup events.
9. CloudWatch helps monitor backup operations.
10. During a disaster, resources are restored in Singapore using the copied recovery points.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Network infrastructure |
| Amazon EC2 | Application server |
| Amazon EBS | Block storage |
| Amazon RDS | MySQL database |
| Amazon S3 | File storage and versioning |
| AWS Backup | Automated backup management |
| Backup Vault | Secure recovery point storage |
| AWS IAM | Access management |
| AWS KMS | Backup encryption |
| Amazon SNS | Backup notifications |
| Amazon CloudWatch | Monitoring |

## Infrastructure Configuration

| Component | Configuration |
|---|---|
| Primary Region | Mumbai |
| DR Region | Singapore |
| VPC CIDR | 10.0.0.0/16 |
| EC2 Instance | t3.micro |
| Database Engine | MySQL |
| Database Name | drdb |
| Backup Frequency | Daily |
| Primary Retention | 7 Days |
| Cross-Region Copy | Enabled |
| Secondary Retention | 30 Days |
| S3 Versioning | Enabled |

*Instance sizes and retention values are lab configurations and can be adjusted based on requirements.*

## Backup Strategy

The project follows a scheduled backup strategy.

- Daily backups of EC2 and RDS resources.
- Seven-day retention in the primary backup vault.
- Cross-Region backup copies to Singapore.
- Thirty-day retention for secondary backup copies.
- Encrypted backup storage.

## Disaster Recovery Process

The disaster recovery process follows these steps:

1. Identify the failed or unavailable resource.
2. Switch to the Singapore AWS Region.
3. Locate the required recovery point in the secondary backup vault.
4. Restore the EC2 instance or RDS database.
5. Configure the required recovery networking and security groups.
6. Verify the restored application and database.
7. Validate the recovered data.

## Implementation Documentation

Detailed implementation guides are available in the `docs/` directory.

| Documentation | Description |
|---|---|
| Project Overview | Project introduction and objectives |
| Prerequisites | AWS account and resource requirements |
| VPC Networking | VPC, subnets and routing |
| EC2 Configuration | Application server deployment |
| RDS Configuration | MySQL database setup |
| S3 Configuration | Bucket creation and versioning |
| IAM Configuration | AWS Backup service permissions |
| Backup Vaults | Mumbai and Singapore vault creation |
| Backup Plan | Daily schedule and cross-Region copies |
| Monitoring | SNS and CloudWatch |
| Disaster Recovery | Cross-Region restoration |
| Testing Results | Backup and recovery validation |

## Disaster Recovery Testing

The project validates the recovery process using actual AWS recovery points.

| Test | Expected Result |
|---|---|
| EC2 Backup | Recovery point created |
| RDS Backup | Recovery point created |
| Cross-Region Copy | Recovery point available in Singapore |
| EC2 Restore | New EC2 instance launched |
| EBS Data Recovery | Sample file recovered |
| RDS Restore | Database restored |
| Database Validation | Customer records verified |
| S3 Version Recovery | Previous object version recovered |

## Project Outcomes

- Implemented an AWS-based backup and recovery architecture.
- Automated backup scheduling using AWS Backup.
- Configured cross-Region backup replication.
- Demonstrated EC2 and RDS recovery in another Region.
- Implemented data versioning using Amazon S3.
- Improved understanding of cloud resilience and business continuity.

## Future Enhancements

- Implement Amazon EFS backup and recovery.
- Configure Route 53 failover routing.
- Automate recovery using AWS Lambda.
- Implement Infrastructure as Code using Terraform.
- Configure automated disaster recovery testing.
- Integrate centralized CloudTrail auditing.

## Author

**Amritesh Kumar**

Cloud Computing | AWS | Linux | Networking | Java

GitHub: [[Add your GitHub profile URL]((https://github.com/Amriteshnuq))]

## Disclaimer

This project is developed for educational and hands-on cloud engineering purposes. AWS services may incur charges. Always review AWS pricing and remove unused resources after completing the lab.
