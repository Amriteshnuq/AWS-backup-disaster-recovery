# Amazon SNS – Backup Notifications

## Overview

Amazon Simple Notification Service (SNS) is a messaging service that distributes notifications to subscribed endpoints.

In this project, SNS is used to demonstrate notifications related to backup and recovery activities.

## Objectives

- Create an SNS topic.
- Configure email subscriptions.
- Understand notification delivery.
- Integrate notifications with supported AWS events.

## Implementation Steps

1. Open Amazon SNS Console.
2. Create an SNS topic.
3. Select the appropriate topic type.
4. Create an email subscription.
5. Confirm the subscription through email.
6. Configure the relevant event notification integration.
7. Trigger or test a notification.
8. Verify notification delivery.

## Configuration Details

| Component | Details |
|---|---|
| Topic Name | DR-Backup-Notifications |
| Topic Type | Standard |
| Protocol | Email |
| Subscription Status | Confirmed |
| Event Source | AWS Backup |


## Outcome

SNS helps administrators receive notifications about relevant AWS backup and recovery events.
