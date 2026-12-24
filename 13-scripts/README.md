# AWS Project Automation Scripts

## Overview

This directory contains scripts and SQL files used during the AWS Backup and Disaster Recovery project.

These scripts support database preparation, infrastructure setup and validation activities.

## Directory Structure

```text
13-scripts/
│
├── README.md
│
├── shell/
│   ├── ec2-setup.sh
│   └── other-shell-scripts.sh
│
└── sql/
    ├── database-sample-data.sql
    └── database-validation.sql
```

## Shell Scripts

Shell scripts contain commands used for EC2 configuration and other Linux-based operations.

## SQL Scripts

SQL scripts contain database creation, sample data insertion and validation queries.

## Execution Instructions

### Shell

```bash
chmod +x shell/ec2-setup.sh

./shell/ec2-setup.sh
```

### SQL

Connect to the appropriate MySQL database and execute the SQL script using a MySQL client.

Example:

```bash
mysql -h YOUR_RDS_ENDPOINT -u YOUR_DB_USER -p
```

## Security Considerations

- Never hardcode passwords.
- Never include AWS secret keys.
- Avoid committing private SSH keys.
- Use environment variables for sensitive information.
- Review scripts before execution.

## Important

Scripts should be tested before execution and updated to match the actual project environment.
