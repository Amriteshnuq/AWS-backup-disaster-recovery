# AWS Backup, Disaster Recovery and Business Continuity

## 1. Project Overview

### Project Title
**AWS Backup, Disaster Recovery and Business Continuity**

### Project Description

This project demonstrates how an organization can protect its critical AWS infrastructure and business data using automated backups and cross-Region disaster recovery.

The solution uses AWS Backup to automatically create daily backups of EC2 and RDS resources in the primary AWS Region (Mumbai) and copy recovery points to a secondary AWS Region (Singapore).

In the event of accidental data deletion, server failure, database corruption, or regional disruption, the organization can restore its infrastructure and recover important business data from the secondary Region.

The project follows a simplified, beginner-friendly implementation using AWS Management Console.

### Project Objectives

- Implement automated daily backups.
- Protect EC2 instances and associated EBS volumes.
- Protect an Amazon RDS MySQL database.
- Configure cross-Region backup copies.
- Maintain separate backup vaults in Mumbai and Singapore.
- Configure backup retention policies.
- Implement backup job notifications using Amazon SNS.
- Monitor backup operations using AWS Backup and CloudWatch.
- Perform disaster recovery testing.
- Verify the integrity of restored resources and business data.

## 2. Business Problem

Organizations running applications on AWS may face several unexpected situations:

1. EC2 instance failure.
2. Accidental deletion of important files.
3. Database corruption.
4. Human errors during application maintenance.
5. Infrastructure failures.
6. Complete unavailability of an AWS Region.

Without a proper backup and disaster recovery strategy, these situations can result in data loss, application downtime, and business disruption.

### Proposed Solution

This project implements a backup and recovery solution using AWS Backup.

The primary infrastructure operates in Mumbai, while backup recovery points are copied to Singapore.

This allows the organization to recover supported AWS resources in another Region when the primary Region becomes unavailable.

## 3. Project Architecture and AWS Regions

### Primary Region

| Configuration | Value |
|---|---|
| Region | Mumbai |
| Region Code | ap-south-1 |
| Purpose | Production infrastructure |
| Backup Vault | DR-Primary-Backup-Vault |

### Disaster Recovery Region

| Configuration | Value |
|---|---|
| Region | Singapore |
| Region Code | ap-southeast-1 |
| Purpose | Disaster recovery |
| Backup Vault | DR-Secondary-Backup-Vault |

### Resources in the Primary Region

| AWS Service | Resource Name | Purpose |
|---|---|---|
| VPC | DR-Project-VPC | Network infrastructure |
| EC2 | DR-Application-Server-1 | Application server |
| EBS | EC2 root volume | Persistent server storage |
| RDS | dr-database | MySQL database |
| S3 | dr-project-files-unique | Business file storage |
| AWS Backup | DR-Primary-Backup-Vault | Primary backup storage |
| IAM | DR-Backup-Role | Backup permissions |
| SNS | DR-Backup-Notifications | Backup notifications |
| CloudWatch | AWS Backup metrics | Monitoring |

### Resources in the DR Region

| AWS Service | Resource Name | Purpose |
|---|---|---|
| AWS Backup | DR-Secondary-Backup-Vault | Secondary recovery points |
| VPC | DR recovery VPC | Recovery networking |
| EC2 | DR-Recovery-Server-1 | Restored application server |
| RDS | dr-recovered-database | Restored database |

**Important:** The Singapore environment is not a continuously running application environment. It stores secondary recovery points. Infrastructure is restored manually when disaster recovery is required.

## 4. Project Configuration

The following configuration values are used throughout the implementation.

| Configuration | Value |
|---|---|
| Primary Region | Mumbai |
| Primary Region Code | ap-south-1 |
| DR Region | Singapore |
| DR Region Code | ap-southeast-1 |
| VPC Name | DR-Project-VPC |
| VPC CIDR | 10.0.0.0/16 |
| EC2 Name | DR-Application-Server-1 |
| RDS Identifier | dr-database |
| Database Name | drdb |
| Primary Backup Vault | DR-Primary-Backup-Vault |
| Secondary Backup Vault | DR-Secondary-Backup-Vault |
| Backup Plan | DR-Daily-Backup-Plan |
| Backup Rule | DR-Daily-Backup-Rule |
| IAM Role | DR-Backup-Role |
| SNS Topic | DR-Backup-Notifications |
| S3 Bucket | dr-project-files-unique |

