---
title : "Clean Up DLP Resources"
date : "2025-06-14"
weight : 5
chapter : false
pre : "<b> 5. </b>"
---

After completing the lab on deploying a **Data Loss Prevention (DLP)** system on AWS, you should clean up unused resources to avoid unnecessary costs.

---

### Delete EC2 Instance (if using an EC2 client to upload files)

1. Go to the [EC2 Management Console](https://console.aws.amazon.com/ec2/v2/home).
2. Select **Instances** and check the client instance (if used).
3. Choose **Instance state** > **Terminate instance** > Confirm **Terminate**.
4. Delete the associated **Security Group**.
![Delete](/images/6.clean/1.png)  
![Delete](/images/6.clean/4.png)

---

### Delete VPC

1. Go to the [VPC Console](https://console.aws.amazon.com/vpc/home).
2. Click **Your VPCs** from the left menu.
3. Select the VPC created for the DLP system (e.g., named `DLP-VPC`).
4. Click **Actions** > **Delete VPC**.
5. Confirm by clicking **Delete VPC**.

![Delete](/images/6.clean/2.png)  
![Delete](/images/6.clean/3.png)

---

### Delete Lambda Function

1. Go to the [AWS Lambda Console](https://console.aws.amazon.com/lambda/).
2. Find the function named `DLP-lamb`.
3. Select the function > **Actions** > **Delete** > Confirm deletion.
![Delete](/images/6.clean/7.png)

---

### Delete SNS Topic & Subscription

1. Go to the [SNS Console](https://console.aws.amazon.com/sns/).
2. Select **Topics** > Choose the topic `DLP-Alert-Topic`.
3. Click **Delete** topic.  
> If you created an email subscription, delete the subscription first if the topic cannot be deleted.
![Delete](/images/6.clean/9.png)

---

### Delete CloudWatch Logs

1. Go to [CloudWatch Logs](https://console.aws.amazon.com/cloudwatch/home#logsV2).
2. Select the Log Groups `/aws/lambda/DLP-lamb` and `/aws/cloudtrail/DLP` > **Actions** > **Delete log group**.
![Delete](/images/6.clean/8.png)

---

### Delete S3 Buckets

1. Go to the [S3 Console](https://s3.console.aws.amazon.com/s3/home).
2. Delete the following buckets:
   - `dlp-upload-staging`
   - `dlp-s3-307` (main bucket)
   - Any session log buckets, if present  
> **Note**: You must **Empty** the bucket before deleting it.
![Delete](/images/6.clean/5.png)

---

### Delete IAM Role

1. Go to the [IAM Console](https://console.aws.amazon.com/iamv2/home#/roles).
2. Find the role named `DLP-lamb-role-xxxxx`.
3. Select the role > Click **Delete** > Confirm by entering the role name.
![Delete](/images/6.clean/6.png)

---
