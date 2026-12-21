# SNS

# Amazon Simple Notification Service (SNS)

## Introduction

Amazon SNS is a fully managed messaging service used to send notifications.

In this project, SNS can notify users when report generation or other configured operations are completed.

## Purpose

- Send email notifications.
- Publish report-generation status.
- Notify administrators about application events.
- Integrate with Lambda functions.

## Notification Workflow

Customer-Report-Generator Lambda
          |
          v
       Amazon SNS
          |
          v
    Email Subscription
          |
          v
   Notification Received

## Configuration

| Setting | Value |
|---|---|
| AWS Region | ap-south-1 |
| Topic Name | Customer-Notifications |
| Publisher | Customer-Report-Generator |
| Protocol | Email |
| Subscription | Verify confirmation |

## Implementation Steps

1. Open Amazon SNS.
2. Select Topics.
3. Create a topic.
4. Create an email subscription.
5. Confirm the subscription from the received email.
6. Configure Lambda with permission to publish.
7. Test notification delivery.

## Result

SNS supports automated notifications in the serverless application.