**Note:** S3 bucket names must be globally unique. Add a unique suffix to the actual bucket name.

## 5. Backup Strategy

The project follows a daily backup strategy.

| Setting | Configuration |
|---|---|
| Backup Frequency | Daily |
| Backup Start Time | 02:00 UTC |
| Primary Retention | 7 days |
| Copy Destination | Singapore |
| Secondary Retention | 30 days |
| Backup Type | Scheduled |
| Recovery Method | Backup and Restore |

02:00 UTC corresponds to 07:30 AM Indian Standard Time.

### Backup Workflow

1. AWS Backup executes the scheduled backup rule.
2. EC2 and RDS recovery points are created in Mumbai.
3. Recovery points are stored in the primary backup vault.
4. AWS Backup initiates cross-Region copy operations.
5. Copies are stored in the Singapore backup vault.
6. Primary and secondary retention policies manage recovery point expiration.

The backup schedule does not guarantee a specific recovery time. Actual recovery time depends on resource size, backup availability, infrastructure configuration, and restoration operations.

## 6. AWS Services Used

| AWS Service | Implementation Purpose |
|---|---|
| Amazon VPC | Creates isolated networking infrastructure |
| Amazon EC2 | Hosts the application server |
| Amazon EBS | Provides persistent block storage |
| Amazon RDS | Hosts the MySQL database |
| Amazon S3 | Stores important business files |
| AWS Backup | Automates backup operations |
| Backup Vault | Stores recovery points |
| IAM | Provides permissions to AWS Backup |
| AWS KMS | Encrypts backup data |
| Amazon SNS | Sends backup job notifications |
| Amazon CloudWatch | Monitors backup activities |

## 7. Implementation Details

### Part 1: Create VPC and Networking

**Objective:** Create the primary network infrastructure in Mumbai.

Configuration:

| Resource | Configuration |
|---|---|
| VPC | DR-Project-VPC |
| CIDR | 10.0.0.0/16 |
| Public Subnet | DR-Public-Subnet |
| Public CIDR | 10.0.1.0/24 |
| Private Subnet 1 | DR-Private-Subnet |
| Private CIDR | 10.0.2.0/24 |
| Private Subnet 2 | DR-Private-Subnet-2 |
| Private CIDR | 10.0.3.0/24 |
| Internet Gateway | DR-Internet-Gateway |
| Public Route Table | DR-Public-Route-Table |

Implementation:

1. Open the Amazon VPC Console.
2. Select Mumbai (ap-south-1).
3. Create a VPC with CIDR 10.0.0.0/16.
4. Create one public subnet.
5. Create two private subnets in different Availability Zones.
6. Create and attach an Internet Gateway.
7. Create a public route table.
8. Add the default route 0.0.0.0/0 pointing to the Internet Gateway.
9. Associate the public subnet with the public route table.

The private subnets do not require internet access for this basic database configuration. No NAT Gateway is required for this lab.

### Part 2: Configure Security Groups

Two security groups are created.

**EC2 Security Group: DR-EC2-SG**

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |

**RDS Security Group: DR-RDS-SG**

| Type | Port | Source |
|---|---|---|
| MySQL/Aurora | 3306 | DR-EC2-SG |

The RDS security group allows database connectivity only from the EC2 security group.

Port 3306 is not exposed to the public internet.

### Part 3: Launch EC2 Instance

**Objective:** Create an application server with persistent EBS storage.

Configuration:

| Setting | Value |
|---|---|
| Name | DR-Application-Server-1 |
| AMI | Amazon Linux 2023 |
| Instance Type | t3.micro |
| Key Pair | DR-Project-Key |
| VPC | DR-Project-VPC |
| Subnet | DR-Public-Subnet |
| Public IP | Enabled |
| Security Group | DR-EC2-SG |
| Root Volume | 8 GiB |
| Volume Type | gp3 |
| Encryption | Enabled |

