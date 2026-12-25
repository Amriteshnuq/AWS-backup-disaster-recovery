# AWS Key Management Service (KMS)

## Overview

AWS Key Management Service (KMS) allows users to create and manage cryptographic keys used to protect data.

In this project, KMS supports encryption for backup data and other AWS resources.

## Objectives

- Understand encryption at rest.
- Create or configure KMS keys.
- Configure key policies.
- Control access to encryption keys.
- Support encrypted backup operations.

## Implementation Steps

1. Open AWS KMS Console.
2. Navigate to Customer managed keys.
3. Create a key if required.
4. Configure key administrators.
5. Configure key users.
6. Review the key policy.
7. Associate the key with supported resources or backup vaults.
8. Verify encryption settings.

## Security Considerations

- Restrict key administration permissions.
- Grant access only to required AWS services.
- Avoid unnecessary key deletion.
- Review key policies regularly.

## Outcome

KMS helps protect backup and infrastructure data through encryption and controlled key access.
