
# Customer CSV Upload Process

## Objective

Upload customer information using CSV files and automatically process the uploaded data.

## CSV Format

```csv
customer_id,name,email,city
101,Rahul,rahul@example.com,Pune
102,Amit,amit@example.com,Ranchi
103,Priya,priya@example.com,Mumbai
104,Neha,neha@example.com,Delhi
```

## Upload Procedure

1. Open Amazon S3.
2. Open smart-customer-files-unique.
3. Navigate to the uploads folder if required.
4. Click Upload.
5. Select customers.csv.
6. Upload the file.

## Automated Processing

After upload:

1. S3 invokes Customer-File-Validator.
2. Lambda reads the CSV file.
3. CSV headers are validated.
4. Valid records are sent to SQS.
5. Customer-Database-Processor consumes the messages.
6. Records are inserted into DynamoDB.

## Verification

- Check the S3 object.
- Check validator Lambda logs.
- Check SQS messages.
- Check processor Lambda logs.
- Verify records in CustomerRecords.

## Expected Result

Valid CSV customer records are automatically processed and stored in DynamoDB.
