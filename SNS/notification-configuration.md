
# SNS Notification Configuration

## Objective

Configure email notifications for the customer management project.

## Implementation Steps

1. Open the SNS topic.
2. Select Create Subscription.
3. Choose Email as the protocol.
4. Enter the intended email address.
5. Create the subscription.
6. Open the confirmation email.
7. Confirm the subscription.

## Lambda Integration

Configure the report generator Lambda to publish a message to the SNS topic when the relevant workflow completes.

Environment variable:

SNS_TOPIC_ARN

arn:aws:sns:ap-south-1:174683182145:Customer-Notifications

## Example Notification

Subject: Customer Report Generated

Message:

Customer report generation has completed successfully.

Please check the configured S3 report bucket for the generated file.

## Verification

1. Invoke the report generator.
2. Check CloudWatch Logs.
3. Verify SNS publish success.
4. Check the subscribed email inbox.

Do not publish private email addresses or credentials in this repository.
