# Lambda/Customer-PUT

# Customer-PUT Lambda

## Purpose

Customer-PUT updates existing customer information in DynamoDB.

## Trigger

Amazon API Gateway PUT method.

## Workflow

1. Client sends a PUT request.
2. API Gateway invokes Lambda.
3. Lambda extracts the customer identifier.
4. Updated customer information is processed.
5. DynamoDB updates the record.
6. API Gateway returns the response.

## Configuration

| Setting | Value |
|---|---|
| Function | Customer-PUT |
| Database | CustomerRecords |
| HTTP Method | PUT |
| IAM Role | Customer-PUT-Role |
| Runtime | Python 3.15 |

## Example Update

```json
{
  "name": "Riya Sharma",
  "email": "riya.sharma@example.com",
  "city": "Mumbai"
}
```

## Result

Existing customer information is updated in DynamoDB.
