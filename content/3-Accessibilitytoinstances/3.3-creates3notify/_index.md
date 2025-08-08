---
title: "Create IAM Role"
date: "2025-06-14"
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

1. Configure IAM  
+ Go to the **IAM** service and select **Roles**  
+ Click **Create role**  
![SNS](/images/3.connect/iam-1.png)

2. On the **Create Role** page:  
+ Select **AWS Services**  
+ Choose **EC2**  
+ Click **Next**  
![SNS](/images/3.connect/iam-2.png)

3. Continue by clicking **Next**  
+ In the name section, enter: **dlp-flow-role**  
+ Finally, click **Create role**  
![SNS](/images/3.connect/iam-3.png)

4. Select the **dlp-flow-role** you just created  
+ Click **Add permissions** > **Create inline policy**  
+ Switch to the **JSON** tab  
+ Paste the code below, and make sure to update the **Resource** section accordingly  
![SNS](/images/3.connect/iam-5.png)  
![SNS](/images/3.connect/iam-6.png)

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowVPCTrafficLogsToS3",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::dlp-s3-317/*"
    }
  ]
}
```
5. Next, enter a name for the **Policy** and click **Create policy**  
![SNS](/images/3.connect/iam-7.png)

6. Still in **IAM**, find the **DLP-lambda-xxx** role that was automatically created when the Lambda function was set up  
+ Click **Add permissions** > **Create inline policy**  
+ Switch to the **JSON** tab  
![SNS](/images/3.connect/iam-8.png)  
![SNS](/images/3.connect/iam-json1.png)

7. Create the following **Policies**:  
+ **role-s3**  
+ **role-s3-file**  
+ **role-sns**  
![SNS](/images/3.connect/iam-9.png)

```
**code S3**
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Action": [
				"s3:GetObject",
				"s3:PutObject",
				"s3:DeleteObject"
			],
			"Resource": [
				"arn:aws:s3:::dlp-upload-staging/*"
			]
		}
	]
}
```
```
**code role-s3-file**
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Action": [
				"s3:GetObject",
				"s3:DeleteObject"
			],
			"Resource": "arn:aws:s3:::dlp-upload-staging/*"
		},
		{
			"Effect": "Allow",
			"Action": "s3:PutObject",
			"Resource": "arn:aws:s3:::dlp-s3-307/*"
		}
	]
}
```
```
**code sns**
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Action": "sns:Publish",
			"Resource": "arn:aws:sns:ap-southeast-1:xxxx:DLP-test"
		}
	]
}
```
