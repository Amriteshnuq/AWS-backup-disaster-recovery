# Amazon S3 – Object Storage and Data Protection

## Overview

Amazon Simple Storage Service (S3) is an object storage service used to store and retrieve data.

S3 provides features such as versioning and lifecycle management that help protect stored objects.

## Objectives

- Create S3 buckets.
- Configure bucket versioning.
- Protect stored objects.
- Understand backup and recovery.
- Configure secure bucket permissions.

## Implementation Steps

1. Open Amazon S3 Console.
2. Create the required S3 bucket.
3. Configure bucket versioning.
4. Review bucket permissions.
5. Configure encryption.
6. Upload sample objects.
7. Verify object versions.
8. Configure backup protection if applicable.
9. Test object recovery.

## Configuration Details

| Component | Details |
|---|---|
| Bucket Name | dr-project-files  |
| Region | Asia Pacific (Mumbai) ap-south-1 |
| Versioning | Enabled |
| Encryption | Server-side encryption with Amazon S3 managed keys (SSE-S3) |
| Backup | Versoning and Cross-Region-Replication |
- AWS Backup Plan: Created and configured successfully.
- Backup Vault: Created successfully.
- Backup Selection: Configured for the primary RDS database.
- Backup Job: Completed successfully.
- Recovery Point: Created and available in the backup vault.
- Cross-Region Backup: Recovery point copied to the Singapore (ap-southeast-1) region.
- Restore Test: RDS database successfully restored in Singapore. 

## Outcome

S3 Versioning and Cross-Region Replication capabilities help protect object data against accidental deletion and to improve data availability, support disaster recovery, and maintain a separate copy of important files in another AWS Region.
