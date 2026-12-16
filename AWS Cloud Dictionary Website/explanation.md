☁️ Serverless Cloud Dictionary
A simple, serverless web app that explains cloud computing terms on demand.
React AWS Amplify AWS Lambda API Gateway DynamoDB License

📖 Overview
The Serverless Cloud Dictionary lets users search for cloud computing terms and instantly view their definitions. The frontend is a React application hosted on AWS Amplify, and the backend is a fully serverless stack built with API Gateway, AWS Lambda, and Amazon DynamoDB.
No servers to manage. No infrastructure to patch. Just a fast, scalable dictionary API.
✨ Features
🔍 Search cloud terms by name
📚 Retrieve definitions stored in DynamoDB
⚡ Fully serverless backend with automatic scaling
🌐 CORS-enabled API for frontend communication
🛡️ Least-privilege IAM permissions
📊 CloudWatch logging for debugging
📱 Responsive React frontend hosted on AWS Amplify
🧠 100 dictionary entries covering AWS services and general cloud concepts

🏗️ Architecture
flowchart LR     A[👤 User Browser] --> B[⚛️ React App<br/>AWS Amplify]     B -->|GET /get-definition?term=...| C[🌐 API Gateway]     C --> D[λ AWS Lambda<br/>Python]     D -->|GetItem| E[(🗄️ DynamoDB<br/>CloudDefinitions)]     E --> D     D -->|JSON Response| C     C --> B     B --> F[📇 Definition Card] 
🔄 Request Flow
The user enters a cloud term in the React search box.
The frontend sends a GET request to API Gateway.
API Gateway invokes the Lambda function.
Lambda extracts the term and queries the CloudDefinitions DynamoDB table.
DynamoDB returns the matching definition.
Lambda returns a JSON response with CORS headers.
The frontend displays the definition or a friendly "not found" message.

🛠️ Tech Stack



📁 Project Structure
AWS Cloud Dictionary Website/ ├── Public/ │   └── index.html ├── Records/ │   ├── records-1.json │   ├── records-2.json │   ├── records-3.json │   └── records-4.json ├── Screenshots/ ├── src/ │   ├── App.js │   ├── App.css │   ├── index.js │   └── index.css ├── package.json ├── package-lock.json ├── Readme.md └── Readme3.md 

🚀 Getting Started
Prerequisites
Node.js 18 or later
npm
An AWS account
AWS CLI configured
1. Clone the Repository
git clone https://github.com/RajendraMutyala/aws-practice.git cd "aws-practice/AWS Cloud Dictionary Website" 
2. Install Dependencies
npm install 
3. Run Locally
npm start 
The app opens at http://localhost:3000.
4. Build for Production
npm run build 

🗄️ DynamoDB Setup
Create a table with the following configuration:


Each item stores a term and its definition:
{   "term": { "S": "AWS KMS" },   "definition": {     "S": "AWS Key Management Service (KMS) allows you to create and control the encryption keys used to encrypt your data."   } } 
📥 Load Sample Data
aws dynamodb batch-write-item --request-items file://Records/records-1.json aws dynamodb batch-write-item --request-items file://Records/records-2.json aws dynamodb batch-write-item --request-items file://Records/records-3.json aws dynamodb batch-write-item --request-items file://Records/records-4.json 
Note: A few terms appear in more than one batch. Since the files use PutRequest, repeated terms simply overwrite the earlier item with the same key. The table ends up with roughly 97 unique terms.

