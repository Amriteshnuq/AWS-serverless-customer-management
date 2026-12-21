# SQS

# Amazon Simple Queue Service (SQS)

## Introduction

Amazon SQS is a fully managed message queuing service.

It allows different application components to communicate asynchronously.

## Purpose in This Project

SQS connects the CSV validation Lambda with the database processing Lambda.

## Processing Workflow

S3
 |
 v
Customer-File-Validator
 |
 v
Customer-Processing-Queue
 |
 v
Customer-Database-Processor
 |
 v
DynamoDB CustomerRecords

## Main Queue

Queue Name: Customer-Processing-Queue

## Dead Letter Queue

A Dead Letter Queue stores messages that cannot be processed successfully after the configured retry attempts.

## Benefits

- Asynchronous processing.
- Decoupling of application components.
- Message buffering.
- Retry handling.
- Improved fault isolation.

## Result

SQS provides reliable asynchronous communication between Lambda functions.
