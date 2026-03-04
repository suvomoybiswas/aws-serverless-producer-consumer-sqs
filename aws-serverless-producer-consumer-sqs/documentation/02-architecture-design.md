# Architecture Design

## Producer Layer

Lambda function publishes messages to SQS.

## Messaging Layer

SQS buffers messages and ensures durability.

## Consumer Layer

Lambda triggered by SQS processes messages.

## Storage Layer

DynamoDB stores processed records.