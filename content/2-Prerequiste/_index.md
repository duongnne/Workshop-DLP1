---
title: "Preparation Steps"
date: "2025-06-14"
weight: 2
chapter: false
pre: "<b> 2. </b>"
---

## Objectives of This Section

In this section, we will set up the required AWS services to deploy a **DLP (Data Loss Prevention) system on AWS**. These components include: S3, Lambda, SNS, IAM Role, CloudWatch, EC2, VPC, and VPC Flow Logs.

The system is designed to detect and handle sensitive data uploaded via the S3 Bucket. If a policy violation is detected, Lambda will automatically delete the file and send an alert via SNS.

### Step-by-step Tasks:
- Create VPC and Security Groups  
- Launch EC2 Instance  
- Create S3 Buckets  
- Enable VPC Flow Logs (optional)  
- Create IAM Role for Lambda  
- Create Lambda Function to process files  
- Create SNS Topic for alerts  
- Enable CloudWatch Logs 

{{% notice info %}}
 You must have an AWS account with admin privileges, or at minimum permissions to work with IAM, S3, Lambda, SNS, CloudWatch and VPC services.
{{% /notice %}}
