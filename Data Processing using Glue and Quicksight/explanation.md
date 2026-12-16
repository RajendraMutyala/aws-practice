# 🌦️ Data Processing using AWS Glue and QuickSight

> Turn a raw weather CSV into a clean dataset and an interactive dashboard — without managing a single server.

![AWS](https://img.shields.io/badge/AWS-Serverless-FF9900?logo=amazonaws&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon-S3-569A31?logo=amazons3&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?logo=awslambda&logoColor=white)
![AWS Glue](https://img.shields.io/badge/AWS-Glue-8C4FFF?logo=amazonaws&logoColor=white)
![Amazon Athena](https://img.shields.io/badge/Amazon-Athena-232F3E?logo=amazonaws&logoColor=white)
![Amazon QuickSight](https://img.shields.io/badge/Amazon-QuickSight-FF9900?logo=amazonaws&logoColor=white)

---

## 📖 Overview

Raw CSV files are rarely ready for analysis. They may contain blank values, inconsistent rows, and no table structure. This project builds a simple serverless pipeline that cleans weather data and makes it available for reporting.

An uploaded CSV lands in an **Amazon S3** raw folder and triggers an **AWS Lambda** function. Lambda reads the file, removes incomplete rows, and writes a cleaned copy to a processed folder. **AWS Glue** catalogs the cleaned data, **Amazon Athena** lets you query it with SQL, and **Amazon QuickSight** turns the results into dashboards.

**The result:** a repeatable path from raw file to visual insight, with no servers to patch or scale.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[📤 Raw CSV<br/>Amazon S3 raw/] -->|Object Created| B[λ AWS Lambda<br/>Clean rows]
    B -->|Write cleaned CSV| C[🗂️ Processed CSV<br/>Amazon S3 processed/]
    C -->|Crawler| D[📚 AWS Glue<br/>Data Catalog]
    D -->|SQL queries| E[🔍 Amazon Athena]
    E -->|Dataset| F[📊 Amazon QuickSight<br/>Dashboard]
    G[📄 manifest.json] -->|Points QuickSight to S3| F
```

### 🔄 End-to-End Flow

1. A weather CSV is uploaded to the `raw/` prefix of an S3 bucket.
2. S3 sends an event notification to the Lambda function.
3. Lambda downloads the CSV and reads it in memory.
4. Rows containing any empty field are filtered out.
5. The cleaned CSV is written to the `processed/` prefix.
6. AWS Glue crawls the processed data and registers it in the Data Catalog.
7. Athena queries the cataloged table using standard SQL.
8. QuickSight imports the data through `manifest.json` and builds visuals.

---

## 🛠️ Services Used

| Layer | Service | Purpose |
|---|---|---|
| Storage | Amazon S3 | Holds raw uploads and cleaned output |
| Compute | AWS Lambda | Cleans the CSV as soon as it arrives |
| Catalog | AWS Glue | Discovers schema and stores table metadata |
| Query | Amazon Athena | Runs SQL directly on S3 data |
| Visualization | Amazon QuickSight | Builds charts and dashboards |
| Security | AWS IAM | Controls access between services |
| Monitoring | Amazon CloudWatch | Captures Lambda logs and errors |

---

## 📁 Project Structure

```text
Data Processing using Glue and Quicksight/
├── Screenshots/
│   └── setup and dashboard images
├── Readme.md
├── lambda_function.py
├── manifest.json
└── weather_data.csv
```

---

## λ Lambda Function

The function is intentionally small and does one job well: clean a CSV and move it to a processed location.

### What It Does

- Reads the bucket name and file key from the S3 event.
- Downloads the object with `s3.get_object`.
- Decodes the file as UTF-8 text.
- Parses rows with Python's built-in `csv` module.
- Keeps only rows where every column has a value.
- Rewrites the header followed by the cleaned rows.
- Replaces `raw/` with `processed/` in the file key.
- Uploads the cleaned CSV to the processed bucket.
- Logs the output path and re-raises any error.

### 🔑 Key Code Snippet

```python
import boto3
import csv
import io

s3 = boto3.client('s3')

def lambda_handler(event, context):
    bucket_name = event['Records']['s3']['bucket']['name'][0]
    file_key = event['Records']['s3']['object']['key'][0]

    try:
        response = s3.get_object(Bucket=bucket_name, Key=file_key)
        csv_content = response['Body'].read().decode('utf-8')

        processed_rows = []
        reader = csv.reader(io.StringIO(csv_content))
        header = next(reader)

        for row in reader:
            if all(row):
                processed_rows.append(row)

        output_csv = io.StringIO()
        writer = csv.writer(output_csv)
        writer.writerow(header)
        writer.writerows(processed_rows)

        processed_file_key = file_key.replace('raw/', 'processed/')
        s3.put_object(
            Bucket='<YOUR_PROCESSED_BUCKET_NAME>',
            Key=processed_file_key,
            Body=output_csv.getvalue()
        )

        print(f"Processed file uploaded to: {processed_file_key}")
    except Exception as e:
        print(f"Error processing file: {str(e)}")
        raise
```

### ⚠️ Before Deploying

Replace `<YOUR_PROCESSED_BUCKET_NAME>` with the real bucket name, or better, store it in an environment variable such as `PROCESSED_BUCKET`.

---

## 🧹 What the Cleaning Step Does

| Rule | Behavior |
|---|---|
| Empty field in any column | The entire row is removed |
| Header row | Always preserved |
| File encoding | Read as UTF-8 |
| Output format | CSV with the same columns |
| Output location | Same key path, with `raw/` replaced by `processed/` |
| Error handling | Logs the message and re-raises the exception |

This is a basic completeness check, not full validation. It removes blanks but does not check data types, ranges, or duplicate records.

---

## 📄 manifest.json

QuickSight cannot browse an S3 folder by itself. A manifest file tells it exactly which file or prefix to read [73].

A typical manifest for this project looks like:

```json
{
  "fileLocations": [
    {
      "URIs": [
        "s3://your-processed-bucket/processed/weather_data.csv"
      ]
    }
  ],
  "globalUploadSettings": {
    "format": "CSV",
    "delimiter": ",",
    "containsHeader": "true"
  }
}
```

Update the URI to match your processed bucket and file path before uploading the manifest to QuickSight.

---

## 🔐 IAM Permissions

| Service | Permission |
|---|---|
| S3 | `s3:GetObject` on the raw bucket |
| S3 | `s3:PutObject` on the processed bucket |
| CloudWatch | `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents` |
| Glue | `glue:CreateCrawler`, `glue:StartCrawler`, `glue:GetTable` |
| Athena | `athena:StartQueryExecution`, `athena:GetQueryResults` |
| QuickSight | Access to the S3 bucket used as a data source |

> **Least privilege:** Give Lambda read access only to the raw prefix and write access only to the processed prefix.

---

## 🚀 Setup Guide

### Prerequisites

- An AWS account
- An S3 bucket with `raw/` and `processed/` prefixes
- Permission to use Glue, Athena, and QuickSight

### 1. Create the S3 Bucket

Create a bucket and add two prefixes:

```text
raw/
processed/
```

Keep Block Public Access enabled. All access happens through IAM.

### 2. Create the Lambda Function

- Runtime: Python 3.x
- Paste the code from `lambda_function.py`
- Set the processed bucket name
- Attach an IAM role with S3 read and write permissions
  <img width="1440" height="900" alt="Screenshot 2026-08-25 at 3 19 39 PM" src="https://github.com/user-attachments/assets/27e68cc9-6bea-4a99-8b9a-eac8801e2507" />

### 3. Add the S3 Trigger

Configure an **Object created** event for the `raw/` prefix and set Lambda as the destination.

### 4. Upload the CSV

Upload `weather_data.csv` to `raw/`. Lambda should create a cleaned copy under `processed/`.
<img width="1440" height="900" alt="Screenshot 2026-08-25 at 4 40 53 PM" src="https://github.com/user-attachments/assets/91a03c11-ad3b-41ec-8939-2f4d93c96923" />

### 5. Crawl the Processed Data with Glue

- Create a crawler pointed at the `processed/` prefix.
- Run the crawler to create a table in the Glue Data Catalog.
- Confirm the schema and column types look correct.
  <img width="1440" height="900" alt="Screenshot 2026-08-25 at 3 34 17 PM" src="https://github.com/user-attachments/assets/ecb04410-2ed3-4dda-a4d1-8373cc7691e7" />

### 6. Query with Athena

- Set an S3 query result location.
- Select the crawled database and table.
- Run a few checks, such as row counts and date ranges.

### 7. Connect QuickSight

- Create a new S3 dataset.
- Upload `manifest.json` or point QuickSight at the processed file.
- Build visuals for temperature trends, rainfall, and seasonal patterns.
<img width="1440" height="900" alt="Screenshot 2026-08-25 at 5 01 41 PM" src="https://github.com/user-attachments/assets/d9c9d77f-a0c5-4e88-ad4e-4408ac4a78f1" />

---

## 🧪 Testing Checklist

| Test | Expected Result |
|---|---|
| Upload a valid CSV to `raw/` | Cleaned file appears in `processed/` |
| Upload a CSV with blank cells | Rows with blanks are removed |
| Check CloudWatch logs | The processed file path is printed |
| Run the Glue crawler | A table appears in the Data Catalog |
| Query in Athena | Rows return without errors |
| Refresh QuickSight | Dashboard reflects the latest data |

---

## 🧩 Common Problems and Fixes

- **Lambda cannot read the file:** Confirm the bucket name and `s3:GetObject` permission.
- **Nothing appears in `processed/`:** Verify the key contains `raw/`, since the code replaces that exact text.
- **Wrong bucket error:** Replace the placeholder bucket name or move it into an environment variable.
- **Glue table has wrong types:** Edit the schema in the crawler or define the table manually.
- **Athena returns no rows:** Check the table location points to the processed prefix.
- **QuickSight cannot import:** Confirm the manifest URI and bucket region match.
- **Only blank rows were removed:** That is expected; the function performs completeness filtering only.

---

## 📚 What I Learned

- How S3 event notifications invoke Lambda automatically
- How to stream and parse a CSV inside Lambda without saving it to disk
- How to clean data with plain Python before cataloging it
- How Glue crawlers discover schema from S3 files
- How Athena queries data in place without loading it into a database
- How QuickSight uses a manifest file to locate S3 data
- How IAM roles connect storage, compute, and analytics services securely

---

## 🚧 Future Improvements

- [ ] Move the processed bucket name into an environment variable
- [ ] Add data type validation for numeric and date columns
- [ ] Remove duplicate rows using a unique key
- [ ] Write output as Parquet and partition by date for faster Athena queries
- [ ] Add a Glue ETL job for richer transformations
- [ ] Schedule the crawler and dashboard refresh
- [ ] Add a dead-letter queue for failed Lambda runs
- [ ] Build a CloudWatch alarm for processing errors
- [ ] Use AWS SAM or CDK to deploy the whole pipeline

---

## 👤 Author

**Rajendra Mutyala**

- GitHub: [@RajendraMutyala](https://github.com/RajendraMutyala)

---

<p align="center">From raw rows to real insight ☁️📊</p>
