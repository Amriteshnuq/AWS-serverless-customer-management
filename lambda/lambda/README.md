
# AWS Lambda Functions

## Introduction

AWS Lambda is a serverless compute service that executes code without requiring users to manage servers.

This project uses Lambda functions to implement customer management operations and automate backend processing.

## Lambda Functions

| Function | Responsibility |
|---|---|
| Customer-File-Validator | Validate customer CSV files |
| Customer-Database-Processor | Process SQS messages and save customer records |
| Customer-POST | Create customer |
| Customer-GET | Retrieve customer |
| Customer-PUT | Update customer |
| Customer-DELETE | Delete customer |
| Customer-Report-Generator | Generate customer reports |

## Function Triggers

| Lambda | Trigger |
|---|---|
| Customer-File-Validator | S3 event |
| Customer-Database-Processor | SQS event source mapping |
| Customer-POST | API Gateway |
| Customer-GET | API Gateway |
| Customer-PUT | API Gateway |
| Customer-DELETE | API Gateway |
| Customer-Report-Generator | Event-Bridge schedule |

## Environment Variables

Document the actual environment variable names used by each function.

Examples:

- TABLE_NAME
- arn:aws:sns:ap-south-1:174683182145:Customer-Notifications
Never publish secret values.

## Monitoring

Lambda executions are monitored using Amazon CloudWatch.

## Result

AWS Lambda provides the serverless execution environment for the project's backend operations.
