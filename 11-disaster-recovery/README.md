# AWS Disaster Recovery Implementation

## Overview

Disaster Recovery (DR) is the process of restoring IT infrastructure, applications and data after unexpected failures.

This project demonstrates cross-Region recovery using AWS services.

The primary infrastructure is hosted in Mumbai, while Singapore is used as the disaster recovery destination.

## Objectives

- Protect primary Region infrastructure.
- Maintain backup copies in a secondary Region.
- Restore databases and supported resources.
- Validate restored data.
- Understand disaster recovery procedures.

## Disaster Recovery Architecture

| Component | Primary Region | DR Region |
|---|---|---|
| Region | Mumbai | Singapore |
| Region Code | ap-south-1 | ap-southeast-1 |
| RDS | Original database | Restored database |
| Backup | Source recovery points | Copied recovery points |
| EC2 | Primary instance | Restore if required |
| S3 | Replication of (Mumbai ap-south-1) is ctreated in (Singapore ap-southeast-1) |

## Recovery Workflow

1. Identify the failure or recovery requirement.
2. Locate the required backup recovery point.
3. Verify that the backup copy is available in Singapore.
4. Restore the required resource.
5. Configure networking and security.
6. Connect to the restored resource.
7. Validate database records or restored data.
8. Document the recovery result.

## RDS Recovery Validation

Example SQL commands:

```sql
SHOW DATABASES;

USE drdb;

SHOW TABLES;

SELECT * FROM customers;

OUTPUT IN SINGAPORE REGION :-

Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 17
Server version: 8.4.13 Source distribution

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| drdb               |
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
5 rows in set (0.003 sec)

MySQL [(none)]> USE drdb;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
MySQL [drdb]> SHOW TABLES;
+----------------+
| Tables_in_drdb |
+----------------+
| customers      |
+----------------+
1 row in set (0.001 sec)

MySQL [drdb]> SELECT * FROM customers;
+----+-------+-------------------+
| id | name  | email             |
+----+-------+-------------------+
|  1 | Rahul | rahul@example.com |
|  2 | Amit  | amit@example.com  |
|  3 | Priya | priya@example.com |
+----+-------+-------------------+
3 rows in set (0.004 sec)

WE ARE ABLE TO SEE OUR DATABASE IN SINGAPORE RESTORED RDS DATABASE

```

## Recovery Testing Results

| Test | Status |
|---|---|
| Cross-Region backup copy | Successful–EC2 and RDS recovery points copied Singapore(apsoutheast1). |
| Singapore RDS restoration | Successful-RDS database restored as recovered-database in Singapore. |
| Database connectivity | Successful – Connected to the restored MySQL database from the Singapore EC2 instance on port 3306. |
| Customer record validation | Successful – Verified the original customer records using SELECT * FROM customers;. |
| EC2 restoration | 	Successful – Restored EC2 instance as DR-Recovery-Server-1 in Singapore. |
| S3 | Cross-Region Replication from Mumbai (ap-south-1) to Singapore (ap-southeast-1) configured successfully. Verified that replicated objects are available in the destination S3 bucket. | Successful |

## RPO and RTO

**Recovery Point Objective (RPO):** The maximum acceptable amount of data loss measured in time.

**Recovery Time Objective (RTO):** The target time within which a system should be restored.

Actual RPO and RTO should be measured through recovery tests rather than assumed.


## Limitations

A cross-Region backup copy does not automatically recreate a complete running application. Networking, compute resources, security permissions and application configurations may require additional recovery steps.

## Conclusion

This project demonstrates how AWS backup and cross-Region restoration capabilities can support business continuity and disaster recovery.