Install Apache:

```bash
sudo dnf update -y
sudo dnf install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
```

Create a sample webpage:

```bash
echo "<h1>AWS Disaster Recovery Project</h1>" | sudo tee /var/www/html/index.html
```

Verify the webpage using the EC2 public IPv4 address.

Create a sample file to test EBS recovery:

```bash
sudo mkdir -p /data
echo "Important company backup data" | sudo tee /data/company.txt
```

This file will be used during disaster recovery verification.

### Part 4: Create RDS MySQL Database

**Objective:** Create a database containing sample customer information.

First, create a DB subnet group.

| Setting | Value |
|---|---|
| Name | DR-RDS-Subnet-Group |
| VPC | DR-Project-VPC |
| Subnets | Two private subnets |
| Availability Zones | Two different AZs |

Create the RDS instance.

| Setting | Value |
|---|---|
| Engine | MySQL |
| DB Identifier | dr-database |
| Master Username | admin |
| Instance Class | db.t3.micro, if eligible |
| Storage | 20 GiB |
| Encryption | Enabled |
| VPC | DR-Project-VPC |
| DB Subnet Group | DR-RDS-Subnet-Group |
| Public Access | No |
| Security Group | DR-RDS-SG |
| Database Name | drdb |
| Backup Retention | At least 1 day |

Use Single-AZ deployment to reduce lab expenses.

After the database becomes Available, connect from EC2.

Install the MySQL-compatible client:

```bash
sudo dnf install mariadb105 -y
```

Connect:

```bash
mysql -h YOUR-RDS-ENDPOINT -P 3306 -u admin -p
```

Create a sample customer table:

```sql
USE drdb;

CREATE TABLE customers (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);

INSERT INTO customers VALUES
(1, 'Rahul', 'rahul@example.com'),
(2, 'Amit', 'amit@example.com'),
(3, 'Priya', 'priya@example.com');

SELECT * FROM customers;
```

Verify that all three customer records are available.

### Part 5: Create S3 Bucket and Enable Versioning

**Objective:** Protect important business files against accidental overwrites and deletions.

Configuration:

| Setting | Value |
|---|---|
| Bucket Name | dr-project-files-unique |
| Region | ap-south-1 |
| Object Ownership | ACLs Disabled |
| Block Public Access | Enabled |
| Versioning | Enabled |
| Default Encryption | SSE-S3 |

Create a folder:

```text
company-documents/
```

Upload a file named:

```text
important.txt
```

Example contents:

```text
Company Name: ABC Technologies
Important File: Disaster Recovery Test
Backup Status: Original Version
```

Upload another version of the same file with updated contents.

Verify both versions using the Show versions option in the S3 console.

**Important limitation:** S3 Versioning protects against accidental overwrites and deletions by retaining previous object versions. It does not independently provide cross-Region disaster recovery. For regional protection, configure S3 Cross-Region Replication or AWS Backup for S3 as an additional extension.

### Part 6: Configure IAM Role

**Objective:** Allow AWS Backup to perform backup and restore operations.

Create an IAM role.

| Setting | Value |
|---|---|
| Trusted Entity | AWS Service |
| Service | AWS Backup |
| Role Name | DR-Backup-Role |

Attach the following AWS managed policies:

1. AWSBackupServiceRolePolicyForBackup
2. AWSBackupServiceRolePolicyForRestores

These policies provide the permissions needed for supported backup and restore operations.

Verify that the role has AWS Backup as its trusted service.

### Part 7: Create Backup Vaults

A backup vault is a logical storage location used by AWS Backup to organize and protect recovery points.

**Primary Backup Vault**

| Setting | Value |
|---|---|
| Region | Mumbai |
| Vault Name | DR-Primary-Backup-Vault |
| Encryption | Default AWS Backup key |

**Secondary Backup Vault**

