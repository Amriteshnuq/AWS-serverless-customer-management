
# S3 Bucket Configuration

## Bucket 1: Source Bucket

| Setting | Value |
|---|---|
| Bucket Name | smart-customer-files-unique |
| Region | ap-south-1 |
| Purpose | Customer CSV uploads |
| Public Access | Blocked Enable |
| Encryption | Enable |
| Versioning | Enable |

## Bucket 2: Report Bucket

| Setting | Value |
|---|---|
| Bucket Name | TODO: Exact lowercase bucket name |
| Region | ap-south-1 |
| Purpose | Generated reports |
| Public Access | Blocked Enable |
| Encryption | Enable |
| Versioning | Enable |

## Source Bucket Event Notification

Configure an object-created notification to invoke Customer-File-Validator.

Verify the configured prefix and suffix filters.

Example object key:

uploads/customers.csv

## Implementation Steps

1. Open Amazon S3.
2. Select the source bucket.
3. Open Properties.
4. Navigate to Event Notifications.
5. Create the event notification.
6. Select the required object-created event.
7. Select the Lambda destination.
8. Save the configuration.

## Security

Keep Block Public Access enabled unless public access is specifically required.
