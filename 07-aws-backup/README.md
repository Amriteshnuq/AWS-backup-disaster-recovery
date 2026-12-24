# AWS Backup – Centralized Backup Management

## Overview

AWS Backup is a centralized service that automates and manages backups across supported AWS services.

It helps organizations implement consistent backup policies and manage recovery points.

## Objectives

- Create backup vaults.
- Configure backup plans.
- Assign resources for backup.
- Configure backup schedules and retention.
- Manage recovery points.
- Configure cross-Region backup copies.
- Restore protected resources.

## Implementation Steps

1. Open AWS Backup Console.
2. Create a backup vault.
3. Configure encryption.
4. Create a backup plan.
5. Configure backup frequency.
6. Configure backup retention.
7. Create a backup selection.
8. Assign supported resources.
9. Execute and monitor backup jobs.
10. Verify recovery points.
11. Configure cross-Region copies.
12. Test restoration.

## Configuration Details for primary region (Mumbai ap-south-1)

| Component | Details |
|---|---|
| Primary Region | ap-south-1 |
| DR Region | ap-southeast-1 |
| Backup Vault | DR-Primary-Backup-Vault  |
| Backup Plan | DR-Daily-Backup-Plan |
| Backup Frequency | Daily |
| Retention Period | 7 days |
| Copy Destination | Singapore |

## Configuration Details for secondary region (Singapore ap-southeast-1)

| Component | Details |
|---|---|
| Primary Region | ap-south-1 |
| DR Region | ap-southeast-1 |
| Backup Vault | DR-Secondary-Backup-Vault |
| Backup Plan | NA |
| Backup Frequency | Daily |
| Retention Period | 7 days |

In the secondary Region, we configure backup vaults and generate reports for the restore jobs of the services we want to recover.

## Backup Strategy

The backup strategy is designed to protect critical infrastructure and data using scheduled backups, retention policies and cross-Region backup copies.

## Outcome

AWS Backup provides centralized backup management and supports recovery of protected AWS resources.
