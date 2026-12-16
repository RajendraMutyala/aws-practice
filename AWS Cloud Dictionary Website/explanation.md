# ☁️ Serverless Cloud Dictionary

> A simple, serverless web app that explains cloud computing terms on demand.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![AWS Amplify](https://img.shields.io/badge/AWS-Amplify-FF9900?logo=awsamplify&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?logo=awslambda&logoColor=white)
![API Gateway](https://img.shields.io/badge/AWS-API%20Gateway-FF4F8B?logo=amazonapigateway&logoColor=white)
![DynamoDB](https://img.shields.io/badge/AWS-DynamoDB-4053D6?logo=amazondynamodb&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Overview

The **Serverless Cloud Dictionary** lets users search for cloud computing terms and instantly view their definitions. The frontend is a React application hosted on **AWS Amplify**, and the backend is a fully serverless stack built with **API Gateway**, **AWS Lambda**, and **Amazon DynamoDB**.

No servers to manage. No infrastructure to patch. Just a fast, scalable dictionary API.

### ✨ Features

- 🔍 Search cloud terms by name
- 📚 Retrieve definitions stored in DynamoDB
- ⚡ Fully serverless backend with automatic scaling
- 🌐 CORS-enabled API for frontend communication
- 🛡️ Least-privilege IAM permissions
- 📊 CloudWatch logging for debugging
- 📱 Responsive React frontend hosted on AWS Amplify
- 🧠 100 dictionary entries covering AWS services and general cloud concepts

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[👤 User Browser] --> B[⚛️ React App<br/>AWS Amplify]
    B -->|GET /get-definition?term=...| C[🌐 API Gateway]
    C --> D[λ AWS Lambda<br/>Python]
    D -->|GetItem| E[(🗄️ DynamoDB<br/>CloudDefinitions)]
    E --> D
    D -->|JSON Response| C
    C --> B
    B --> F[📇 Definition Card]
```

### 🔄 Request Flow

1. The user enters a cloud term in the React search box.
2. The frontend sends a `GET` request to API Gateway.
3. API Gateway invokes the Lambda function.
4. Lambda extracts the term and queries the `CloudDefinitions` DynamoDB table.
5. DynamoDB returns the matching definition.
6. Lambda returns a JSON response with CORS headers.
7. The frontend displays the definition or a friendly "not found" message.

---

## 🛠️ Tech Stack

| Layer | Service | Purpose |
|---|---|---|
| Frontend | React 19 + Axios | Search interface and definition cards |
| Hosting | AWS Amplify | Builds and hosts the React app |
| API | Amazon API Gateway | Exposes the REST endpoint and handles CORS |
| Compute | AWS Lambda (Python) | Extracts the term and queries DynamoDB |
| Database | Amazon DynamoDB | Stores terms and definitions |
| Security | AWS IAM | Grants least-privilege access |
| Monitoring | Amazon CloudWatch | Captures Lambda logs |

---

## 📁 Project Structure

```text
AWS Cloud Dictionary Website/
├── Public/
│   └── index.html
├── Records/
│   ├── records-1.json
│   ├── records-2.json
│   ├── records-3.json
│   └── records-4.json
├── Screenshots/
├── src/
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
├── package-lock.json
├── Readme.md
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18 or later
- npm
- An AWS account
- AWS CLI configured

### 1. Clone the Repository

```bash
git clone https://github.com/RajendraMutyala/aws-practice.git
cd "aws-practice/AWS Cloud Dictionary Website"
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Run Locally

```bash
npm start
```

The app opens at `http://localhost:3000`.

### 4. Build for Production

```bash
npm run build
```

---

## 🗄️ DynamoDB Setup

Create a table with the following configuration:

| Setting | Value |
|---|---|
| Table name | `CloudDefinitions` |
| Partition key | `term` |
| Key type | String |
| Capacity mode | On-demand |

Each item stores a term and its definition:

```json
{
  "term": { "S": "AWS KMS" },
  "definition": {
    "S": "AWS Key Management Service (KMS) allows you to create and control the encryption keys used to encrypt your data."
  }
}
```

### 📥 Load Sample Data

```bash
aws dynamodb batch-write-item --request-items file://Records/records-1.json
aws dynamodb batch-write-item --request-items file://Records/records-2.json
aws dynamodb batch-write-item --request-items file://Records/records-3.json
aws dynamodb batch-write-item --request-items file://Records/records-4.json
```

> **Note:** A few terms appear in more than one batch. Since the files use `PutRequest`, repeated terms simply overwrite the earlier item with the same key. The table ends up with roughly 97 unique terms.
<img width="1440" height="900" alt="Screenshot 2026-08-31 at 1 30 51 PM" src="https://github.com/user-attachments/assets/fdfdad04-36d6-49ce-b293-c17550f18a67" />

---

## λ Lambda Function

The Lambda function is written in Python and uses `boto3` to query DynamoDB. It reads the table name from the `TABLE_NAME` environment variable.

```python
import json
import os
import boto3

dynamodb = boto3.resource("dynamodb")
table = dynamodb.Table(os.environ.get("TABLE_NAME", "CloudDefinitions"))

CORS_HEADERS = {
    "Content-Type": "application/json",
    "Access-Control-Allow-Origin": "*",
    "Access-Control-Allow-Methods": "OPTIONS,GET,POST",
    "Access-Control-Allow-Headers": "Content-Type",
}

def build_response(status_code, body):
    return {
        "statusCode": status_code,
        "headers": CORS_HEADERS,
        "body": json.dumps(body),
    }

def extract_term(event):
    query_params = event.get("queryStringParameters") or {}
    if query_params.get("term"):
        return query_params["term"]

    path_params = event.get("pathParameters") or {}
    if path_params.get("term"):
        return path_params["term"]

    if event.get("body"):
        try:
            body = json.loads(event["body"])
            if body.get("term"):
                return body["term"]
        except json.JSONDecodeError:
            pass

    return event.get("term", "")

def lambda_handler(event, context):
    print("Event received:", json.dumps(event))
    term = extract_term(event).strip()
    print("Term extracted:", term)

    if not term:
        return build_response(400, {
            "message": "Term parameter is required",
            "example": "/definition?term=AWS KMS",
        })

    try:
        response = table.get_item(Key={"term": term})
        item = response.get("Item")

        if not item:
            return build_response(404, {
                "message": f'Term "{term}" not found'
            })

        return build_response(200, {
            "term": item["term"],
            "definition": item["definition"],
        })
    except Exception as error:
        print("Error:", str(error))
        return build_response(500, {
            "message": "Internal server error"
        })
```
<img width="1440" height="900" alt="Screenshot 2026-08-31 at 1 45 13 PM" src="https://github.com/user-attachments/assets/fc4beb9c-4991-4589-9f24-8757e85e1ebd" />

### ⚙️ Environment Variables

| Key | Value |
|---|---|
| `TABLE_NAME` | `CloudDefinitions` |

### 🔐 IAM Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "dynamodb:GetItem",
      "Resource": "arn:aws:dynamodb:YOUR_REGION:YOUR_ACCOUNT_ID:table/CloudDefinitions"
    }
  ]
}
```

---

## 🌐 API Reference

### Get a Definition

```http
GET /get-definition?term=AWS KMS
```

#### ✅ Successful Response

```json
{
  "term": "AWS KMS",
  "definition": "AWS Key Management Service (KMS) allows you to create and control the encryption keys used to encrypt your data."
}
```

#### ⚠️ Status Codes

| Code | Meaning |
|---|---|
| `200` | Term found |
| `400` | Missing term parameter |
| `404` | Term not found |
| `500` | Internal server error |

> **Tip:** The frontend calls `/get-definition`, while some documentation uses `/definition`. Make sure the route in API Gateway matches the URL used in `App.js`.

### 🌍 CORS

Enable CORS on the API Gateway resource so the Amplify-hosted frontend can call the API. The Lambda response also includes CORS headers. For production, replace the wildcard `*` origin with your actual Amplify domain.
<img width="1440" height="900" alt="Screenshot 2026-08-31 at 1 54 03 PM" src="https://github.com/user-attachments/assets/0c7d4b3c-0ccd-46ca-ad36-f6bad0cb68f4" />

---

## ☁️ Deploy the Frontend on AWS Amplify

1. Push the React frontend to GitHub.
2. Open the AWS Amplify console.
3. Choose **Host a web app** and connect the repository.
4. Select the branch to deploy.
5. Set the build command to `npm run build`.
6. Set the output directory to `build`.
7. Deploy the application.

### 🔧 Frontend API Configuration

Store the API endpoint in an environment variable:

```env
REACT_APP_API_URL=https://your-api-id.execute-api.your-region.amazonaws.com/prod
```

Example request in `App.js`:

```javascript
const response = await axios.get(
  `${process.env.REACT_APP_API_URL}/get-definition?term=${encodeURIComponent(term)}`
);
```

---

## 🧪 Testing

| Test | Expected Result |
|---|---|
| Search for `AWS KMS` | Definition is displayed |
| Search for a missing term | Friendly `404` message appears |
| Send an empty term | `400` validation message appears |
| Call the API from the frontend | Response displays without CORS errors |
| Check CloudWatch logs | Event and extracted term are visible |

---
<img width="1440" height="900" alt="Screenshot 2026-08-31 at 2 17 48 PM" src="https://github.com/user-attachments/assets/02a15cfe-9be3-4c4d-a9b4-66e8d985b967" />


## 🧩 Challenges and Fixes

- **Query string parsing:** API Gateway sends query values under `queryStringParameters`, so the function checks multiple event sources.
- **CORS errors:** Fixed by adding CORS headers in Lambda and enabling CORS on API Gateway.
- **Missing terms:** Returned a clear `404` instead of crashing.
- **Debugging:** CloudWatch logs print the full event and extracted term.
- **Hardcoded table name:** Replaced with the `TABLE_NAME` environment variable.

---

## 📚 What I Learned

- How API Gateway passes query parameters to Lambda
- How DynamoDB stores and retrieves items using a partition key
- How IAM roles grant access without hardcoded credentials
- How CORS affects frontend-to-API communication
- How CloudWatch logs help debug serverless applications
- How Amplify simplifies frontend deployment and hosting

---

## 🚧 Future Improvements

- [ ] Admin interface for creating and updating terms
- [ ] Random-term feature for discovery
- [ ] List-all endpoint with pagination
- [ ] API Gateway caching or CloudFront
- [ ] Automated tests for the Lambda function
- [ ] CI/CD with GitHub Actions
- [ ] Infrastructure as code with AWS SAM or AWS CDK
- [ ] Restrict CORS to the production Amplify domain
- [ ] Amazon Cognito authentication for admin routes

---

## 👤 Author

**Rajendra Mutyala**

- GitHub: [@RajendraMutyala](https://github.com/RajendraMutyala)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">Built with ☁️ on AWS</p>