| Setting | Value |
|---|---|
| Region | Singapore |
| Vault Name | DR-Secondary-Backup-Vault |
| Encryption | Default AWS Backup key |

Create the first vault in Mumbai and the second vault in Singapore.

Ensure the destination vault uses a compatible encryption configuration and that required KMS permissions are available.

If cross-Region copying fails due to encryption permissions, configure suitable customer-managed KMS keys in both Regions and grant the required permissions.

Do not disable encryption to bypass an error.

### Part 8: Configure Automated Backup Plan

**Objective:** Automate daily backups and cross-Region copying.

#### 8.1 Add Resource Tags

Add the following tag to EC2:

| Key | Value |
|---|---|
| Backup | DR-Daily |

Add the same tag to RDS.

#### 8.2 Create Backup Plan

Open AWS Backup in Mumbai.

Select Backup plans and create a new plan.

| Setting | Value |
|---|---|
| Plan Name | DR-Daily-Backup-Plan |
| Rule Name | DR-Daily-Backup-Rule |
| Backup Vault | DR-Primary-Backup-Vault |
| Frequency | Daily |
| Start Time | 02:00 UTC |
| Completion Window | 8 hours, if available |
| Primary Retention | 7 days |

Do not configure cold storage for this beginner lab.

#### 8.3 Configure Cross-Region Copy

Edit the backup rule and configure the copy action.

| Setting | Value |
|---|---|
| Destination Region | Singapore |
| Destination Vault | DR-Secondary-Backup-Vault |
| Copy Retention | 30 days |

Save the configuration.

#### 8.4 Assign Resources

Create a resource assignment.

| Setting | Value |
|---|---|
| Assignment Name | DR-Backup-Resource-Assignment |
| IAM Role | DR-Backup-Role |
| Assignment Method | Assign Using Tags |
| Tag Key | Backup |
| Tag Value | DR-Daily |

Ensure the assignment includes the intended EC2 and RDS resources.

#### 8.5 Enable Supported Resource Types

Open AWS Backup Settings and check that the following resource types are enabled:

- EC2
- EBS
- RDS

The EC2 recovery point protects the associated EBS volumes.

S3 is managed separately in this basic implementation and is not included in the backup plan.

### Part 9: Configure SNS Notifications

**Objective:** Receive email notifications when backup operations succeed or fail.

Create an SNS topic.

| Setting | Value |
|---|---|
| Topic Type | Standard |
| Topic Name | DR-Backup-Notifications |
| Region | Mumbai |

Create an email subscription.

| Setting | Value |
|---|---|
| Protocol | Email |
| Endpoint | Your email address |

Confirm the subscription through the email received from Amazon SNS.

#### Configure AWS Backup Vault Notifications

1. Open AWS Backup in Mumbai.
2. Select Backup vaults.
3. Open DR-Primary-Backup-Vault.
4. Configure vault notifications.
5. Select the SNS topic.
6. Select relevant backup and copy job events.

Recommended events:

- BACKUP_JOB_COMPLETED
- BACKUP_JOB_FAILED
- COPY_JOB_COMPLETED
- COPY_JOB_FAILED

Save the configuration.

For Singapore, create a separate SNS topic and email subscription if notifications are also required from the secondary Region.

### Part 10: Monitor Backups Using CloudWatch

**Objective:** Monitor backup operations and identify failures.

Open CloudWatch in Mumbai.

Check available AWS Backup metrics.

Also monitor:

- AWS Backup → Backup jobs
- AWS Backup → Copy jobs
- AWS Backup → Protected resources
- AWS Backup → Backup vaults

Where a suitable backup failure metric is available, configure a CloudWatch alarm.

For this lab, AWS Backup job history and SNS notifications are the primary verification methods.

### Part 11: Perform Disaster Recovery Testing

**Objective:** Verify that resources can be recovered using secondary recovery points.

#### 11.1 Run an On-Demand EC2 Backup

Open AWS Backup in Mumbai.

Select Protected resources and choose the EC2 instance.

Create an on-demand backup.

