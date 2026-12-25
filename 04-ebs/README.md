# Amazon EBS – Elastic Block Store

## Overview

Amazon EBS provides persistent block storage for EC2 instances.

EBS volumes can be protected using snapshots, allowing data to be restored when required.

## Objectives

- Understand EBS volumes.
- Create and attach EBS volumes.
- Understand EBS snapshots.
- Protect storage data.
- Restore volumes from snapshots or recovery points.

## Implementation Steps

1. Open EC2 Console.
2. Navigate to Elastic Block Store.
3. Create or inspect an EBS volume.
4. Attach the volume to an EC2 instance if required.
5. Create a snapshot.
6. Verify snapshot status.
7. Restore a volume from the snapshot when required.
8. Verify restored storage.

## Configuration Details

| Component | Details |
|---|---|
| Volume ID | vol-0443cafc61c3b3530 |
| Volume Type | gp3 |
| Size | 8 |
| Snapshot ID | snap-065e2f542f197b3c7 |
| Availability Zone | (Mumbai ap-south-1) |

## Outcome

EBS snapshots provide a mechanism to protect persistent block storage and support recovery after data loss or infrastructure failure.
