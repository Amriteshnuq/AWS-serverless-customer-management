
# SQS Dead Letter Queue

## Introduction

A Dead Letter Queue (DLQ) is used to isolate messages that repeatedly fail processing.

It helps administrators investigate failed messages without losing track of them.

## Purpose

- Handle processing failures.
- Support troubleshooting.
- Prevent repeated processing attempts from continuing indefinitely.
- Support controlled message recovery.

## Configuration

| Setting | Value |
|---|---|
| Main Queue | Customer-Processing-Queue |
| DLQ Name | Customer-Processing-DLQ |
| Maximum Receives | 3 |
| Redrive Policy | Default |
| Retention Period | 4 Days |

## Implementation

1. Create the DLQ.
2. Open the main SQS queue.
3. Configure the Dead Letter Queue redrive policy.
4. Select the DLQ.
5. Set the maximum receive count.
6. Save the configuration.

## Failure Handling

When a message fails repeatedly:

1. SQS makes it available for retry after the visibility timeout.
2. The configured receive count is evaluated.
3. Once the redrive threshold is reached, the message is moved to the DLQ.
4. Administrators investigate the failure.

## Result

The DLQ improves fault handling and makes failed message processing easier to troubleshoot.
