# Lambda/Customer-GET

# Customer-GET Lambda

## Purpose

Customer-GET retrieves customer information from DynamoDB.

## Trigger

Amazon API Gateway GET method.

## Workflow

1. Client sends a GET request.
2. API Gateway invokes the Lambda function.
3. Lambda extracts the customer identifier.
4. Lambda retrieves the customer from DynamoDB.
5. Customer information is returned as JSON.

## Configuration

| Setting | Value |
|---|---|
| Function | Customer-GET |
| Database | CustomerRecords |
| HTTP Method | GET |
| IAM Role | Customer-GET-Role |
| Runtime | Python 3.15 |

## Expected Result

The API returns customer details when the requested record exists.

## Error Handling

The function should handle missing identifiers and customers that do not exist.