| Setting | Value |
|---|---|
| Resource | DR-Application-Server-1 |
| Backup Vault | DR-Primary-Backup-Vault |
| IAM Role | DR-Backup-Role |
| Retention | 7 days |

Wait until the backup job shows Completed.

#### 11.2 Run an On-Demand RDS Backup

Repeat the operation for the RDS database.

| Setting | Value |
|---|---|
| Resource | dr-database |
| Backup Vault | DR-Primary-Backup-Vault |
| IAM Role | DR-Backup-Role |
| Retention | 7 days |

Wait until the backup job shows Completed.

#### 11.3 Verify Cross-Region Copy

Switch to Singapore (ap-southeast-1).

Open AWS Backup.

Navigate to:

Backup Vaults → DR-Secondary-Backup-Vault.

Check the recovery points.

Confirm that the EC2 and RDS recovery points have been copied successfully.

Do not start the restore operation until the required recovery points are available in Singapore.

#### 11.4 Prepare Singapore Recovery Infrastructure

Before restoring EC2 and RDS, create the necessary networking infrastructure in Singapore.

Create:

- DR recovery VPC.
- Public recovery subnet.
- Private recovery subnets.
- Internet Gateway.
- Route tables.
- Recovery EC2 security group.
- Recovery RDS security group.
- RDS DB subnet group.

The original Mumbai VPC, subnet and security group configurations are not automatically replicated by copying backup recovery points.

#### 11.5 Restore EC2 in Singapore

Open AWS Backup in Singapore.

Navigate to the secondary backup vault.

Select the EC2 recovery point and click Restore.

Configure:

| Setting | Value |
|---|---|
| Instance Type | t3.micro |
| VPC | DR recovery VPC |
| Subnet | Public recovery subnet |
| Security Group | Recovery EC2 security group |
| Instance Name | DR-Recovery-Server-1 |

Configure any required IAM instance profile and other restore settings.

Click Restore backup.

Wait until the restored EC2 instance is running and its status checks pass.

#### 11.6 Verify Restored EC2 Data

Connect to the restored instance.

Check Apache:

```bash
sudo systemctl status httpd
```

Check the webpage:

```bash
curl localhost
```

Check the EBS test file:

```bash
cat /data/company.txt
```

Expected output:

```text
Important company backup data
```

This confirms that the EC2 instance and associated EBS data have been recovered.

#### 11.7 Restore RDS in Singapore

Open AWS Backup in Singapore.

Navigate to the secondary backup vault.

Select the copied RDS recovery point and click Restore.

Configure:

| Setting | Value |
|---|---|
| DB Identifier | dr-recovered-database |
| DB Instance Class | Suitable small instance |
| VPC | DR recovery VPC |
| Public Access | No |
| DB Subnet Group | Singapore private DB subnet group |
| Security Group | Recovery RDS security group |

Click Restore backup.

Wait until the restored database becomes Available.

Connect from a suitable EC2 instance in Singapore.

Run:

```sql
USE drdb;

SELECT * FROM customers;
```

Expected customer records:

| ID | Name | Email |
|---|---|---|
| 1 | Rahul | rahul@example.com |
| 2 | Amit | amit@example.com |
| 3 | Priya | priya@example.com |

This confirms that the RDS database was successfully restored.

**Important:** Cross-Region backup copying does not automatically create a complete running application in Singapore. Application infrastructure and networking must be restored or configured separately.

### Part 12: Test S3 Recovery

**Objective:** Verify recovery of an older S3 object version.

1. Open the S3 console in Mumbai.
2. Open the project bucket.
3. Enable Show versions.
4. Locate important.txt.
5. Identify the older object version.
6. Select and download the older version.
7. Upload it again if you want to make it the current version.

Verify that the original contents are available.

This demonstrates recovery from accidental file overwrites using S3 Versioning.

## 8. Disaster Recovery Verification Checklist

Use this checklist to record actual implementation results.

