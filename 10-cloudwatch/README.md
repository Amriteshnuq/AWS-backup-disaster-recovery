# Amazon CloudWatch – Monitoring and Alerting

## Overview

Amazon CloudWatch is an AWS monitoring and observability service.

It collects monitoring data and provides metrics, logs, dashboards and alarms.

## Objectives

- Monitor AWS resources.
- Review backup job activity.
- Create CloudWatch alarms.
- Monitor relevant AWS metrics.
- Configure notification integration.

## Implementation Steps

1. Open Amazon CloudWatch Console.
2. Navigate to Metrics.
3. Review relevant service metrics.
4. Navigate to Logs.
5. Inspect available service logs.
6. Create alarms where applicable.
7. Configure alarm thresholds.
8. Configure SNS notification integration.
9. Test alarm behaviour.

## Monitoring Areas

- EC2 instance monitoring.
- RDS monitoring.
- Backup job monitoring.
- AWS service operational events.
- Alarm status and notifications.

## Configuration Details for EC2

| Component | Details |
|---|---|
| Alarm Name | EC2-StatusCheckFailed_Instance |
| Metric | StatusCheckFailed_Instance |
| Threshold | StatusCheckFailed_Instance >= 1 for 1 |
| Evaluation Period | 5 minutes |
| SNS Topic | Default_CloudWatch_Alarms_Topic |

## Configuration Details for RDS

| Component | Details |
|---|---|
| Alarm Name | Rds-CPUUtilization-alarm |
| Metric | CPUUtilization |
| Threshold | CPUUtilization >= 80 for 1 |
| Evaluation Period | Add actual period |
| SNS Topic | 1 minute |


## Outcome

CloudWatch supports operational visibility and helps administrators identify issues affecting AWS infrastructure and recovery operations.
