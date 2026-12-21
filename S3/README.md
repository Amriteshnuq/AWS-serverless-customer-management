# S3

# Amazon Simple Storage Service (S3)

## Introduction

Amazon S3 is an object storage service used to store files and data.

In this project, S3 is used for customer CSV uploads and generated report storage.

## S3 Buckets

| Bucket | Purpose |
|---|---|
| smart-customer-files-unique | Customer CSV file uploads |
| customer-report-generator-unique | Generated report storage |

## Source Bucket Workflow

1. Upload a customer CSV file.
2. S3 detects the configured object-created event.
3. Customer-File-Validator Lambda is triggered.
4. Lambda validates the CSV file.
5. Valid customer records are sent to SQS.

## Report Bucket Workflow

1. Report Generator Lambda retrieves customer data.
2. A report is generated.
3. The report is uploaded to the report bucket.
4. SNS notification is published if configured.

## Benefits

- Scalable object storage.
- Integration with Lambda.
- Secure file storage.
- Automated event notifications.
- Storage for generated reports.

## Result

Amazon S3 provides storage for incoming customer files and generated reports.
