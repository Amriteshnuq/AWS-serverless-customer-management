
# SQS Queue Configuration

## Queue Details

| Setting | Value |
|---|---|
| Queue Name | Customer-Processing-Queue |
| Queue Type | Standard |
| Region | ap-south-1 |
| Consumer | Customer-Database-Processor |
| Visibility Timeout | 3 Minutes |
| Message Retention | 4 Days |
| Encryption | Amazon SQS key (SSE-SQS) |

## Implementation Steps

1. Open Amazon SQS.
2. Select Create Queue.
3. Choose the required queue type.
4. Enter Customer-Processing-Queue.
5. Configure visibility timeout.
6. Configure message retention.
7. Create the queue.
8. Copy the queue URL and ARN.
9. Configure the validator Lambda to send messages.
10. Configure the processor Lambda event source mapping.

## Testing

Upload a valid CSV file.

Verify that the validator sends messages and the processor consumes them.

## Result

SQS successfully provides asynchronous message processing when the configured integration is working.
