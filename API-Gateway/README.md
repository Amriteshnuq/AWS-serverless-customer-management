
# Amazon API Gateway

## Introduction

Amazon API Gateway is an AWS managed service used to create, publish, and manage APIs.

In this project, API Gateway acts as the entry point for customer management operations.

It receives HTTP requests and invokes the corresponding AWS Lambda functions.

## API Operations

| Method | Lambda Function | Purpose |
|---|---|---|
| POST | Customer-POST | Create customer |
| GET | Customer-GET | Retrieve customer |
| PUT | Customer-PUT | Update customer |
| DELETE | Customer-DELETE | Delete customer |

## Request Flow

Client
  |
  v
Amazon API Gateway
  |
  v
AWS Lambda
  |
  v
Amazon DynamoDB

## Configuration

- AWS Region: ap-south-1
- Deployment Stage: prod
- API Type: Verify deployed API type
- Integration: AWS Lambda

## Implementation Steps

1. Open Amazon API Gateway.
2. Select the customer management API.
3. Create the required resources and methods.
4. Integrate each method with its respective Lambda function.
5. Configure Lambda invocation permissions.
6. Deploy the API to the prod stage.
7. Copy the API Invoke URL.
8. Test all CRUD operations.

## Testing

Test the following operations:

- Create a customer using POST.
- Retrieve a customer using GET.
- Update customer information using PUT.
- Delete a customer using DELETE.

## Result

API Gateway provides a centralized HTTP interface for interacting with the customer database.
