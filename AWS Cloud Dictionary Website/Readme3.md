# Serverless Cloud Dictionary

A serverless cloud dictionary application that lets users search cloud computing terms and instantly retrieve their definitions. The frontend is built with React and hosted on AWS Amplify, while the backend uses API Gateway, AWS Lambda, and DynamoDB.

## Live Demo

- **Frontend:** [Add your Amplify URL here](https://your-amplify-domain.amplifyapp.com)
- **Repository:** [GitHub Repository](https://github.com/your-username/serverless-cloud-dictionary)

## Problem Statement

Cloud terminology changes quickly, and learners often need fast, reliable definitions without searching through long documentation pages. This project provides a simple dictionary interface where users can search a term and receive a definition from a serverless backend.

The project also demonstrates a practical serverless architecture: a static React frontend, an HTTP API, a Lambda function, and a NoSQL database, all connected with least-privilege IAM permissions.

## Features

- Search for cloud terms by name.
- Retrieve definitions stored in DynamoDB.
- Display friendly error messages when a term is not found.
- Fully serverless backend with no server management.
- CORS-enabled API for frontend communication.
- CloudWatch logging for debugging and monitoring.
- Responsive React frontend hosted on AWS Amplify.

## Architecture

![Serverless Cloud Dictionary Architecture](screenshots/architecture.png)

*Figure 1: Serverless architecture showing Amplify, API Gateway, Lambda, and DynamoDB.*

### Request Flow

1. The user enters a cloud term in the React application.
2. The frontend sends a `GET` request to API Gateway.
3. API Gateway invokes the Lambda function.
4. Lambda extracts the term and queries the `CloudDefinitions` DynamoDB table.
5. DynamoDB returns the matching definition.
6. Lambda returns a JSON response.
7. The frontend displays the definition or a "not found" message.

## Tech Stack

| Service | Purpose |
|---|---|
| AWS Amplify | Hosts and deploys the React frontend |
| Amazon API Gateway | Exposes the REST API endpoint and handles CORS |
| AWS Lambda | Processes requests and queries DynamoDB |
| Amazon DynamoDB | Stores cloud terms and definitions |
| AWS IAM | Provides secure access between services |
| Amazon CloudWatch | Captures Lambda logs for debugging |
| React | Builds the frontend user interface |

## Project Structure

```text
serverless-cloud-dictionary/
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
├── lambda/
│   └── lambda_function.py
├── records/
│   ├── records-1.json
│   ├── records-2.json
│   ├── records-3.json
│   └── records-4.json
├── screenshots/
│   ├── architecture.png
│   ├── amplify-deployment.png
│   ├── dynamodb-table.png
│   ├── lambda-test.png
│   ├── cloudwatch-logs.png
│   ├── api-gateway-test.png
│   └── frontend-result.png
└── README.md
```

## DynamoDB Setup

Create a DynamoDB table with the following configuration:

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
  "definition": { "S": "AWS Key Management Service is a managed service for creating and controlling encryption keys." }
}
```

### Load Sample Data

Use the AWS CLI to load the sample records:

```bash
aws dynamodb batch-write-item --request-items file://records/records-1.json
aws dynamodb batch-write-item --request-items file://records/records-2.json
aws dynamodb batch-write-item --request-items file://records/records-3.json
aws dynamodb batch-write-item --request-items file://records/records-4.json
```



*Figure 2: DynamoDB table storing cloud terms and definitions.*

## Lambda Function

The Lambda function accepts a term from query parameters, path parameters, a JSON body, or a direct test event. It then retrieves the matching item from DynamoDB.

### Lambda Code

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
        return build_response(
            400,
            {
                "message": "Term parameter is required",
                "example": "/definition?term=AWS KMS",
            },
        )

    try:
        response = table.get_item(Key={"term": term})
        item = response.get("Item")

        if not item:
            return build_response(
                404,
                {"message": f'Term "{term}" not found'},
            )

        return build_response(
            200,
            {
                "term": item["term"],
                "definition": item["definition"],
            },
        )

    except Exception as error:
        print("Error:", str(error))
        return build_response(
            500,
            {"message": "Internal server error"},
        )
```

### Environment Variables

Set the following environment variable in the Lambda configuration:

| Key | Value |
|---|---|
| `TABLE_NAME` | `CloudDefinitions` |

### Lambda Permissions

Attach an IAM policy that allows the function to read from the DynamoDB table:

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

### Test Event

Use this event in the Lambda console:

```json
{
  "queryStringParameters": {
    "term": "AWS KMS"
  }
}
```

Expected response:

```json
{
  "statusCode": 200,
  "body": "{\"term\": \"AWS KMS\", \"definition\": \"AWS Key Management Service is a managed service for creating and controlling encryption keys.\"}"
}
```



*Figure 3: Lambda test event returning a cloud definition from DynamoDB.*



*Figure 4: CloudWatch logs confirming the event and extracted term.*

## API Gateway

Create a REST API with a `GET` method that invokes the Lambda function.

### Endpoint

```http
GET /definition?term=AWS KMS
```

### Successful Response

```json
{
  "term": "AWS KMS",
  "definition": "AWS Key Management Service is a managed service for creating and controlling encryption keys."
}
```

### Error Responses

| Status Code | Meaning |
|---|---|
| 200 | Term found |
| 400 | Missing term parameter |
| 404 | Term not found |
| 500 | Internal server error |

### Enable CORS

Enable CORS for the resource so the Amplify-hosted frontend can call the API. For production, replace the wildcard origin with your actual Amplify domain.



*Figure 5: API Gateway endpoint returning a definition from Lambda.*

## Frontend Deployment With AWS Amplify

1. Push the React frontend to GitHub.
2. Open the AWS Amplify console.
3. Choose **Host a web app** and connect the repository.
4. Select the frontend branch.
5. Set the build command to `npm run build`.
6. Set the output directory to `build`.
7. Deploy the application.



*Figure 6: React frontend deployed and hosted on AWS Amplify.*

### Frontend API Configuration

Store the API endpoint in an environment variable:

```env
REACT_APP_API_URL=https://your-api-id.execute-api.your-region.amazonaws.com/prod
```

Example request:

```javascript
const response = await fetch(
  `${process.env.REACT_APP_API_URL}/definition?term=${encodeURIComponent(term)}`
);
const data = await response.json();
```



*Figure 7: React frontend displaying a definition retrieved through the serverless API.*

## Testing

| Test | Expected Result |
|---|---|
| Search for `AWS KMS` | Returns the definition |
| Search for a missing term | Returns a 404 message |
| Send an empty term | Returns a 400 validation message |
| Call the API from the frontend | Response is displayed without CORS errors |
| Check CloudWatch logs | Event and extracted term are visible |

## Challenges and Fixes

- **Query string parsing:** API Gateway sends query parameters under `queryStringParameters`, so the Lambda function checks multiple event sources before failing.
- **CORS errors:** The Lambda response includes CORS headers, and CORS is enabled on the API Gateway resource.
- **Missing terms:** The function returns a clear `404` response instead of crashing.
- **Debugging:** CloudWatch logs print the full event and extracted term, making test failures easier to diagnose.
- **Hardcoded table name:** The final version reads the table name from an environment variable.

## What I Learned

- How API Gateway passes query parameters to Lambda.
- How DynamoDB stores and retrieves items using a partition key.
- How IAM roles grant Lambda access to DynamoDB without hardcoded credentials.
- How CORS affects communication between a frontend and an API.
- How CloudWatch logs help debug serverless applications.
- How Amplify simplifies frontend deployment and hosting.

## Future Improvements

- Add an admin interface for creating and updating terms.
- Add a random-term feature for discovery.
- Add a list-all endpoint with pagination.
- Add API Gateway caching or CloudFront for faster repeated searches.
- Add automated tests for the Lambda function.
- Add CI/CD with GitHub Actions.
- Migrate infrastructure to AWS SAM or AWS CDK.
- Restrict CORS to the production Amplify domain.
- Add authentication with Amazon Cognito for admin routes.

## Screenshot Checklist

Before publishing, confirm that these screenshots are included in the `screenshots/` folder:

- `architecture.png`
- `amplify-deployment.png`
- `dynamodb-table.png`
- `lambda-test.png`
- `cloudwatch-logs.png`
- `api-gateway-test.png`
- `frontend-result.png`

Redact account IDs, access keys, email addresses, and any sensitive information before committing screenshots.

## Author

**Your Name**

- GitHub: [your-username](https://github.com/your-username)
- LinkedIn: [your-profile](https://linkedin.com/in/your-profile)
