# Amazon RDS – Database Backup and Recovery

## Overview

Amazon Relational Database Service (RDS) provides managed relational databases.

This project uses MySQL as the database engine and demonstrates database backup and cross-Region restoration.

## Objectives

- Configure an RDS MySQL database.
- Configure database networking.
- Protect database information.
- Create database backups.
- Copy backup recovery points to another Region.
- Restore the database in the Singapore Region.
- Validate restored database records.

## Implementation Steps

1. Open Amazon RDS Console.
2. Create or inspect the MySQL DB instance.
3. Configure database networking and security groups.
4. Configure database access.
5. Create sample database records.
6. Configure backup protection.
7. Create a recovery point.
8. Copy the backup to Singapore.
9. Restore the database in Singapore.
10. Connect to the restored database and validate records.

## Configuration Details

| Component | Details |
|---|---|
| Database Engine | MySQL |
| Primary Region | ap-south-1 |
| DR Region | ap-southeast-1 |
| DB Identifier | DB identifierdatabase-1 |
| Database Name | database-1 |
| DB Instance Class | db.t4g.micro |
| Endpoint | Database Endpoint |

## Database Validation

After restoration, connect to the restored RDS instance and execute:

```sql
SHOW DATABASES;

USE drdb;

SHOW TABLES;

SELECT * FROM customers;
```

## Outcome

This implementation demonstrates how database backups can support cross-Region database recovery and business continuity.
