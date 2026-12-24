# Amazon RDS – Database Backup and Recovery
## Region (Mumbai  ap-south-1)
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

After creating database, connect to the RDS with your EC2 instance terminal and execute commands:

```sql
sudo dnf install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
echo "<h1>AWS Disaster Recovery Project</h1>" | sudo tee /var/www/html/index.html
sudo mkdir -p /data
echo "Important company backup data" | sudo tee /data/company.txt
sudo dnf install mariadb105 -y
mysql -h database ENDPOINT -P 3306 -u admin -p

OUTPUT
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 38
Server version: 8.4.13 Source distribution

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
 
SHOW DATABASES;
OUTPUT
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+

CREATE DATABASE drdb;
USE drdb;
CREATE TABLE customers (
    ->     id INT PRIMARY KEY,
    ->     name VARCHAR(100),
    ->     email VARCHAR(100)
    -> );
    
Insert Data
INSERT INTO customers VALUES
    -> (1, 'Rahul', 'rahul@example.com'),
    -> (2, 'Amit', 'amit@example.com'),
    -> (3, 'Priya', 'priya@example.com');

SHOW TABLES;

SELECT * FROM customers;

OUTPUT

MySQL [drdb]> SELECT * FROM customers;
+----+-------+-------------------+
| id | name  | email             |
+----+-------+-------------------+
|  1 | Rahul | rahul@example.com |
|  2 | Amit  | amit@example.com  |
|  3 | Priya | priya@example.com |
+----+-------+-------------------+

```

## Outcome

We are performing this verification on our primary database to cross-check the results. After restoring the RDS database, we need to verify whether the restored RDS instance contains all the original data.