| Test | Expected Result | Actual Status |
|---|---|---|
| EC2 Backup | Recovery point created | Update after testing |
| RDS Backup | Recovery point created | Update after testing |
| EBS Backup | Included in EC2 recovery point | Update after testing |
| Cross-Region Copy | Recovery points available in Singapore | Update after testing |
| SNS Subscription | Email subscription confirmed | Update after testing |
| Backup Notification | Email received | Update after testing |
| EC2 Restore | Instance restored successfully | Update after testing |
| EBS Data Verification | company.txt recovered | Update after testing |
| RDS Restore | Database becomes Available | Update after testing |
| Database Verification | Original customer records recovered | Update after testing |
| S3 Versioning | Older version available | Update after testing |

Only mark a test as successful after completing the actual verification.

## 9. Backup and Disaster Recovery Concepts

### RPO – Recovery Point Objective

RPO defines the maximum acceptable amount of data loss measured in time.

For this project, the scheduled backup frequency is daily.

Therefore, the backup schedule targets a recovery point approximately one day apart. Actual potential data loss depends on the most recent successful recovery point.

### RTO – Recovery Time Objective

RTO defines the maximum acceptable time required to restore business operations.

This project uses a manual backup-and-restore approach.

Actual recovery time depends on:

- Resource size.
- Backup availability.
- EC2 restoration.
- RDS restoration.
- Networking configuration.
- Application configuration.
- Connectivity testing.

No fixed RTO is guaranteed by this lab configuration.

### Backup vs Disaster Recovery

| Backup | Disaster Recovery |
|---|---|
| Creates copies of data | Restores business operations |
| Protects against data loss | Protects against infrastructure disruption |
| Stores recovery points | Uses recovery points to rebuild resources |
| Supports data restoration | Includes networking and application recovery |

## 10. Important Security Considerations

- Restrict SSH access to trusted IP addresses.
- Never expose the RDS MySQL port publicly.
- Keep RDS in private subnets.
- Enable encryption for EC2 EBS volumes.
- Enable encryption for RDS storage.
- Use appropriate KMS permissions.
- Keep S3 Block Public Access enabled.
- Enable S3 Versioning.
- Use IAM roles instead of hardcoded credentials.
- Protect backup vault access using IAM policies.
- Do not upload private keys, passwords or AWS credentials to GitHub.
- Consider backup vault immutability using Vault Lock as a future security enhancement.

## 11. Project Limitations

This project is designed as a beginner-friendly disaster recovery lab.

The following limitations should be understood:

1. Singapore is not a continuously running production environment.
2. EC2 and RDS restoration requires manual configuration.
3. VPC networking is not automatically copied by AWS Backup.
4. S3 Versioning alone does not provide cross-Region protection.
5. Application configuration may require additional recovery steps.
6. Backup and restore operations can incur AWS charges.
7. The actual RPO and RTO depend on operational conditions.

## 12. Future Enhancements

The project can be extended with:

- S3 Cross-Region Replication.
- AWS Backup for S3.
- AWS Backup Vault Lock.
- Customer-managed KMS keys.
- EFS backup and recovery.
- Automated restoration using AWS Lambda.
- EventBridge-based recovery workflows.
- CloudWatch dashboards and alarms.
- Infrastructure as Code using Terraform.
- Automated disaster recovery testing.
- Route 53 failover configuration.
- Application Load Balancer in the recovery Region.

## 13. Conclusion

This project demonstrates how AWS Backup can be used to protect critical cloud infrastructure through scheduled backups, backup vaults, retention policies and cross-Region recovery point copying.

The solution protects EC2 instances, associated EBS volumes and Amazon RDS databases in the Mumbai Region while maintaining secondary recovery points in Singapore.

It also demonstrates notification configuration using Amazon SNS, monitoring through CloudWatch, and practical disaster recovery testing by restoring EC2 and RDS resources in another Region.

The implementation provides practical experience with AWS infrastructure protection, data recovery, backup automation, IAM permissions, encryption, monitoring and business continuity.

**Key Learning Outcome:** Understanding how organizations can protect critical AWS workloads and recover business data when infrastructure failures or regional disruptions occur.
