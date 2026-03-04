# Serverless Producer-Consumer Architecture Using SQS

## 📖 Project Summary

This project demonstrates how to integrate serverless applications using Amazon SQS as a messaging layer between producer and consumer Lambda functions.

The system ensures reliable asynchronous communication and includes Dead Letter Queue (DLQ) handling for failed message processing.

---

## 🏗 Architecture Diagram

![Architecture](architecture-diagram.png)

---

## 🧱 AWS Services Used

- Amazon SQS
- AWS Lambda
- Amazon DynamoDB
- IAM

---

## 🚀 Workflow Overview

1. Producer Lambda sends message to SQS queue.
2. SQS triggers Consumer Lambda.
3. Consumer processes message and stores result in DynamoDB.
4. Failed messages are retried.
5. After maximum retries, messages move to DLQ.

---

## 🔑 Key Design Features

- Asynchronous processing
- Loose coupling
- Automatic retries
- Failure isolation
- Horizontal scalability