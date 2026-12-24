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
```

## Recovery Testing Results

| Test | Status |
|---|---|
| Cross-Region backup copy | Update actual result |
| Singapore RDS restoration | Update actual result |
| Database connectivity | Update actual result |
| Customer record validation | Update actual result |
| EC2 restoration | Update actual result |

## RPO and RTO

**Recovery Point Objective (RPO):** The maximum acceptable amount of data loss measured in time.

**Recovery Time Objective (RTO):** The target time within which a system should be restored.

Actual RPO and RTO should be measured through recovery tests rather than assumed.

## Screenshots

Store evidence of cross-Region copies, restored resources, connection tests and database validation in `screenshots/`.

## Limitations

A cross-Region backup copy does not automatically recreate a complete running application. Networking, compute resources, security permissions and application configurations may require additional recovery steps.

## Conclusion

This project demonstrates how AWS backup and cross-Region restoration capabilities can support business continuity and disaster recovery.
