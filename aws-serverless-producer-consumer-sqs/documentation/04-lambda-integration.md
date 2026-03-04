# Lambda Integration

## Producer Lambda

- Sends JSON payload to SQS
- Uses boto3 send_message API

## Consumer Lambda

- Triggered automatically by SQS
- Processes message
- Stores data in DynamoDB