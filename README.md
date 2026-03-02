# AWS Serverless Image Processing Pipeline (Academic Project)

## Overview
This project is a **pay-per-use serverless image processing pipeline** built on AWS as part of an **academic college project**. It demonstrates how to design an event-driven architecture for uploading images, triggering processing automatically, and returning processed outputs—without running or managing servers.

> **Important note (access / demo):**  
> This project was implemented and tested using my **college-provided AWS account**. That account and its resources (S3 buckets, Lambda functions, logs, etc.) are **not accessible to me anymore**, so I currently cannot show the live AWS setup or deploy artifacts from that environment.  
> I can still walk through the architecture, the implementation approach, and share code/diagrams if requested.

---

## What I Built
A serverless workflow where:

1. **User uploads an image** to an S3 input bucket (direct upload or via an API).
2. **S3 triggers a Lambda function** automatically when a new image is uploaded.
3. The Lambda function **processes the image** (e.g., resize, compress, format conversion, thumbnail generation).
4. The processed output is saved into an **S3 output bucket** (and optionally metadata stored/logged).
5. The result can be accessed via a URL (S3 pre-signed URL) or delivered through an API response.

---

## Architecture
**AWS Services used**
- **Amazon S3**: Stores input images and processed outputs.
- **AWS Lambda**: Runs image processing logic on-demand.
- **Amazon API Gateway** (optional): Provides an HTTP endpoint for uploads/requests.
- **IAM**: Permissions for Lambda to read/write S3 and write logs.
- **CloudWatch Logs**: Execution logs and debugging for Lambda.

**Event flow (high-level)**
- Upload → S3 Event Notification → Lambda → Process → Output to S3 → Return/Access result

---

## How I Implemented It (Breakdown)
### 1) Storage design (S3)
- Created two buckets:
  - `input-bucket/` for raw uploads
  - `output-bucket/` for processed files (thumbnails/converted images)
- Configured folder conventions like:
  - `input/` for uploads
  - `processed/` for outputs

### 2) Event-driven trigger
- Configured **S3 Event Notifications** to trigger a Lambda function on:
  - `PUT` object (new upload)
- Limited triggers to specific prefixes like `input/` to avoid accidental loops.

### 3) Lambda processing logic
- Implemented logic to:
  - Download the uploaded file from S3
  - Process it (e.g., resize/compress/convert)
  - Upload the processed version to `output-bucket`
- Added structured logging for:
  - bucket name, object key, processing time, output key

### 4) Security (IAM)
- Created least-privilege policies allowing Lambda to:
  - `s3:GetObject` from input
  - `s3:PutObject` to output
  - Write logs to CloudWatch

### 5) Testing & validation
- Uploaded sample images of different sizes/formats to confirm:
  - Lambda triggers correctly
  - Output is produced consistently
  - Errors are logged clearly in CloudWatch

---

## Why Serverless (What this project demonstrates)
- **No servers to manage** (auto scaling handled by AWS)
- **Pay-per-use** pricing model (cost only when processing runs)
- **Event-driven design** (automatic processing on upload)
- **Production-style AWS fundamentals**: IAM permissions, logging, and storage lifecycle thinking

---

## What I Learned / Skills Gained
- Building **event-driven cloud architectures**
- Hands-on experience with **AWS Lambda + S3 triggers**
- Practical understanding of **IAM least-privilege**
- Debugging and observability using **CloudWatch logs**
- Designing systems for **cost-efficiency** (serverless vs always-on compute)

---

## Limitations
- The original deployment was created in a **college AWS account**, which I no longer have access to.
- Live AWS resources (buckets, Lambda, logs) cannot be shown directly right now.

---

## If you want a demo
If needed for interviews, I can:
- Recreate the same architecture in my personal AWS account
- Provide architecture diagrams + step-by-step deployment notes
- Share a short screen recording of the redeployed demo setup
