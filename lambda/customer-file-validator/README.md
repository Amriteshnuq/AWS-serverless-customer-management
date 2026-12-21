# Lambda/Customer-File-Validator

# Customer-File-Validator Lambda

## Purpose

This Lambda function validates customer CSV files uploaded to the source S3 bucket.

## Trigger

Amazon S3 Object Created Event.

## Workflow

1. Customer uploads a CSV file.
2. S3 triggers the Lambda function.
3. Lambda reads the uploaded object.
4. CSV headers are validated.
5. Customer records are extracted.
6. Valid records are sent to SQS.

## Configuration

| Setting | Value |
|---|---|
| Function Name | Customer-File-Validator |
| Runtime | Python 3.15 |
| Source Bucket | smart-customer-files-unique |
| Queue | Customer-Processing-Queue |
| IAM Role | Customer-Validator-Role |
| Handler | Default |

## Expected CSV Headers

customer_id,name,email,city 

## Error Handling

The function should handle:

- Missing CSV headers.
- Invalid CSV structure.
- Missing required customer fields.
- S3 read errors.
- SQS permission errors.

## Result

The function validates uploaded customer data before asynchronous processing.
