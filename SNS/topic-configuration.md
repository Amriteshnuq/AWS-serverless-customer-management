
# SNS Topic Configuration

## Objective

Create an SNS topic for project notifications.

## Configuration

| Setting | Value |
|---|---|
| Topic Name | Customer-Notifications |
| Topic Type | Standard |
| Region | ap-south-1 |
| Encryption | Default |

## Implementation

1. Open Amazon SNS.
2. Navigate to Topics.
3. Click Create Topic.
4. Select Standard.
5. Enter the topic name.
6. Create the topic.
7. Copy the topic ARN.
8. Configure the appropriate Lambda permission.

## Verification

Verify that the SNS topic is available and the intended publisher has permission to publish messages.
