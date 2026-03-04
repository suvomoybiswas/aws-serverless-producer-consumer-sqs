# Dead Letter Queue (DLQ)

## Purpose

Handles messages that fail processing repeatedly.

## Flow

1. Consumer fails.
2. SQS retries message.
3. After maxReceiveCount exceeded → moved to DLQ.

## Benefits

- Prevents infinite retry loops
- Enables debugging