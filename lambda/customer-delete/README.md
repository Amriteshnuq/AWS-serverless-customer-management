# Lambda/Customer-DELETE

# Customer-DELETE Lambda

## Purpose

Customer-DELETE removes customer records from DynamoDB.

## Trigger

Amazon API Gateway DELETE method.

## Workflow

1. Client sends a DELETE request.
2. API Gateway invokes Lambda.
3. Lambda extracts customer_id.
4. Lambda deletes the matching DynamoDB item.
5. A response is returned.

## Configuration

| Setting | Value |
|---|---|
| Function | Customer-DELETE |
| Database | CustomerRecords |
| HTTP Method | DELETE |
| IAM Role | Customer-DELETE-Role |
| Runtime | Python 3.15 |

## Error Handling

- Missing customer ID.
- Customer not found.
- DynamoDB permission errors.
- Invalid request.

## Result

The requested customer record is deleted from DynamoDB.
