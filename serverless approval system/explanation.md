# ✅ Serverless Certification Approval System

> Submit a training request through an API, pause for a manager decision, and resume automatically — all without a server.

![AWS](https://img.shields.io/badge/AWS-Serverless-FF9900?logo=amazonaws&logoColor=white)
![API Gateway](https://img.shields.io/badge/Amazon-API_Gateway-FF4F8B?logo=amazonaws&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?logo=awslambda&logoColor=white)
![Step Functions](https://img.shields.io/badge/AWS-Step_Functions-CD2264?logo=amazonaws&logoColor=white)
![DynamoDB](https://img.shields.io/badge/Amazon-DynamoDB-4053D6?logo=amazondynamodb&logoColor=white)
![CloudWatch](https://img.shields.io/badge/Amazon-CloudWatch-FF4F8B?logo=amazonaws&logoColor=white)

---

## 📖 Overview

Approving training or certification requests over email is messy. Requests get buried, nobody knows the current status, and there is no clean audit trail.

This project replaces that with a serverless approval workflow. An employee submits a request through **Amazon API Gateway**. A Lambda function generates a request ID and starts an **AWS Step Functions** execution. The state machine saves the request to **DynamoDB** with a `PENDING` status, then pauses and waits for a manager decision.

The manager approves or rejects through the approval endpoint using a Step Functions task token. The workflow resumes, updates the status to `APPROVED` or `REJECTED`, and finishes. The employee can check progress at any time with the status endpoint.

**No servers, no polling loops, and no lost approvals.**

---

## 🏗️ Architecture

```mermaid
flowchart TB
    U[👤 Employee] -->|POST /request| API[🌐 API Gateway]
    M[👔 Manager] -->|POST /approval| API
    U -->|GET /request/id| API
    API --> S[λ submit_request]
    API --> H[λ handle_approval]
    API --> C[λ check_status]
    S -->|StartExecution| SF[🔄 Step Functions]
    SF -->|PutItem PENDING| DB[(🗄️ DynamoDB)]
    SF -->|waitForTaskToken| N[λ notify_manager]
    N -->|Task Token| CW[📊 CloudWatch Logs]
    M -->|Copy token| CW
    H -->|SendTaskSuccess| SF
    SF -->|UpdateItem| DB
    C -->|GetItem| DB
```

### 🔄 The Full Journey

1. Employee calls `POST /request` with `name`, `course`, and `cost`.
2. `submit_request` validates the fields and generates a UUID.
3. It starts a Step Functions execution and returns the `requestId` and `executionArn`.
4. The `SaveRequest` state writes the item to DynamoDB with status `PENDING`.
5. The `WaitForApproval` state invokes `notify_manager` and waits for a task token callback.
6. `notify_manager` prints the request details and task token to CloudWatch Logs.
7. The manager copies the token and calls `POST /approval` with a decision.
8. `handle_approval` calls `SendTaskSuccess` with `APPROVED` or `REJECTED`.
9. The state machine's Choice state routes to `MarkApproved` or `MarkRejected`.
10. DynamoDB is updated, and the execution ends.
11. The employee calls `GET /request/{requestId}` to see the final status.

---

## 🛠️ Services Used

| Service | Role |
|---|---|
| Amazon API Gateway | Exposes the three REST endpoints |
| AWS Lambda | Runs four Python functions |
| AWS Step Functions | Orchestrates the approval workflow |
| Amazon DynamoDB | Stores requests and their status |
| AWS IAM | Grants scoped permissions to each service |
| Amazon CloudWatch | Holds logs and the approval task token |

---

## 📁 Project Structure

```text
serverless approval system/
├── codes/
│   ├── submit_request.py
│   ├── handle_approval.py
│   ├── notify_manager.py
│   ├── check_status.py
│   └── step-functions-definition.json
├── screenshots/
│   └── setup and workflow images
├── Readme.md
└── explanation.md
```

---

## 🌐 API Endpoints

| Method | Endpoint | Lambda | Purpose |
|---|---|---|---|
| `POST` | `/request` | `submit_request` | Create a request and start the workflow |
| `POST` | `/approval` | `handle_approval` | Approve or reject using a task token |
| `GET` | `/request/{requestId}` | `check_status` | Return the current request record |

### Submit a Request

```http
POST /request
Content-Type: application/json

{
  "name": "Jane Doe",
  "course": "AWS Solutions Architect",
  "cost": 150
}
```

Response:

```json
{
  "message": "Request submitted successfully",
  "requestId": "4b1c2e7a-8f3d-4a2b-9c6e-1d2f3a4b5c6d",
  "executionArn": "arn:aws:states:ap-south-1:123456789012:execution:..."
}
```

### Approve or Reject

```http
POST /approval
Content-Type: application/json

{
  "taskToken": "AAAAKgAAAAIAAAAAAAAAA...",
  "decision": "APPROVED"
}
```

`decision` must be exactly `APPROVED` or `REJECTED`.

### Check Status

```http
GET /request/4b1c2e7a-8f3d-4a2b-9c6e-1d2f3a4b5c6d
```

Response:

```json
{
  "requestId": "4b1c2e7a-8f3d-4a2b-9c6e-1d2f3a4b5c6d",
  "name": "Jane Doe",
  "course": "AWS Solutions Architect",
  "cost": 150.0,
  "status": "APPROVED",
  "requestDate": "2025-08-14T10:32:11.482913"
}
```

---

## λ Lambda Functions

### 1. `submit_request.py`

- Accepts the API body or a direct console event.
- Requires `name`, `course`, and `cost`.
- Returns `400` with the missing field name if validation fails.
- Generates a UUID for `requestId`.
- Reads `STATE_MACHINE_ARN` from the environment.
- Starts a Step Functions execution using the request ID as the execution name.
- Returns `requestId` and `executionArn`.
- Adds CORS headers to every response.

### 2. `notify_manager.py`

- Receives `taskToken`, `requestId`, `name`, `course`, and `cost` from the state machine.
- Prints a formatted approval block to CloudWatch.
- Returns `NotificationSent`.
- Does not send email or SMS; this is a manual demo step.
- The code includes a comment showing where an email approval link would go.

### 3. `handle_approval.py`

- Reads `taskToken` and `decision` from the request body.
- Validates that both are present.
- Allows only `APPROVED` or `REJECTED`.
- Calls `send_task_success` with `status` and `processedAt`.
- Returns `404` for an unknown token, `400` for an invalid token, and `410` for a timed-out task.

> A rejection is still sent as a successful task with `status: REJECTED`. The state machine decides the final result, not the Lambda error path.

### 4. `check_status.py`

- Reads `requestId` from the path parameters.
- Fetches the item from DynamoDB using `TABLE_NAME`.
- Returns `404` if the item does not exist.
- Converts DynamoDB `Decimal` values to floats so the response is valid JSON.
- Returns the full request record on success.

---

## 🔄 Step Functions Workflow

The state machine is defined in `step-functions-definition.json` and contains five states.

| State | Type | What It Does |
|---|---|---|
| `SaveRequest` | Task | Writes the request to DynamoDB with status `PENDING` |
| `WaitForApproval` | Task | Invokes `notify_manager` and waits for a task token |
| `ProcessApproval` | Choice | Routes on `APPROVED` or `REJECTED` |
| `MarkApproved` | Task | Updates status to `APPROVED` |
| `MarkRejected` | Task | Updates status to `REJECTED` |

### Key Detail: The Callback Pattern

```json
"WaitForApproval": {
  "Type": "Task",
  "Resource": "arn:aws:states:::lambda:invoke.waitForTaskToken",
  "Parameters": {
    "FunctionName": "${NotifyManagerFunctionName}",
    "Payload": {
      "requestId.$": "$.requestId",
      "name.$": "$.name",
      "course.$": "$.course",
      "cost.$": "$.cost",
      "taskToken.$": "$$.Task.Token"
    }
  },
  "Next": "ProcessApproval"
}
```

The `.waitForTaskToken` suffix tells Step Functions to pause. The execution stays alive until `SendTaskSuccess` is called with the matching token. This is what allows a human approval to take minutes or days without any server waiting.

### Placeholders to Replace

The definition uses substitution placeholders:

- `${DynamoDBTableName}`
- `${NotifyManagerFunctionName}`

Replace both with real values, or use a deployment tool that substitutes them.

---

## 🗄️ DynamoDB Design

| Attribute | Type | Description |
|---|---|---|
| `requestId` | String | Partition key, generated UUID |
| `name` | String | Employee name |
| `course` | String | Requested course or certification |
| `cost` | Number | Cost of the course |
| `status` | String | `PENDING`, `APPROVED`, or `REJECTED` |
| `requestDate` | String | ISO timestamp from submission |

Recommended table settings:

| Setting | Value |
|---|---|
| Table name | `CertificationRequests` |
| Partition key | `requestId` |
| Key type | String |
| Capacity mode | On-demand |

---

## ⚙️ Environment Variables

| Function | Variable | Purpose |
|---|---|---|
| `submit_request` | `STATE_MACHINE_ARN` | ARN of the approval state machine |
| `check_status` | `TABLE_NAME` | DynamoDB table name |
| `notify_manager` | None | Uses only the event payload |
| `handle_approval` | None | Uses only the request body |

If `STATE_MACHINE_ARN` is missing, `submit_request` raises a clear error instead of failing silently.

---

## 🔐 IAM Permissions

| Component | Required Actions |
|---|---|
| `submit_request` | `states:StartExecution` |
| `handle_approval` | `states:SendTaskSuccess` |
| `check_status` | `dynamodb:GetItem` |
| Step Functions | `dynamodb:PutItem`, `dynamodb:UpdateItem` |
| Step Functions | `lambda:InvokeFunction` on `notify_manager` |
| All Lambdas | `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents` |

> Give each function only its own permissions. The status checker should not be able to start executions, and the submit function should not be able to approve requests.

---

## 🚀 Setup Guide

### Prerequisites

- An AWS account
- Access to Lambda, DynamoDB, Step Functions, API Gateway, and IAM
- The five files from the `codes/` folder

### 1. Create the DynamoDB Table

Create a table named `CertificationRequests` with `requestId` as the string partition key. Use on-demand capacity for a demo.

### 2. Create the Four Lambda Functions

Create each function with the Python 3.x runtime and paste the matching file:

- `submit_request`
- `notify_manager`
- `handle_approval`
- `check_status`

Set `STATE_MACHINE_ARN` for `submit_request` and `TABLE_NAME` for `check_status`. Increase the timeout slightly above the default if needed.

### 3. Create the Step Functions State Machine

- Type: **Standard**, not Express
- Paste `step-functions-definition.json`
- Replace `${DynamoDBTableName}` and `${NotifyManagerFunctionName}`
- Attach a role that can write to DynamoDB and invoke `notify_manager`

> Standard workflows are required because Express workflows time out after five minutes, which would break a human approval step.
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/5c0bef6e-4bfa-4d5c-8c07-8fc99b039779" />

### 4. Create the API Gateway Routes

| Method | Resource | Lambda |
|---|---|---|
| `POST` | `/request` | `submit_request` |
| `POST` | `/approval` | `handle_approval` |
| `GET` | `/request/{requestId}` | `check_status` |

Enable CORS and deploy the stage. The functions already return CORS headers, but API Gateway must allow the `OPTIONS` method as well.
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/6518f4f7-7697-416b-a237-b716847dc8cc" />

### 5. Test the Workflow

1. Send a request to `POST /request`.
2. Copy the returned `requestId`.
3. Open the Step Functions execution and confirm it is waiting.
4. Open the `notify_manager` log stream and copy the `APPROVAL TOKEN`.
5. Call `POST /approval` with the token and `APPROVED`.
6. Confirm the execution completes.
7. Call `GET /request/{requestId}` and check the status.
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/51bfabc5-95bf-46a6-9d7c-5a98f7dd8d5c" />
---

## 🧪 Testing Checklist

| Test | Expected Result |
|---|---|
| Submit valid `name`, `course`, `cost` | `200` with `requestId` and `executionArn` |
| Submit without `cost` | `400` with `Missing field: cost` |
| Check DynamoDB after submission | Item with status `PENDING` |
| Check Step Functions | Execution waiting at `WaitForApproval` |
| Approve with a valid token | Status becomes `APPROVED` |
| Reject with a valid token | Status becomes `REJECTED` |
| Send an invalid decision | `400` validation error |
| Reuse an old token | `400` or `404` token error |
| Check an unknown request ID | `404` request not found |
---

## 🧩 Troubleshooting

- **Task timed out:** The state machine is Express. Change it to Standard.
- **`STATE_MACHINE_ARN` error:** Add the environment variable to `submit_request`.
- **`TABLE_NAME` error:** Add the environment variable to `check_status`.
- **Placeholder error in Step Functions:** Replace `${DynamoDBTableName}` and `${NotifyManagerFunctionName}`.
- **Approval returns invalid token:** Copy the full token from CloudWatch without truncation.
- **CORS error in the browser:** Enable `OPTIONS` on the API routes and redeploy the stage.
- **Status is stuck on PENDING:** The approval call never reached `SendTaskSuccess`, or the token expired.
- **JSON serialization error:** The status function already converts `Decimal` values to floats.
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/043e2f35-d126-4e0e-b839-4978a84f008a" />
---

## 🔒 Security Notes

- The approval token is printed to CloudWatch Logs, which is fine for a learning demo but unsafe for production. Anyone with log access can approve requests.
- There is no authentication on the API. Add Amazon Cognito or a Lambda authorizer before exposing it publicly.
- CORS is set to `*`. Restrict it to trusted origins in a real deployment.
- Task tokens are single-use and expire. Set a reasonable `TimeoutSeconds` on the approval state.
- Add validation that the approver is authorized for the requested cost.
- Enable DynamoDB point-in-time recovery for audit safety.

---

## 📚 What I Learned

- How API Gateway passes JSON bodies and path parameters to Lambda
- How Step Functions can write to DynamoDB without a Lambda function
- How the `.waitForTaskToken` callback pattern enables human approvals
- How `SendTaskSuccess` resumes a paused workflow
- How a Choice state routes on approval or rejection
- How to convert DynamoDB `Decimal` values for JSON responses
- Why Standard workflows are required for long-running tasks

---

## 🚧 Future Improvements

- [ ] Send approval emails through SES with one-click approve and reject links
- [ ] Add Cognito authentication for employees and managers
- [ ] Add an approval deadline that automatically rejects stale requests
- [ ] Support multi-level approval for expensive courses
- [ ] Store manager comments and decision timestamps
- [ ] Add a web dashboard for pending requests
- [ ] Add CloudWatch alarms for failed executions
- [ ] Replace placeholders with AWS SAM or CDK deployment
- [ ] Add unit tests for each Lambda function

---

## 👤 Author

**Rajendra Mutyala**

- GitHub: [@RajendraMutyala](https://github.com/RajendraMutyala)

---

<p align="center">Submit, pause, approve, done ☁️✅</p>
