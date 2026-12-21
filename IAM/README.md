# IAM

# AWS Identity and Access Management (IAM)

## Introduction

AWS IAM is used to securely manage access to AWS resources.

It controls which AWS services and users can perform specific actions.

## Purpose in This Project

IAM provides execution permissions to Lambda functions.

Each Lambda function uses an execution role to access the AWS services required for its operation.

## IAM Roles

| Lambda Function | IAM Role |
|---|---|
| Customer-File-Validator | Customer-Validator-Role |
| Customer-Database-Processor | Customer-Processor-Role |
| Customer-GET | Customer-GET-Role |
| Customer-POST | Customer-POST-Role |
| Customer-PUT | Customer-PUT-Role |
| Customer-DELETE | Customer-DELETE-Role |
| Customer-Report-Generator | TODO: Verify actual role |

## Security Principles

- Least privilege access.
- Role-based permissions.
- Secure resource access.
- No hardcoded credentials.
- Controlled service-to-service communication.

## Result

IAM ensures that each Lambda function receives only the permissions required for its assigned task.
