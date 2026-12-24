# AWS Identity and Access Management (IAM)

## Overview

AWS IAM is used to manage access to AWS resources securely.

It controls who can access AWS services and what actions they can perform.

## Objectives

- Create IAM roles.
- Configure IAM policies.
- Apply least-privilege permissions.
- Allow AWS Backup to access required resources.
- Manage service permissions securely.

## Implementation Steps

1. Open IAM Console.
2. Review required IAM roles.
3. Create or configure the required service roles.
4. Attach appropriate IAM policies.
5. Configure trust relationships.
6. Verify service permissions.

## Configuration Details

| Component | Details |
|---|---|
| IAM Role | DR-Backup-Role-new |
| Attached Policies | AWSBackupServiceRolePolicyForBackup (Allows backup operations) , AWSBackupServiceRolePolicyForRestores (Allows restore operations) |
| Trusted Service | AWS service |
| Purpose | Backup and recovery permissions |


## Outcome

IAM provides controlled access to AWS services required for backup and disaster recovery.
