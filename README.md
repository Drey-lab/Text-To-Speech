# AWS Serverless Text-to-Speech Application with AWS Polly 🎙️

This project implements a **serverless text-to-speech (TTS) application** using AWS services.  
Users can input text through a web frontend, which invokes an API Gateway endpoint. The request triggers a Lambda function that uses **Amazon Polly** to synthesize speech. The generated audio is stored in an **S3 bucket** and can be retrieved via an API or directly from the bucket.

---

[![Build with SAM](https://img.shields.io/badge/Build-SAM-blue)](https://docs.aws.amazon.com/serverless-application-model/)  
[![AWS Lambda](https://img.shields.io/badge/Runtime-Node.js%2018.x-green)](https://aws.amazon.com/lambda/)  
![Status](https://img.shields.io/badge/Status-Active-success)  
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 🚀 Live Link
👉 [Click here to use the app](http://tts-website-drey.s3-website-us-east-1.amazonaws.com)

---

## 📖 Project Documentation

### 1. Objectives
- Build a **scalable, cost-effective, serverless** application.  
- Integrate AWS **Polly** for speech synthesis.  
- Provide APIs for **synthesizing speech** and **retrieving tasks**.  
- Deploy infrastructure using **AWS SAM** (Serverless Application Model).  
- Demonstrate use of **IAM roles, S3 lifecycle policies, and API Gateway with CORS**.

---

### 2. System Architecture

![System Architecture](assets/architecture.png)

**Components**
1. **Frontend (Static Website)** → Hosted in S3, allows users to submit text.  
2. **API Gateway** → Handles `/synthesize` and `/task/{id}` endpoints.  
3. **Lambda Function** → Processes requests, calls Polly, stores audio in S3.  
4. **S3 Audio Bucket** → Stores generated audio files (auto-expire after 30 days).  
5. **IAM Role** → Grants Lambda access to Polly, S3, and CloudWatch Logs.  

**Flow**
1. User submits text via frontend → API Gateway.  
2. API Gateway triggers Lambda.  
3. Lambda calls Amazon Polly → generates speech.  
4. Polly writes audio file → S3 Audio Bucket.  
5. User retrieves audio URL or downloads file.  

---

### 3. Implementation Phases

#### Phase 1: Infrastructure Foundation
- Setup static hosting (S3 + CloudFront).  
- Configured Lambda & API Gateway.  
- Designed IAM policies with least privilege.  
- Created `template.yaml` using AWS SAM.  

#### Phase 2: Backend Logic Implementation
- Integrated Polly for TTS.  
- Added error handling and CORS support in Lambda.  
- Configured S3 bucket for storing audio.  
- Managed environment variables for bucket references.  

#### Phase 3: Deployment & CI/CD
- Built & deployed with `sam build` + `sam deploy --guided`.  
- Managed stack with `samconfig.toml`.  
- Cleaned repo of secrets & added `.gitignore`.  

---

### 4. AWS Services Used
- **AWS Lambda** – serverless compute  
- **Amazon Polly** – text-to-speech engine  
- **Amazon S3** – website hosting + audio storage  
- **Amazon API Gateway** – REST APIs with CORS  
- **IAM Roles & Policies** – secure permissions  
- **AWS SAM** – infrastructure as code  

---

### 5. Challenges & Solutions

| Challenge | Solution |
|-----------|----------|
| CORS errors in API Gateway | Used `AWS::Serverless::Api` with proper CORS config |
| Secrets accidentally committed | Reset Git history, added `.gitignore` |
| Invalid CORS under Lambda events | Moved config to API resource definition |
| S3 bucket name conflicts | Used unique names (`tts-website-drey`, `tts-audio-drey`) |

---

### 6. Future Improvements
- Add **CloudFront + TLS certificate** for secure delivery.  
- Implement **API Key authentication** for endpoints.  
- Enable **multipart audio processing** for long text.  
- Add **CI/CD pipeline (GitHub Actions)** for automated deploys.  

---

## 📘 Developer Notes

### 🚀 Features
- Convert text to speech using **Amazon Polly**.  
- Store audio files securely in **S3** (auto-expire after 30 days).  
- Expose APIs via **API Gateway**:
  - `POST /synthesize` → generate audio from text.  
  - `GET /task/{taskId}` → check task status.  
- Static frontend hosted in **S3**.  
- Managed entirely with **AWS SAM**.  

---

### 📂 Project Structure

Text-to-Speech/
├─ README.md
├─ template.yaml
├─ frontend/
│ ├─ index.html
│ ├─ app.js
│ └─ styles.css
├─ polly_lambda/
│ ├─ index.js
│ └─ package.json
└─ scripts/
└─ deploy.sh


---

### 🛠️ Setup & Deployment

#### Prerequisites
- AWS account with IAM permissions.  
- AWS CLI configured (`aws configure`).  
- AWS SAM CLI installed.  

#### Deploy
```bash
sam build
sam deploy --guided


Built with by Avorgbedor Audrey (Drey-lab)