λ Lambda Function
The Lambda function is written in Python and uses boto3 to query DynamoDB. It reads the table name from the TABLE_NAME environment variable.
import json import os import boto3  dynamodb = boto3.resource("dynamodb") table = dynamodb.Table(os.environ.get("TABLE_NAME", "CloudDefinitions"))  CORS_HEADERS = {     "Content-Type": "application/json",     "Access-Control-Allow-Origin": "*",     "Access-Control-Allow-Methods": "OPTIONS,GET,POST",     "Access-Control-Allow-Headers": "Content-Type", }  def build_response(status_code, body):     return {         "statusCode": status_code,         "headers": CORS_HEADERS,         "body": json.dumps(body),     }  def extract_term(event):     query_params = event.get("queryStringParameters") or {}     if query_params.get("term"):         return query_params["term"]      path_params = event.get("pathParameters") or {}     if path_params.get("term"):         return path_params["term"]      if event.get("body"):         try:             body = json.loads(event["body"])             if body.get("term"):                 return body["term"]         except json.JSONDecodeError:             pass      return event.get("term", "")  def lambda_handler(event, context):     print("Event received:", json.dumps(event))     term = extract_term(event).strip()     print("Term extracted:", term)      if not term:         return build_response(400, {             "message": "Term parameter is required",             "example": "/definition?term=AWS KMS",         })      try:         response = table.get_item(Key={"term": term})         item = response.get("Item")          if not item:             return build_response(404, {                 "message": f'Term "{term}" not found'             })          return build_response(200, {             "term": item["term"],             "definition": item["definition"],         })     except Exception as error:         print("Error:", str(error))         return build_response(500, {             "message": "Internal server error"         }) 
⚙️ Environment Variables


🔐 IAM Policy
{   "Version": "2012-10-17",   "Statement": [     {       "Effect": "Allow",       "Action": "dynamodb:GetItem",       "Resource": "arn:aws:dynamodb:YOUR_REGION:YOUR_ACCOUNT_ID:table/CloudDefinitions"     }   ] } 

🌐 API Reference
Get a Definition
GET /get-definition?term=AWS KMS 
✅ Successful Response
{   "term": "AWS KMS",   "definition": "AWS Key Management Service (KMS) allows you to create and control the encryption keys used to encrypt your data." } 
⚠️ Status Codes


Tip: The frontend calls /get-definition, while some documentation uses /definition. Make sure the route in API Gateway matches the URL used in App.js.
🌍 CORS
Enable CORS on the API Gateway resource so the Amplify-hosted frontend can call the API. The Lambda response also includes CORS headers. For production, replace the wildcard * origin with your actual Amplify domain.

☁️ Deploy the Frontend on AWS Amplify
Push the React frontend to GitHub.
Open the AWS Amplify console.
Choose Host a web app and connect the repository.
Select the branch to deploy.
Set the build command to npm run build.
Set the output directory to build.
Deploy the application.
🔧 Frontend API Configuration
Store the API endpoint in an environment variable:
REACT_APP_API_URL=https://your-api-id.execute-api.your-region.amazonaws.com/prod 
Example request in App.js:
const response = await axios.get(   `${process.env.REACT_APP_API_URL}/get-definition?term=${encodeURIComponent(term)}` ); 

🧪 Testing



🧩 Challenges and Fixes
Query string parsing: API Gateway sends query values under queryStringParameters, so the function checks multiple event sources.
CORS errors: Fixed by adding CORS headers in Lambda and enabling CORS on API Gateway.
Missing terms: Returned a clear 404 instead of crashing.
Debugging: CloudWatch logs print the full event and extracted term.
Hardcoded table name: Replaced with the TABLE_NAME environment variable.

📚 What I Learned
How API Gateway passes query parameters to Lambda
How DynamoDB stores and retrieves items using a partition key
How IAM roles grant access without hardcoded credentials
How CORS affects frontend-to-API communication
How CloudWatch logs help debug serverless applications
How Amplify simplifies frontend deployment and hosting

🚧 Future Improvements
[ ] Admin interface for creating and updating terms
[ ] Random-term feature for discovery
[ ] List-all endpoint with pagination
[ ] API Gateway caching or CloudFront
[ ] Automated tests for the Lambda function
[ ] CI/CD with GitHub Actions
[ ] Infrastructure as code with AWS SAM or AWS CDK
[ ] Restrict CORS to the production Amplify domain
[ ] Amazon Cognito authentication for admin routes

👤 Author
Rajendra Mutyala
GitHub: @RajendraMutyala

📄 License
This project is open source and available under the MIT License.

<p align="center">Built with ☁️ on AWS</p>
