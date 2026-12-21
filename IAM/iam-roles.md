
# IAM Execution Roles

## Introduction

IAM execution roles allow AWS Lambda functions to access other AWS services securely.

## Required Roles

### 1. Customer-Validator-Role

Permissions to evaluate:
- Read customer CSV files from S3.
- Send validated records to SQS.
- Write CloudWatch Logs.

CODE:
- {
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::smart-customer-files-unique/uploads/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:174683182145:Customer-Processing-Queue"
    }
  ]
}


### 2. Customer-Processor-Role

Permissions to evaluate:
- Receive messages from SQS.
- Delete processed messages.
- Write customer records to DynamoDB.
- Write CloudWatch Logs.
CODE:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:UpdateItem"
      ],
      "Resource": "arn:aws:dynamodb:ap-south-1:174683182145:table/CustomerRecords"
    },
    {
      "Effect": "Allow",
      "Action": [
        "sns:Publish"
      ],
      "Resource": "arn:aws:sqs:ap-south-1:174683182145:Customer-Processing-Queue"
    }
  ]
}


### 3. Customer-GET-Role

Permissions to evaluate:
- Read customer records from DynamoDB.
- Write CloudWatch Logs.
CODE:
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:Scan",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:ap-south-1:174683182145:table/CustomerRecords"
    }
  ]
}


### 4. Customer-POST-Role

Permissions to evaluate:
- Insert customer records into DynamoDB.
- Write CloudWatch Logs.
CODE:
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem"
      ],
      "Resource": "arn:aws:dynamodb:ap-south-1:174683182145:table/CustomerRecords"
    }
  ]
}


### 5. Customer-PUT-Role

Permissions to evaluate:
- Update customer records in DynamoDB.
- Write CloudWatch Logs.
CODE:
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:UpdateItem"
      ],
      "Resource": "arn:aws:dynamodb:ap-south-1:174683182145:table/CustomerRecords"
    }
  ]
}


### 6. Customer-DELETE-Role

Permissions to evaluate:
- Delete customer records from DynamoDB.
- Write CloudWatch Logs.
CODE:
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:DeleteItem"
      ],
      "Resource": "arn:aws:dynamodb:ap-south-1:174683182145:table/CustomerRecords"
    }
  ]
}


### 7. Customer-Report-Generator Role

Permissions to evaluate:
- Read customer information from DynamoDB.
- Upload generated reports to S3.
- Publish SNS notifications if implemented.
- Write CloudWatch Logs.
CODE:
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:Scan",
        "dynamodb:DescribeTable"
      ],
      "Resource": "arn:aws:dynamodb:ap-south-1:174683182145:table/CustomerRecords"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::customer-report-generator-unique/*"
    }
  ]
}


## Verification

Open IAM, select Roles, and verify each Lambda function's attached execution role.

The role names and permissions should match the deployed AWS configuration.
