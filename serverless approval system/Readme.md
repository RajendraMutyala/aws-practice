# Serverless Certification Approval System (AWS)

A serverless workflow that automates certification approval requests using AWS managed services. This project demonstrates secure, scalable, event-driven architecture design.

## Architecture Overview

- **Amazon DynamoDB** — Stores certification requests with unique request IDs.
- **AWS IAM** — Role with permissions for DynamoDB, Step Functions, and CloudWatch.
- **AWS Lambda** — Four Python functions handle request submission, manager notifications, approvals, and status checks.
- **AWS Step Functions** — Orchestrates the approval workflow with human approval steps.
- **Amazon API Gateway** — Exposes REST endpoints for external clients.
- **Amazon CloudWatch** — Provides logging and monitoring for debugging and visibility.

## Features

- Submit certification requests via API.
- Notify managers with approval tokens.
- Approve or reject requests securely.
- Track request status in real time.
- End-to-end logging and monitoring.

## API Endpoints

| Method | Endpoint | Function |
|---|---|---|
| `POST` | `/request` | `SubmitRequestFunction` |
| `POST` | `/approval` | `HandleApprovalFunction` |
| `GET` | `/request/{requestId}` | `CheckStatusFunction` |

## Verification Workflow

1. **Submit a request** → DynamoDB entry created, Step Functions execution started.
2. **Manager notified** → Approval token logged in CloudWatch.
3. **Approve/Reject** → Decision recorded, workflow updated.
4. **Check status** → API returns current request state.

## Troubleshooting

| Issue | Fix |
|---|---|
| Task Timed Out | Ensure the State Machine is **Standard**, not Express (Express has a 5-minute limit). |
