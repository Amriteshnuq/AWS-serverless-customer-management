# EventBridge

# Amazon EventBridge

## Introduction

Amazon EventBridge is a serverless event bus service used to connect applications and AWS services.

It supports event-driven automation and scheduled execution.

## Purpose in This Project

EventBridge can trigger the Customer-Report-Generator Lambda automatically according to a configured schedule.

## Workflow

EventBridge Schedule
       |
       v
Customer-Report-Generator
       |
       v
DynamoDB CustomerRecords
       |
       v
Generate Report
       |
       v
Amazon S3
       |
       v
Amazon SNS Notification (if configured)

## Configuration

| Setting | Value |
|---|---|
| Region | ap-south-1 |
| Target | Customer-Report-Generator |
| Schedule | TODO: actual schedule |
| State | TODO: enabled or disabled |

## Benefits

- Automated report generation.
- No manual Lambda invocation required.
- Serverless scheduling.
- Integration with other AWS services.

## Result

EventBridge automates report generation based on the configured schedule.
