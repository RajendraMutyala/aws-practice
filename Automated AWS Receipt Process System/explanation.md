# 🧾 Automated AWS Receipt Process System

> Upload a receipt. Get structured data in DynamoDB and an email alert — automatically.

![AWS](https://img.shields.io/badge/AWS-Serverless-FF9900?logo=amazonaws&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon-S3-569A31?logo=amazons3&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?logo=awslambda&logoColor=white)
![Amazon Textract](https://img.shields.io/badge/Amazon-Textract-FF9900?logo=amazonaws&logoColor=white)
![DynamoDB](https://img.shields.io/badge/Amazon-DynamoDB-4053D6?logo=amazondynamodb&logoColor=white)
![Amazon SES](https://img.shields.io/badge/Amazon-SES-DD344C?logo=amazonaws&logoColor=white)

---

## 📖 Overview

Managing receipts manually is slow, repetitive, and easy to get wrong. This project automates the entire process using AWS serverless services.

When a receipt image or PDF is uploaded to **Amazon S3**, an **AWS Lambda** function is triggered. Lambda sends the document to **Amazon Textract**, which extracts the vendor, date, total, and line items. The structured result is saved to **Amazon DynamoDB**, and an HTML summary is emailed through **Amazon SES**.

**No servers. No manual data entry. Just upload and go.**

### ✨ What It Does

- 📤 Detects new receipts uploaded to S3
- 🔍 Extracts text and expense fields with AI-powered OCR
- 🧠 Structures vendor, date, total, and line items
- 🗄️ Stores each receipt in DynamoDB with a unique ID
- 📧 Sends an HTML email notification through SES
- 📊 Logs every step to CloudWatch for debugging
- 🛡️ Uses IAM roles instead of hardcoded credentials
- ♻️ Keeps the receipt saved even if the email fails

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[📤 Receipt Upload<br/>Amazon S3] -->|Object Created Event| B[λ AWS Lambda<br/>Python]
    B -->|AnalyzeExpense| C[🔍 Amazon Textract]
    C -->|Extracted Fields| B
    B -->|PutItem| D[(🗄️ Amazon DynamoDB<br/>Receipts)]
    B -->|SendEmail| E[📧 Amazon SES]
    E --> F[📬 Recipient Inbox]
```

### 🔄 The Journey of a Receipt

1. A user uploads a receipt image or PDF to the S3 bucket.
2. S3 raises an event notification and invokes the Lambda function.
3. Lambda reads the bucket name and object key, then URL-decodes the key.
4. Lambda verifies the object exists using `head_object`.
5. Lambda calls Textract `AnalyzeExpense` on the S3 object.
6. Textract returns summary fields and line item groups.
7. Lambda builds a clean receipt record with a unique UUID.
8. The record is written to the DynamoDB `Receipts` table.
9. An HTML email is sent through SES.
10. Lambda returns a `200` response if everything succeeded.

---

## 🛠️ Services Used

| Layer | Service | Purpose |
|---|---|---|
| Storage | Amazon S3 | Stores uploaded receipt images and PDFs |
| Compute | AWS Lambda | Runs the workflow when a file arrives |
| Extraction | Amazon Textract | Reads receipt text and structure with OCR |
| Database | Amazon DynamoDB | Stores extracted receipt data |
| Notification | Amazon SES | Sends an email with receipt details |
| Security | AWS IAM | Grants secure access between services |
| Monitoring | Amazon CloudWatch | Captures logs and errors |

---

## 📁 Project Structure

```text
Automated AWS Receipt Process System/
├── Receipts/
│   └── sample receipt files
├── Screenshots/
│   └── setup and workflow images
├── Readme.md
└── lambda_function.py
```

---

## 🧠 What Gets Extracted

Each processed receipt produces a structured record:

| Field | Description |
|---|---|
| `receipt_id` | Unique UUID generated for each receipt |
| `date` | Receipt or invoice date |
| `vendor` | Business that issued the receipt |
| `total` | Final amount paid |
| `items` | List of item name, price, and quantity |
| `s3_path` | Original file location for auditing |
| `processed_timestamp` | When the system processed the file |

---

## λ Lambda Function

The function is organized into one main handler and three helpers, each with a single responsibility.

### 1. `lambda_handler`

- Reads the S3 bucket and object key from the event.
- URL-decodes the key with `urllib.parse.unquote_plus`.
- Verifies the object exists using `s3.head_object`.
- Calls the extract, store, and notify helpers in order.
- Returns `200` on success or `500` on failure.

### 2. `process_receipt_with_textract`

- Calls `textract.analyze_expense` with the S3 object location.
- Generates a UUID for the receipt.
- Starts with safe defaults: today's date, vendor `Unknown`, total `0.00`, and an empty item list.
- Reads summary fields for total, invoice date, and vendor name.
- Reads line item groups for item name, price, and quantity.
- Keeps only items that have a name.

### 3. `store_receipt_in_dynamodb`

- Builds a clean item with receipt ID, date, vendor, total, items, S3 path, and processed timestamp.
- Uses `put_item` to write to the `Receipts` table.
- Falls back to safe values for missing item fields.

### 4. `send_email_notification`

- Builds an HTML email with the receipt ID, vendor, date, total, and every line item.
- Sends it through SES using environment variables.
- If the email fails, it logs the error and continues — the receipt is already safely stored.

### 🔑 Key Code Snippet

```python
def lambda_handler(event, context):
    try:
        bucket = event['Records']['s3']['bucket']['name'][0]
        key = urllib.parse.unquote_plus(
            event['Records']['s3']['object']['key'][0]
        )

        s3.head_object(Bucket=bucket, Key=key)

        receipt_data = process_receipt_with_textract(bucket, key)
        store_receipt_in_dynamodb(receipt_data, bucket, key)
        send_email_notification(receipt_data)

        return {
            'statusCode': 200,
            'body': json.dumps('Receipt processed successfully!')
        }
    except Exception as e:
        print(f"Error processing receipt: {str(e)}")
        return {
            'statusCode': 500,
            'body': json.dumps(f'Error: {str(e)}')
        }
```

---

## ⚙️ Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `DYNAMODB_TABLE` | `Receipts` | Table that stores extracted data |
| `SES_SENDER_EMAIL` | `your-email@example.com` | Verified sender address |
| `SES_RECIPIENT_EMAIL` | `recipient@example.com` | Where alerts are sent |

---

## 🔐 IAM Permissions

The Lambda role needs these permissions:

| Service | Action |
|---|---|
| S3 | `s3:GetObject`, `s3:HeadObject` |
| Textract | `textract:AnalyzeExpense` |
| DynamoDB | `dynamodb:PutItem` |
| SES | `ses:SendEmail` |
| CloudWatch | `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents` |

> **Least privilege:** Scope the S3 and DynamoDB permissions to the specific bucket and table used by this project.

---

## 🚀 Setup Guide

### Prerequisites

- An AWS account
- AWS CLI configured
- A verified email address in Amazon SES

### 1. Create the S3 Bucket

Create a bucket for receipt uploads. Keep **Block Public Access** enabled — Lambda accesses the bucket through IAM, not public URLs.
<img width="1440" height="900" alt="Screenshot 2026-08-21 at 5 25 59 PM" src="https://github.com/user-attachments/assets/8982b56d-a191-44ea-b214-0e89a9223106" />


### 2. Create the DynamoDB Table

| Setting | Value |
|---|---|
| Table name | `Receipts` |
| Partition key | `receipt_id` |
| Key type | String |
| Capacity mode | On-demand |
<img width="1440" height="900" alt="Screenshot 2026-08-21 at 5 34 46 PM" src="https://github.com/user-attachments/assets/33526e60-06b0-4eb2-8d99-53d8fc847706" />


### 3. Verify Email Addresses in SES

Verify the sender address. If your account is in the SES sandbox, verify the recipient address too.
<img width="1440" height="900" alt="Screenshot 2026-08-21 at 5 43 04 PM" src="https://github.com/user-attachments/assets/dcbb19ba-be50-472b-9257-0c89eaff267b" />

### 4. Create the Lambda Function

- Runtime: Python 3.x
- Paste the code from `lambda_function.py`
- Set the three environment variables
- Attach the IAM role with the permissions above

### 5. Add the S3 Trigger

In the S3 bucket, add an event notification for **Object created** events and select the Lambda function as the destination.

### 6. Test the Workflow

Upload a clear receipt image or PDF and confirm:

- ✅ Textract extracted the fields
- ✅ An item appears in DynamoDB
- ✅ The email arrives through SES
- ✅ CloudWatch shows no errors
<img width="1440" height="900" alt="Screenshot 2026-08-22 at 11 45 03 AM" src="https://github.com/user-attachments/assets/948b6d8f-0df4-4305-8900-f6506b9d5b5a" />

---

## 🧪 Testing Checklist

| Test | Expected Result |
|---|---|
| Upload a clear receipt image | Vendor, date, and total are extracted |
| Upload a PDF receipt | The same fields are extracted |
| Check DynamoDB | A new item with a UUID appears |
| Check the inbox | An HTML summary email arrives |
| Upload a blurry file | The error is logged in CloudWatch |
| Use an unverified SES address | SES rejects the send; data is still stored |

---

## 🧩 Common Problems and Fixes

- **Lambda cannot read the object:** Check the bucket name and confirm `s3:GetObject` and `s3:HeadObject` are allowed.
- **Textract returns no fields:** Use a clearer JPEG, PNG, or PDF. Low-resolution images reduce accuracy.
- **SES email fails:** In sandbox mode, both sender and recipient must be verified. Confirm the region too.
- **DynamoDB write fails:** Verify the table name in `DYNAMODB_TABLE` and confirm `dynamodb:PutItem`.
- **Spaces in file names:** The code already handles this with `unquote_plus`, so keep that line intact.
- **Duplicate processing:** S3 events can occasionally fire more than once. Add a deduplication check using a file hash if needed.

---

## 📚 What I Learned

- How S3 event notifications trigger Lambda automatically
- How Textract turns unstructured documents into structured expense data
- How to design a DynamoDB table around a generated UUID
- How SES sends formatted HTML email notifications
- How IAM roles connect multiple AWS services securely
- How to build a resilient workflow where a failed email does not lose data

---

## 🚧 Future Improvements

- [ ] Store original receipts in an archive bucket with lifecycle rules
- [ ] Add duplicate detection using a file hash
- [ ] Send daily or weekly expense summaries
- [ ] Build a dashboard with QuickSight or a simple web UI
- [ ] Enable S3 versioning and encryption at rest
- [ ] Add a dead-letter queue for failed processing
- [ ] Move infrastructure into AWS SAM or AWS CDK
- [ ] Add approval workflows for large expenses
- [ ] Extract tax, subtotal, and currency fields

---

## 👤 Author

**Rajendra Mutyala**

- GitHub: [@RajendraMutyala](https://github.com/RajendraMutyala)

---

<p align="center">Built with ☁️ on AWS</p>
